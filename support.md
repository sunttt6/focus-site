---
title: Focus — Support
---

# Support

Focus is an iOS app for shielding distracting apps and websites during
intentional focus sessions, with optional NFC tap-to-toggle.

## Common questions

### The shield shows but tapping "Yes, I want to use this app" just sends me to the home screen

That's expected. iOS doesn't let shield extensions open the host app
directly. After tapping "Yes", open Focus from your home screen — the
wait counter + break-duration picker will appear automatically.

If you have an NFC tag set to **"Unblock one app (skip wait)"** in
**Settings → Tag behaviour**, tapping your tag right after the shield
dismisses skips the wait counter and jumps straight to the duration
picker.

### Why doesn't Focus block sites in Chrome?

Apple's web-domain shielding works in Safari and any app that uses
Safari View Controller. Chrome on iOS uses Apple's WebKit under the
hood (Apple requires this on iOS), so most sites are shielded — but
Chrome can render some content outside the standard view controller,
which can bypass the shield. For reliable web shielding, use Safari.

### A focus session is stuck — apps stay blocked

Open Focus → tap the active profile in the Focus tab → "End focus".
If you're in strict mode for a profile, you need to tap your paired
NFC tag.

Last resort: iOS Settings → Screen Time → "Apps with Screen Time
Access" → revoke Focus. That clears all shields immediately. You'll
need to re-grant Screen Time access when reopening Focus.

### Will Focus run on my Apple Watch or iPad?

iPad: yes (Focus is universal). Apple Watch and Vision Pro: not yet.

## Contact

Open an issue at [github.com/sunttt6/Focus/issues](https://github.com/sunttt6/Focus/issues).
