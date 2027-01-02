# Design a smart home hub: the system design interview breakdown

**The prompt:** "Design the cloud and local hub software for smart-home devices: lights, plugs, thermostats and door sensors connect to a hub in the house, the homeowner's app controls them remotely, and routines trigger on time or on events (motion at night → hallway light)."

The interview is about **control that must work inside the house with or without the cloud, an event model that triggers automations, and device identities that cannot be spoofed**.

## 1. Clarify in one breath
- Actors: devices (Zigbee/Z-Wave/Wi-Fi/Thread), local hub (always-on gateway), homeowner app (local + remote), cloud (registry, remote relay, automation backup, OTA).
- Objects: `home` (members, roles), `device` (id, type, capabilities, state), `routine` (trigger, conditions, actions), `event` (device, attribute, value, ts), `command`.
- Targets: light on in <200ms locally; remote control when away; routines run even if the internet is down; thousands of devices per hub.

## 2. Local-first: the hub owns device state
- Devices talk to the hub over a local radio; the hub keeps the **authoritative current state** per device and exposes a local API to the app on the same LAN (discovered via mDNS). Routines run on the hub, evaluating events against their triggers and issuing commands to devices. That is how the hallway light works when the ISP is down.
- The cloud holds a synced replica of state for remote access and for app history; the hub pushes state changes and receives commands. Each command has an id and a target state (`desired: on, brightness 60%`), not an action sequence — devices and the hub converge to desired state (level-triggered, not edge-triggered) so a retried command or a missed event self-heals.
- Multi-hub homes (or Thread border routers) complicate "who owns the device": one hub claims each device, others act as relays. Claim is a lease in the cloud registry.

## 3. Device onboarding and identity
- Pairing: device broadcasts; hub pairs using a network key (Zigbee) or QR/thread code; keys stored in the hub's secure storage. The hub presents a certificate to the cloud per home, and the app authenticates as a member with roles (owner can pair, guest can control only).
- Spoofing: commands are signed/encrypted on the local link or scoped to the hub's network; a device can only report its own state. Cloud accepts telemetry only from the registered hub of that home.

## 4. Routines and eventing
- A routine = trigger (time schedule, device attribute change, geofence) + optional conditions (time window, home/away mode) + actions (device commands, notifications). Stored on the hub as data, not code, so the owner edits in the app and it deploys without a reboot.
- The hub runs a small event bus: devices publish attribute changes; the routine engine indexes triggers per event type and attribute, and dispatches matched routines. Debounce sensor floods (a motion sensor firing 10×/s) — a routine should fire on state changes, not every report, and each routine has a cooldown to avoid a light flickering.
- Time triggers run on the hub's clock with timezone/DST rules; if the hub was offline at the trigger time, it fires on reconnect with a "scheduled while offline" policy (catch up once, not 10 times).

## 5. Remote access and offline behaviour
- Remote path: app → cloud → persistent connection to hub (WebSocket, hub dials out — homes are behind NAT, so the hub keeps the outbound link) → hub executes → state echoes back. If the hub is offline, the cloud marks home `unreachable` and the app shows last known state with the time, not "off".
- Cloud outage: local control and routines unaffected; app on LAN discovers the hub directly. This is the availability answer the interviewer is fishing for.
- Cloud is the backup for routines edited while hub offline (sync on reconnect, last-writer-wins with version on routine, or conflict prompt).

## 6. What the interview is really checking
- Local authority and a cloud replica; desired-state commands and convergence.
- Device identity and per-home hub credentials; roles on the app side.
- Event-driven routine engine with debounce, cooldown and offline catch-up.
- Remote access via hub-initiated connection; explicit offline UX.

**Trade-offs to name:** local routines (fast, works offline) vs cloud routines (simpler to update, fails with internet); desired state convergence (self-healing, needs idempotent commands) vs action commands (simple, lost on retry); per-hub device claim (clear ownership) vs mesh sharing (resilient, contested); push telemetry to cloud (history) vs local only (privacy, bandwidth).

## 7. Follow-up that separates candidates
"The internet drops for two hours; in that time a scheduled routine is due and a motion sensor fires." Answer: local routines run on the hub on time and the motion routine fires normally. On reconnect, the hub uploads buffered state/events; the schedule routine must not re-run (it already ran locally) — the cloud compares last-run ids, not just timestamps, so the duplicate is suppressed.

## 8. The 60-second summary
Hub owns local device state and runs routines on a local event bus → commands are desired-state with ids and converge → cloud syncs replica and relays remote commands over a hub-dialled connection → pairing with keys and hub certificates, roles for app users → offline = local still works, cloud shows last-known state.
