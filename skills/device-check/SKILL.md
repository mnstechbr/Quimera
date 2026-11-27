---
name: device-check
description: "Use when a mobile app change needs to be seen running: after a change to screens, navigation or device behaviour, before a delivery to the owner, and before a store build. Runs the app on an emulator, simulator or phone, has a tester follow a scenario through device automation, and keeps screenshots and logs as evidence."
---

# Device check

A mobile change is not done because the types pass. This skill puts the app on a device, walks through the scenario the change affects, and brings back screenshots and logs that the `verification` gate and the reviewers can use.

## When

| Moment | Device | Who |
|---|---|---|
| While building a screen | Emulator or simulator, with live reload | You, or the device tester for a full scenario |
| End of a task that changed screens or device behaviour | Emulator or simulator | Device tester |
| Before a delivery to the owner, and before a store build | A real phone for each platform the release targets | Device tester, or the owner with your scenario |

An emulator proves "works on the emulator". A claim that it works on the phone needs the phone (`verification`, "Works on the device").

## Before the first check in a project

Find out, once, and record the answers in `AGENTS.md` under "Commands":

1. Which targets this machine can run: an Android emulator needs the Android SDK; the iOS Simulator runs only on macOS; a phone needs a cable or the same network and developer mode.
2. How the tool you work in controls a device (device automation, screenshots, logs). Your tool's adapter says which options exist. If none is set up, say so and ask the owner before installing anything.
3. The commands to start the dev server and to open the app on each target.

Starting an emulator and the first build for a device are costly actions (`QUIMERA.md`, "Costly actions"): check free memory and disk, say what they cost, and ask once.

## The check

1. **Write the scenario** from the plan and the implementer's report: the screens, the steps, the expected result of each step, and the hard states to force (no network, empty data, error, largest system font, dark mode, back button, background and back). Use only test accounts and test data.
2. **Prepare the device:** start the dev server and the emulator or connect the phone, open the app, and confirm it shows the current code (a visible change, the version, or a fresh reload).
3. **Dispatch the device tester** (tier: fast; standard when the scenario needs judgment about layout) with `references/tester-brief.md` filled in. For a short check during building you may do the steps yourself, with the same evidence.
4. **Read the report.** Every fail and every "could not test" is a finding until you explain it. Look at the screenshots yourself before accepting a pass on anything visual.
5. **Stop what you started.** Stop the emulator and the dev server when the check ends, unless the owner asked to keep them running, and say that they stopped.
6. **Keep the evidence out of the repository.** Screenshots and logs stay in scratch; pass their paths to `code-review` (the mobile platform and interface specialists use them) and summarize the result in the task report.

## Rules

- The tester reports what it saw; you decide what it means. Do not send the tester to fix code.
- A crash, a frozen screen or a red error screen fails the check, even if the steps were completed.
- If the same step fails twice after fixes, the failure budget applies (`QUIMERA.md`, "Verification").
- Never sign in with the owner's or a real customer's account on a shared or cloud device.

## Provenance

Original to Quimera. The emulator-versus-phone rule and costly-action handling follow `QUIMERA.md` and the `verification` skill.
