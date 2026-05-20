---
title: Focus — Privacy Policy
---

# Privacy Policy

_Last updated: 19 May 2026_

Focus is built so you can intentionally take time away from distracting
apps and websites. Privacy is a feature: **everything Focus does happens
on your device.**

## TL;DR

- We do **not** collect, transmit, sell, or share any personal data.
- Focus runs entirely on your iPhone or iPad. There is no Focus server,
  no Focus account, and no Focus analytics service.
- Apps and websites you shield, the schedules you set, and the tap
  history on your NFC tags are stored only in your device's local
  storage (a sandboxed App Group container) and never leave it.
- We use Apple's Screen Time / Family Controls APIs strictly as Apple
  designed them: opaque tokens identify what to shield, and we never
  see human-readable names, bundle IDs, or browsing data.

## What data Focus stores on your device

Focus uses the iOS App Group container (`group.com.thomascassaro.FocusMVP`)
and standard `UserDefaults` to store the following information **locally
on your device only**:

| Data | Purpose |
|---|---|
| Profiles you create (names, icons, tints, the apps and categories you've chosen to shield) | Letting you switch between focus modes |
| Schedules (start/end time, weekdays, which profile) | Auto-starting and auto-ending sessions |
| Aggregate session stats (count of sessions, count of breaks, total focused seconds) | Showing you progress in the Activity tab |
| Tag behaviour (which action runs when an NFC tag is tapped) | Driving the tag flow |
| The state of the active session (which apps are shielded, when the session started) | Re-applying the shield after a timed break |

Focus never asks for your name, email, phone number, contacts,
location, or any other personal information. We do not maintain user
accounts.

## What Focus does **not** see, even on your device

Apple's Family Controls framework provides Focus with opaque tokens
(`ApplicationToken`, `ActivityCategoryToken`, `WebDomainToken`) that
identify apps and websites without revealing any human-readable
identity. Focus can use these tokens to apply or remove shielding, but
**Focus itself has no way to read the bundle IDs, app names, browsing
history, or screen-time durations behind the tokens** — Apple
deliberately keeps that opaque to protect your privacy.

## Network activity

Focus makes no network requests of its own. The only network activity
that may occur from your device while using Focus is Apple's own — for
example, iOS may periodically sync App Group state across your iCloud
devices if you have iCloud enabled. That sync is handled by iOS, not by
Focus, and is governed by [Apple's privacy policy](https://www.apple.com/legal/privacy/).

## Third-party services

Focus uses zero third-party analytics, advertising, crash-reporting,
or attribution SDKs.

## Permissions Focus asks for

| Permission | Why |
|---|---|
| Screen Time (Family Controls) | Required to display the app picker and apply shielding to the apps and websites you choose |
| Notifications | (Optional) For future timed-session reminders. Skip this and Focus still works |
| NFC | Required only if you use physical Focus tags |

You can revoke any of these at any time in iOS Settings, and Focus will
stop the corresponding feature without affecting your data.

## Data retention and deletion

Because Focus stores no data outside your device, you control retention
completely:

- **Delete a single profile / schedule / tag setting:** in-app, under
  the corresponding tab.
- **Reset everything:** Settings → "Reset profiles to presets" clears
  custom profiles. To wipe everything, uninstall Focus — iOS removes
  the App Group container and all stored data with it.

## Children

Focus is not directed at children under 13. Focus uses Apple's
"individual" Family Controls authorization (not the "child" variant)
and is intended for self-imposed digital wellness on your own device.

## Changes to this policy

If the policy meaningfully changes, the updated version will be
published at this URL and the "last updated" date above will move.
Material changes will be flagged in-app.

## Contact

Open an issue at [github.com/sunttt6/Focus/issues](https://github.com/sunttt6/Focus/issues)
or email the developer at the address on the GitHub profile.
