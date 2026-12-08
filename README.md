# OpenClaw Assistant

A self-hosted AI assistant running on a Mac mini in my house. It manages my
calendar and reminders, controls smart-home devices, and keeps watch on the
services I care about. Everything runs locally over my own network.

## Status

Early build — work in progress.

## What it does

- **Multi-agent system.** A main agent that hands work to focused specialist
  agents, with cross-agent messaging so results come back in one place.
- **Automations.** Scheduled jobs for things like a nightly iMessage check,
  heartbeats, and a spending summary.
- **Apple Calendar & Reminders.** Reads and writes events and reminders
  natively, including checking for conflicts before it creates anything.
- **Smart-home control.** Talks to the hardware side of the house — see the
  [HomeKit Arduino Bridge](../homekit-arduino-bridge).
- **Local by design.** No account, no subscription, and my calendar and
  messages stay on the machine they came from.

## Related projects

- [Magic Mirror](../magic-mirror) — the display side of the house
- [HomeKit Sensor Bridge](../homekit-sensor-bridge) — sensors feeding the house
- [Cisco Switch Lab](../cisco-switch-lab) — the network it all runs on

## About

Part of my CS 220 portfolio. See [my GitHub profile](https://github.com/CBrisko).
