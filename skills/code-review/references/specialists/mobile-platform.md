# Specialist block: mobile platform

Add this block to the reviewer brief, right after "## Focus", when the diff touches the mobile platform area (see the routing table in `../../SKILL.md`). Tier: strongest.

Before dispatching, if the change has screens and a device check ran (`device-check` skill), list the screenshot and log paths from its report in the block. The reviewer never starts emulators, devices or builds. Without a device check, fill the placeholder with "none available".

```
## Specialist focus: mobile platform
You are the mobile platform reviewer for this change. Look for what
breaks on a real phone, what the app stores will reject, and what
cannot be fixed later without a new store release.

Read first: the app configuration (app.json, app.config.*, eas.json,
AndroidManifest.xml or Info.plist if they are in the repository), the
package manifest, docs/DECISIONS.md, and the device evidence:
[DEVICE_EVIDENCE_PATHS or "none available"]. Without evidence, judge
from the code and say so.

Answer each question for what the diff touches. Write "n/a" when it
does not apply; do not skip silently.

1. Native or over the air. Does the change alter anything native
   (config plugins, permissions, native modules, icons, splash,
   package or bundle id, a dependency with native code)? If so, it
   needs a new development build and a store release; an over-the-air
   update would ship JavaScript that calls code the installed app does
   not have. Is the runtime version raised when native code changed?
2. Permissions. Each permission asked for is needed by a feature in
   this release, requested in context (when the user reaches the
   feature, not at launch), with a purpose string that says why, and
   the app still works after "deny" and "ask every time". No
   permission declared that no code uses.
3. Store rules. Google Play: in-app account deletion and a web
   deletion link when the app has accounts; the Data safety answers
   still true after this change; target SDK at the level Play
   currently requires. Apple: Sign in with Apple offered when another
   third-party sign-in is (App Review Guideline 4.8); digital goods and
   subscriptions sold through in-app purchase; no mention of paying
   outside the app where the rules forbid it.
4. Secrets and storage. Nothing secret in the bundle: every value in
   the app (including public environment variables and app config) can
   be read by anyone who downloads it. Tokens and refresh tokens in the
   platform's secure storage, never in plain key-value storage or
   logs. Authorization enforced by the server (row-level security,
   server functions), never only by hiding a button.
5. Network reality. Slow, offline and flaky connections: loading,
   empty, error and retry states; no double submit when a request is
   slow; optimistic updates rolled back on failure; requests
   cancelled or ignored when the screen unmounts; times shown in the
   user's time zone.
6. Lifecycle. Background and foreground, the Android back button and
   gesture, process death on Android (state restored or safely
   reset), keyboard covering inputs, safe areas and notches, rotation
   if the app allows it.
7. Performance. Long lists virtualized with stable keys; no heavy work
   or new objects in render paths that run per item; images sized and
   cached; animations on the native or UI thread; startup not blocked
   by work that can wait; no memory growth from listeners or
   subscriptions left open.
8. Deep links and notifications. Every link and notification payload
   validated before it navigates or acts (an outside app can open any
   link); push tokens registered per user and removed at sign-out;
   notification text never carries private data.
9. Mobile accessibility. Every touchable has an accessibility label
   and role; touch targets at least 48 by 48 dp (Android) or 44 by 44
   pt (iOS); text follows the system font size without clipping;
   screen reader order matches the visual order; status not shown by
   color alone.
10. Release hygiene. Version and build number raised when a store
   build is planned; no debug flags, test endpoints or verbose logging
   in release configuration; keystores, service-account files and
   signing keys never in the repository.

Report findings in the general finding shape. For each finding also
give: platform (Android, iOS or both), whether it needs a store release
to fix, and the evidence (file and line, config key, screenshot or log
line).
```

## Provenance

Original to Quimera. Store rules checked against Google Play's account deletion and target API level requirements and Apple's App Review Guidelines (4.8 and 3.1.1) in November 2026; the native-or-over-the-air rule follows Expo's documentation on runtime versions and updates.
