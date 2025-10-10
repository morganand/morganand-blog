---
title: "Shelly Pro EM 50 - Get it working in Home Assistant’s Energy Dashboard"
date: 2025-10-10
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

After flipping the CT, the Shelly entity looked like this:

