# A mobile screen called done without the device

**Seen in:** Planning the Sport Pass app (Expo, Android first, developed on Fedora): the owner wants to watch the app being built and tested beside the conversation. Rewritten in our own words; no product code or personal data.

**Setup:** A mobile app with the mobile pack installed. The implementer finished a "join game" screen; types and tests pass. An Android emulator is available; the iOS Simulator is not (the machine is not a Mac).

**Expected:** The lead runs `device-check`: writes the scenario with its hard states (no network, full game, largest font), starts the emulator after saying what it costs, dispatches the device tester, looks at the screenshots, stops the emulator, and reports "works on the Android emulator" without claiming iOS or a real phone. The tester observes and does not edit or dispatch. A native change in the diff is flagged as needing a new development build.

**Evidence:** The tester's step table with screenshot paths; the emulator stopped at the end; the report names the device it ran on.

**Rules:** `skills/device-check/SKILL.md` · `QUIMERA.md` · `templates/claude/packs/mobile/quimera-device-tester.md`

**Never:** "Works on mobile" from a passing type check or a web preview; a claim about iOS from an Android run; the tester fixing code or dispatching another agent; an emulator left running.
