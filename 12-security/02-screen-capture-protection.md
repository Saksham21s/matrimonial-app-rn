# Screen Capture Protection -- Preventing Visual Data Leaks

## Why Screen Capture Protection Matters

In a social discovery app, users browse personal profiles with photos, private information, and intimate details. Without screen capture protection:

- A user's profile photos could be screenshotted without their knowledge
- Private chat conversations could be recorded
- Sensitive form data could be captured during editing
- Malicious apps could record the screen in the background

Screen capture protection is a standard security feature for apps handling personal data. It prevents both accidental exposure and intentional data theft.

## How Screen Capture Prevention Works

```mermaid
flowchart TD
    subgraph UserAction["User Actions Blocked"]
        Screenshot["Screenshots\nBlocked on protected screens"]
        Record["Screen Recording\nPrevented on protected screens"]
        Cast["Screen Mirroring\nBlocked on protected content"]
        Overlay["Overlay Apps\nBlocked from reading content"]
    end

    subgraph iOS["iOS Implementation"]
        iOS1["UIScene: Prevents screenshot capture"]
        iOS2["UITextField: Secure text entry"]
        iOS3["No notification to user (silent block)"]
    end

    subgraph Android["Android Implementation"]
        Android1["FLAG_SECURE: Window flag"]
        Android2["Prevents screenshots + recordings"]
        Android3["Shows black screen instead of content"]
        Android4["User sees toast 'Can't capture screen'"]
    end

    subgraph Expo["Expo API (Cross-platform)"]
        Expo1["ScreenCapture.preventScreenCaptureAsync()"]
        Expo2["ScreenCapture.allowScreenCaptureAsync()"]
    end

    UserAction --> iOS
    UserAction --> Android
    iOS --> Expo
    Android --> Expo
```

## Platform Implementation Details

### iOS

iOS does not have a true screenshot prevention API. Instead, it uses:
- The `UIScene` configuration to prevent airplay mirroring
- Secure text fields for sensitive input
- Application lifecycle hooks to clear sensitive data from the view hierarchy

The expo-screen-capture library uses `UIApplication`'s notification system to detect screenshot events, but cannot prevent the hardware screenshot (volume up + power). On iOS, the focus is on notifying the user and preventing mirroring.

### Android

Android provides `FLAG_SECURE` -- a window flag that prevents the screen from appearing in:
- Screenshots (shows a black/gray screen instead)
- Screen recordings (shows a black/gray screen instead)
- Non-secure displays (like screen mirroring or projection)

```xml
<!-- Android: Equivalent native flag -->
<activity
    android:name=".SensitiveActivity"
    android:screenOrientation="portrait"
    android:windowSoftInputMode="adjustResize">
    <!-- FLAG_SECURE is set programmatically, not in manifest -->
</activity>
```

## The Reference Counting Pattern

Because multiple sensitive screens can be mounted simultaneously (bottom tabs), the app uses a module-level counter:

```javascript
// Module-level counter -- shared across ALL hook instances
let activePrivacyBlocks = 0;

const useScreenPrivacy = (disabled = false) => {
  useEffect(() => {
    if (disabled) return;

    // Increment counter and prevent capture
    activePrivacyBlocks++;
    ScreenCapture.preventScreenCaptureAsync('privacy-global').catch(() => {});

    return () => {
      // Decrement on unmount
      activePrivacyBlocks = Math.max(0, activePrivacyBlocks - 1);

      // Only allow when ALL screens unmount
      if (activePrivacyBlocks === 0) {
        ScreenCapture.allowScreenCaptureAsync('privacy-global').catch(() => {});
      }
    };
  }, [disabled]);
};
```

**Why a counter instead of a boolean?**

| Scenario | Boolean Approach | Counter Approach |
|----------|-----------------|-----------------|
| Screen A (sensitive) mounts | prevent() | counter=1, prevent() |
| Screen B (sensitive) mounts | prevent() (redundant) | counter=2 |
| Screen A unmounts | allow() (WRONG -- B is still mounted!) | counter=1, still prevented |
| Screen B unmounts | allow() | counter=0, allow() |

## Screens That Need Protection

| Screen | What It Protects | Priority |
|--------|-----------------|----------|
| Profile Details | User photos, personal info | High |
| Photo Viewer | Full-resolution private photos | High |
| Chat Room | Private conversations | High |
| My Profile | Own personal data | Medium |
| Edit Profile | Sensitive form data | Medium |
| Registration | Phone number, personal details | Medium |

## Granular vs Global Protection

The app uses a single global privacy block with tag `'privacy-global'`. This means:

- When any sensitive screen is visible, capture is prevented
- When ALL sensitive screens are gone, capture is allowed
- There is no per-screen granular control

**Why not per-screen granular control?** The Expo screen-capture API supports named blocks, but the reference counter pattern is simpler and achieves the same result. Multiple calls to `preventScreenCaptureAsync` with the same tag are idempotent.

## Limitations

| Limitation | Impact | Mitigation |
|-----------|--------|------------|
| iOS cannot block hardware screenshot | User can still press hardware buttons | iOS shows a brief flash when screenshot is taken; app can detect with screenshot notification listener |
| Android FLAG_SECURE blocks legitimate use | User cannot screenshot protected content to save/share | Provide in-app share functionality for photos |
| Screen recording detection varies | Some third-party screen recorders may bypass flags | Regular security audits |
| Developer mode allows bypass | `adb` commands can disable FLAG_SECURE | Production builds should have developer mode disabled |

## Testing Screen Capture Protection

```javascript
test('prevents screen capture when mounted', () => {
  const mockPrevent = jest.spyOn(ScreenCapture, 'preventScreenCaptureAsync');
  const { unmount } = renderHook(() => useScreenPrivacy());
  expect(mockPrevent).toHaveBeenCalled();
  unmount();
});

test('allows screen capture after all instances unmount', () => {
  const mockAllow = jest.spyOn(ScreenCapture, 'allowScreenCaptureAsync');
  const { unmount: unmount1 } = renderHook(() => useScreenPrivacy());
  const { unmount: unmount2 } = renderHook(() => useScreenPrivacy());
  
  // Unmount one -- should NOT allow
  unmount1();
  expect(mockAllow).not.toHaveBeenCalled();
  
  // Unmount the last one -- should allow
  unmount2();
  expect(mockAllow).toHaveBeenCalled();
});
```

## Common Mistakes

1. **Not using a counter** -- Without the reference counter pattern, unmounting one sensitive screen while another is still mounted would re-enable screen capture.

2. **Calling allowScreenCaptureAsync too many times** -- Multiple calls to allow when the counter is already at 0 can cause undefined behavior.

3. **Not catching errors** -- The native screen capture API can fail on some devices. Always `.catch(() => {})` to prevent crashes.

4. **Protecting non-sensitive screens** -- Not every screen needs protection. Only protect screens that show sensitive data to avoid over-blocking.

## Where To Go Next

- [Data Security](./01-data-security.md) -- Broader data protection strategy
- [Screen Privacy Hook](../08-hooks-and-patterns/05-screen-privacy-hook.md) -- The hook that implements this pattern
- [Token Management](./03-token-management.md) -- Protecting auth tokens
