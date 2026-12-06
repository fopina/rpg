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

The aim is to turn these into inexpensive Bluetooth buttons for Home Assistant using the stock firmware. A persistent BLE connection is needed to receive button presses, which is not ideal for battery life, but it is enough for a first test.

## Home Assistant integration

- Installing [tagalong](https://github.com/jphein/tagalong), at the reviewed Git revision [`72a28318a9898e08c106edd38353250d88f5b417`](https://github.com/jphein/tagalong/tree/72a28318a9898e08c106edd38353250d88f5b417), for the first test. Confirm which revision actually gets installed.
- The integration maintains a GATT connection and subscribes to button notifications on service `FFE0`, characteristic `FFE1`; compatibility with these particular iTags still needs testing.
- A static security scan flagged that a nearby device may be able to impersonate an iTag and trigger button or presence events. Keep test automations low impact.
- The optional fleet health script defaults to HTTP when sending a Home Assistant token; use a verified HTTPS endpoint if running it.
- HACS checks for updates but does not install them automatically. For a strict pin, back up `/config/custom_components/itag`, install the integration files from the reviewed commit above, remove the HACS repository tracking entry (not the integration files), verify the component directory remains, and restart Home Assistant. Confirm the installed revision before relying on the pin.

## Home Assistant: next steps

Leave this section open for the integration work:

- Inspect the Bluetooth advertisement and GATT services.
- Check whether Home Assistant can see button presses through the existing Bluetooth setup.
- Compare the stock firmware path with BTHome or another BLE approach.
- Test battery reporting and real battery life.
- Document pairing, automation setup, and any limitations.
