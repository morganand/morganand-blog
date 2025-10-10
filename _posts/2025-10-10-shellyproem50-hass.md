---
title: "Shelly Pro EM 50 - Get it working in Home Assistant’s Energy Dashboard"
date: 2025-10-10
layout: post
---

# Shelly Pro EM 50 - Get it working in Home Assistant’s Energy Dashboard

When we first installed a **Shelly Pro EM 50** in our main electrical panel, we expected it to show up in Home Assistant’s **Energy Dashboard** right away. After all, it was already reporting voltage, current, and power beautifully. But the Energy Dashboard stubbornly refused to accept those numbers.

Here’s how we figured out why — and how to fix it *entirely through the Home Assistant UI*, no YAML editing required.

["We" in this context is myself and GPT-5 Pro - I take credit only for direction, GPT did all the work]

---

## Why Watts (W) or Volt-Amperes (VA) Don’t Work Directly

The Shelly reports a few different kinds of “power”:

- **Apparent Power (VA)**: simply voltage × current.
- **Real Power (W)**: voltage × current × power factor.
- **Power Factor (PF)**: the ratio between those two.

Your utility bills you for **energy**, not instantaneous power. Energy is power integrated over time — mathematically:

> Energy = ∫ Power × dt

That’s why the Energy Dashboard doesn’t accept W or VA directly. It wants something cumulative, expressed in Wh or kWh, with a `state_class` that increases over time.

Some meters (including some Shelly firmwares) publish a “total energy” counter, but ours only provided instantaneous W and VA. So we needed to create that cumulative value ourselves inside Home Assistant.

---

## Step 1: Fix Negative Power Readings

When the Pro EM 50 was first wired, the **CT (current transformer)** was flipped — meaning import power showed up as negative.  
We simply logged into the **Shelly’s Web Dashboard**, navigated to the **“Settings → EM Channels”** section, and toggled the **CT orientation**.  
Now positive means import, and there’s no need to correct it later in Home Assistant.

---

## Step 2: Create a Clean Power Sensor

After flipping the CT, the Shelly entity looked like this: `sensor.shellyproem50_abcdef1234_energy_meter_1_power`

It updates every few seconds with the real-time power in watts — now always positive.

To make that data friendly for integrations, we created a **Template Helper**:

1. In Home Assistant, go to **Settings → Devices & Services → Helpers → + Create Helper → Template → Sensor.**
2. Name it **Grid Power (W)**.
3. In the template field, paste:

{% raw %}
```jinja
{% set p = states('sensor.shellyproem50_abcdef1234_energy_meter_1_power')|float(0) %}
{{ max(p, 0) }}
```
{% endraw %}

4. Set the **unit** to `W` and the **device class** to `Power`.
5. Click **Create**.

This helper now represents the house’s real-time grid power draw in watts — always positive, thanks to the CT fix.

---

## Step 3: Convert Power to Energy (Integrate It)

Now we turn those watts over time into kilowatt-hours (kWh).

1. Go again to **Helpers → + Create Helper → Integration Sensor.**
2. Choose **Grid Power (W)** as the source entity.
3. Fill in the fields as follows:

   - **Name:** `Grid Energy Imported`  
   - **Unit prefix:** `k` (so we get kWh)  
   - **Time unit:** `hours`  
   - **Integration method:** **Trapezoidal rule**  
   - **Precision:** `3` decimal places  
   - **Max sub-interval:** leave blank

Why **Trapezoidal**? Because it averages each pair of samples to estimate the area under the curve. Power readings aren’t perfectly constant; trapezoids approximate the true energy better than simple left or right Riemann sums.

After saving, Home Assistant starts accumulating energy data immediately. Each time it gets a new power reading, it adds a little trapezoid of energy to the total.

---

## Step 4: Add It to the Energy Dashboard

Now we can connect the dots:

1. Open **Settings → Dashboards → Energy.**
2. Under **Electricity Grid**, click **Add Consumption.**
3. Pick the new sensor: `Grid Energy Imported`.
4. Save.

Within a few minutes, the cumulative energy graph starts to populate. The longer it runs, the more accurate the integration becomes.

---

## Step 5: Add an Electricity Tariff Sensor

Our electricity provider doesn’t offer an API or integration for live rate information. Instead, we created a simple **Template Helper** to reflect the current day/night rates based on the time of day.

1. Go to **Settings → Devices & Services → Helpers → + Create Helper → Template → Sensor.**
2. Name it **Electricity Price (EUR/kWh)**.
3. In the template field, paste:

{% raw %}
```jinja
{% set time = now().hour * 60 + now().minute %}
{% set startTime = 22 * 60 + 59 %}
{% set endTime = 7 * 60 + 59 %}
{% if time >= startTime or time <= endTime %}
  {{ '14.69'|float / 100 }}
{% else %}
  {{ '30.64'|float / 100 }}
{% endif %}
```
{% endraw %}

4. Set the **unit** to `EUR/kWh` and the **device class** to `Monetary` (if available).  
5. Click **Create**.

This helper checks the current time every minute and chooses the correct rate — **14.69 c/kWh** during night hours (23:00–07:59) and **30.64 c/kWh** during the day.  
If rates ever change, just edit the template and update the numbers. (Hint: they almost always go up.)

---

## Step 6: Link the Tariff to the Energy Dashboard

Now that we have both energy usage and a price per kWh, Home Assistant can calculate cost automatically.

1. Go to **Settings → Dashboards → Energy.**
2. Under **Electricity Grid**, find **Grid Consumption**.  
3. Click the **⋮ (menu)** and select **Edit**.  
4. Under **Entity with the current price (EUR/kWh)**, select the helper: `Electricity Price (EUR/kWh)`.  
5. Save.

Home Assistant now multiplies your imported energy (kWh) by your price sensor to give a live **Cost of Electricity** estimate in euros.

---

## Step 7 (Optional): Daily and Monthly Meters

If you’d like daily or monthly summaries:

1. Go to **Helpers → + Create Helper → Utility Meter.**
2. Source: `Grid Energy Imported`
3. Cycle: Daily (repeat for Monthly if desired).

Those provide reset-each-period counters without disturbing the main cumulative total.

---

## What’s Happening Under the Hood

Here’s the data flow we built — visually:

```
Shelly → Grid Power (W) [Template]
       → Grid Energy Imported (kWh) [Integration]
       → Energy Dashboard (Consumption + Price Sensor)
```

That’s it. Three simple helpers stacked together: one cleans up the instantaneous reading, one integrates it over time, and one provides a live electricity price.

---

## The Result

The Energy Dashboard now shows exactly how much electricity the entire house consumes — and what it costs — day by day and month by month.

- The Shelly reports true power in watts.  
- Home Assistant integrates that to kWh using the trapezoidal rule.  
- A helper sensor provides the current electricity rate.  
- The Energy Dashboard calculates total consumption and cost.  
- Flipping the CT in the Shelly’s Web Dashboard ensures import is always positive — no sign gymnastics in templates.

No code, no YAML — just point-and-click helpers and a little understanding of what’s happening under the surface.

---

**In short:**

> *VA tells you what’s sloshing back and forth in the wires.  
> W tells you what’s actually used.  
> Integrating W over time tells you what you pay for  
> Tariff sensor tells you how much it costs.*
