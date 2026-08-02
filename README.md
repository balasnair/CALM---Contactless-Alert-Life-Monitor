# CALM---Contactless-Alert-Life-Monitor
**"We don't just catch falls, we catch silence too."**

A passive, wearable-free embedded monitoring system designed for elderly and mobility-impaired individuals living alone. Built for Intium 2026 (AI & Embedded Innovation Challenge).

## Problem

Falls and prolonged unnoticed inactivity are two of the most critical risks facing elderly individuals living independently. Existing solutions — wearable panic buttons, manual call systems — depend on the user's ability to physically act, which is often compromised precisely when help is needed most.

## Solution

A single PIR motion sensor drives two parallel detection modes on shared hardware (Arduino Uno):

- **Fall Detection Mode** — Detects sustained absence of motion past a confirmation window, filtering out false positives from routine movement.
- **Inactivity Monitoring Mode** — Tracks a rolling time window for any detected presence; extended silence triggers a distinct alert.

Both modes route through a shared servo + buzzer output, with differentiated alert patterns (rapid pulse for fall emergencies, steady pulse for inactivity check-ins) — allowing a caregiver to assess urgency at a glance.

## Hardware

- Arduino Uno
- PIR Motion Sensor
- Servo Motor
- Buzzer

## Circuit

| Component | Pin |
|---|---|
| PIR Signal | D2 |
| Servo Signal | D9 |
| Buzzer + | D8 |

## Simulation

Validated via Tinkercad Circuits simulation — both fall-detection and inactivity-monitoring logic confirmed via Serial Monitor output prior to physical build.

## Future Scope

Integration of gesture-coded messaging using the existing sensor infrastructure — enabling patients to communicate specific needs (water, discomfort, emergency) through a counted-gesture interface, extending the system from passive monitoring to active communication support.
