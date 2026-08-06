---
title: "The CG Problem: an aft-duct layout that won't fly"
date: 2026-08-06 12:00:00 +0800
categories: [Design, Structures]
tags: [cg, balance, layout, propulsion]
math: true
description: The current airframe is tail-heavy and unflyable. Here's why, and the two ways out.
---

## The state of the design

Key parameters have converged:

| Component | Value |
|---|---|
| Fan | Schübeler DS-51-DIA HST, 93 mm |
| Motor | DSM4341-1050 (76 N static, 6.0 kW, 39,400 RPM) |
| Fuselage | 106 mm OD, ~1.2 m, 2 mm carbon shell |
| Inlet | Axisymmetric annular mid-body, at x = 620 mm |
| Wing | 265 mm span, 88 mm chord |
| Battery | 12S 5000 mAh LiPo |
| Target mass | ~3.6 kg |

The inlet was moved aft to **x = 620 mm** to free nose volume for the battery.
That decision has now created a balance failure.

## Why it doesn't balance

Center of gravity is the mass-weighted mean position:

$$
x_{cg} = \frac{\sum_i m_i\,x_i}{\sum_i m_i}
$$

The fan + motor assembly is the single densest object in the aircraft, and it sits
at **x ≈ 830 mm** — well aft. That one term dominates the numerator and drags the
whole CG rearward to:

$$
x_{cg} \approx 480 \text{ mm}
$$

But for adequate static margin, the wing position demands:

$$
x_{cg,\text{req}} \approx 370 \text{ mm}
$$

The aircraft is **110 mm tail-heavy**. At this static margin it is divergently
unstable in pitch — unflyable as laid out.

## The physics, plainly

CG must sit ahead of the neutral point by a healthy static margin, or the aircraft
pitches up uncontrollably. A heavy fan far aft is exactly the wrong place to put
mass. Two levers move CG forward: **relocate lift** (move the wing back so the
required CG moves toward the actual one) or **relocate mass** (move the battery
forward). Nothing else in the aircraft has enough mass to matter.

## The two fixes

1. **Move the wing aft to x = 430–450 mm.**
   This shifts the *required* CG rearward to meet the actual CG, rather than
   fighting the fan's mass. Cheap — it's a CAD change to the saddle-ring position.
   Risk: check the wing doesn't foul the annular inlet at x = 620 mm.

2. **Drive the battery mass forward.**
   The 12S 5000 pack is the only movable mass big enough to counter the fan.
   Pushing it into the nose pulls CG forward directly. Risk: nose volume is
   tight at 106 mm OD; may need to split the pack.

Most likely the answer is **both** — wing back *and* battery forward — because
neither alone comfortably closes a 110 mm gap without a penalty.

## Next

- Re-run the CG sum with the wing at 440 mm and battery at the nose datum.
- Confirm inlet/wing clearance.
- Still blocked on the **Schübeler dynamic fan curve at ~140 m/s** — the single
  most important missing number before any parameter is final.
