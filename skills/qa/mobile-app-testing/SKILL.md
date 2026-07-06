---
name: mobile-app-testing
description: Testing React Native/Expo apps — component tests with React Native Testing Library, e2e flows with Maestro, an iOS+Android device matrix, the mobile-specific checklist (cold start, offline, permissions, deep links, keyboard, orientation, OTA), and simulator/emulator evidence capture. Use when testing a `stack=mobile-react-native` feature.
---

# Mobile App Testing (React Native / Expo)

Mobile bugs cluster in places web QA never sees: process death, revoked permissions, flaky networks, split keyboards, and OTA-update skew. Test the app the way the OS actually treats it, on more than one device, with captured evidence per step.

## Two layers of automated tests

**Component / unit — React Native Testing Library.** Render components, query by accessibility, assert on user-visible output. Query the way assistive tech does; never reach into instance internals.

```ts
const { getByRole, getByText } = render(<CheckoutButton total={499} />);
fireEvent.press(getByRole('button', { name: /pay/i }));
expect(getByText('Processing')).toBeTruthy();
```

Put branch logic, formatting, validation, and reducer/state behavior here — it's fast and runs in CI on every push.

**E2E — Maestro flows.** Write flows as YAML, selecting by **accessibility id** (`testID` / `accessibilityLabel`), not by raw text coordinates. Keep flows short and journey-focused (launch → sign in → core action → verify).

```yaml
appId: com.multica.app
---
- launchApp:
    clearState: true
- tapOn:
    id: "email-input"
- inputText: "qa+${timestamp}@multica.test"
- tapOn: { id: "continue-button" }
- assertVisible: { id: "home-header" }
```

Always `clearState` at flow start so each run is isolated. Give every interactable a stable `testID` in the app code — it is the mobile equivalent of a role selector.

## Device matrix — never test on one device

At minimum run against:

- **iOS** — a current simulator (and one older iOS major if the app supports it).
- **Android** — a current emulator **plus at least one low-end Android profile** (e.g. low RAM / older API). Low-end Android is where jank, ANRs, and OOM kills surface that never appear on a fast iPhone.

Note screen sizes with notches/cutouts and at least one small-width device for layout.

## Always-check mobile checklist

These are the failure modes unique to mobile — verify every one for any feature that touches them:

- **Cold start**: launch from killed state (not warm resume). Check startup time, no blank/flashing splash, correct initial route.
- **Offline / flaky network**: airplane mode and slow-network — graceful errors, retries, queued writes, no data loss, no infinite spinner.
- **Permissions flows**: first-time grant, deny, and "deny then enable in Settings" for camera, photos, notifications, location. The app must handle denial without crashing.
- **Deep links**: cold-start and warm deep link to the target screen, including links requiring auth (should route through login then continue).
- **Keyboard**: input not covered by keyboard, `KeyboardAvoidingView` behavior, return-key navigation, dismiss on scroll/tap-out.
- **Orientation**: rotate on screens that support it; state preserved across rotation; locked screens stay locked.
- **OTA-update compatibility (Expo Updates)**: a JS bundle pushed OTA must run against the **installed native binary**. Verify no new native module / permission is required by the JS change — that needs a store build, not OTA. Test the update-apply and rollback path.
- **Background/foreground**: send to background mid-flow and resume; timers, sockets, and in-progress uploads recover.

## Evidence capture

Every executed flow produces artifacts:

- **Screen recording** of the full flow (Maestro records; simulator/emulator screen record otherwise).
- **Screenshot per meaningful step**, named by test case id.
- Device + OS version noted alongside each artifact.

Attach these to the issue (QA evidence) and to any bug filed. A mobile bug report without device/OS and a recording is not reproducible — see `bug-report-standards`.

## Anti-patterns

- Testing only on the fast iOS simulator; skipping low-end Android.
- Maestro flows that tap by screen coordinates or literal text instead of `testID`.
- Not clearing state between flows.
- Assuming an OTA JS change is safe when it references a new native capability.
- Ignoring the permission-denied and offline branches because "the happy path works".
- Filing a mobile bug with no device/OS/recording.

## Final step

Run the matrix, capture evidence per case, file failures with correct priority, and attach recordings/screenshots to the issue before advancing it toward `Done`.
