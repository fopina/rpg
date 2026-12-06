---
title: "Cheap BLE Smart Buttons"
date: 2026-12-06T00:00:00Z
draft: true
toc: false
tags:
  - bluetooth
  - homeassistant
  - electronics
---

<!-- Draft notes. Fill in the exact board/chip identification before turning these notes into a full post. -->

## The bargain

- Picked up cheap iTag Bluetooth buttons advertised at about $2 each.
- After a partial refund, the actual cost worked out to about $0.40 per button.
- Add the seller, order details, and what arrived once I have them to hand.

## What is inside

- Board / PCB: TODO — add the exact board identification.
- Bluetooth chip: TODO — add the exact chip and whether this batch is reprogrammable.
- Battery, button, buzzer, LEDs, and exposed test/programming pads: TODO — confirm against the units in hand.
- Note whether all units have the same board revision; cheap iTags may vary between batches.

## What I want to do with them

The aim is to turn these into inexpensive Bluetooth buttons for Home Assistant. First, identify what the stock firmware advertises and whether a press can be detected without replacing it. If that is not practical, investigate whether the board can be reflashed or repurposed with replacement hardware.

## Home Assistant: next steps

Leave this section open for the integration work:

- Inspect the Bluetooth advertisement and GATT services.
- Check whether Home Assistant can see button presses through the existing Bluetooth setup.
- Compare the stock firmware path with BTHome or another BLE approach.
- Test battery reporting and real battery life.
- Document pairing, automation setup, and any limitations.
