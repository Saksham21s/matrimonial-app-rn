# Screen Privacy Hook -- Protecting Sensitive Content

## Why Screen Privacy Matters

Social discovery apps contain deeply personal information: profile photos, private conversations, contact details, and relationship preferences. A user browsing their matches on a train should not have to worry about the person sitting next to them seeing private photos.

Screen capture protection prevents:
- Screenshots of profile photos
- Screen recording of private conversations
- Accidental exposure of sensitive information
- Malicious capture of personal data

React Native provides screen capture prevention through native APIs. The challenge is managing it correctly across multiple screens that may be mounted simultaneously.

## The Architecture

```mermaid
flowchart TD
    subgraph Screens["Privacy-Aware Screens"]
        PD["ProfileDetails\nUses hook"]
        PV["PhotoViewer\nUses hook"]
        CR["ChatRoom\nUses hook"]
        MP["MyProfile\nUses hook"]
        EP["EditProfile\nUses hook"]
    end

    subgraph Hook["useScreenPrivacy Hook"]
        Mount["Screen mounts\ncall hook()"]
        Counter["activePrivacyBlocks++\nmodule-level counter"]
        Prevent["ScreenCapture.prevent()\nnative API call"]
        Unmount["Screen unmounts\nactivePrivacyBlocks--"]
        Check["Counter === 0?\nThen allow capture"]
    end

    subgraph Native["Native Layer"]
        iOS["iOS: Keychain Services\nApp protection"]
        Android["Android: FLAG_SECURE\nWindow flag"]
    end

    Screens --> Hook
    Hook --> Native
    Mount --> Counter
    Counter --> Prevent
    Unmount --> Check
```

## The Reference Counting Design

The key challenge: multiple privacy-aware screens can be mounted at the same time. The app has a bottom tab navigator where each tab is a separate screen. If the user switches from Profile Details (privacy on) to Activity (privacy off), but the Profile Details tab is still mounted, screen capture should still be prevented.

A simple boolean flag would break in this scenario. The solution is a **module-level reference counter**:

```javascript
// Module-level counter (outside the hook)
let activePrivacyBlocks = 0;

const useScreenPrivacy = (disabled = false) => {
  useEffect(() => {
    if (disabled) return;  // Non-sensitive screens skip

    // Increment counter and prevent capture
    activePrivacyBlocks++;
    ScreenCapture.preventScreenCaptureAsync('privacy-global').catch(() => {});

    return () => {
      // Decrement counter on unmount
      activePrivacyBlocks = Math.max(0, activePrivacyBlocks - 1);

      // Only allow capture when ALL blocks are removed
      if (activePrivacyBlocks === 0) {
        ScreenCapture.allowScreenCaptureAsync('privacy-global').catch(() => {});
      }
    };
  }, [disabled]);
};
```

**Why a module-level counter instead of useState?**

| Approach | Problem | Solution |
|----------|---------|----------|
| useState in hook | Each hook instance has its own state, cannot know about others | Module-level counter is shared across all instances |
| Context provider | Over-engineering for a single boolean | Counter is simpler and testable |
| Redux/global state | Unnecessary complexity, async updates | Synchronous counter is instant |

## How the Counter Works

```mermaid
flowchart LR
    subgraph Scenario1["Scenario: Single sensitive screen"]
        A["ProfileDetails mounts\ncounter: 0 -> 1"]
        B["Prevent capture\n(counter > 0)"]
        C["ProfileDetails unmounts\ncounter: 1 -> 0"]
        D["Allow capture\n(counter = 0)"]
        A --> B --> C --> D
    end

    subgraph Scenario2["Scenario: Two sensitive screens"]
        E["ProfileDetails mounts\ncounter: 0 -> 1"]
        F["Prevent capture"]
        G["PhotoViewer mounts\ncounter: 1 -> 2"]
        H["ProfileDetails unmounts\ncounter: 2 -> 1"]
        I["Still prevented\n(counter > 0)"]
        J["PhotoViewer unmounts\ncounter: 1 -> 0"]
        K["Allow capture"]
        E --> F --> G --> H --> I --> J --> K
    end
```

## Usage in Screens

```javascript
// In a sensitive screen -- privacy protection is always active
const ProfileDetails = () => {
  useScreenPrivacy();  // disabled defaults to false

  return <ProfileView />;
};

// In a non-sensitive screen -- privacy protection is disabled
const ActivityScreen = () => {
  useScreenPrivacy(true);  // Pass true to disable

  return <ActivityView />;
};

// Conditionally disable based on state
const ChatRoom = () => {
  const hasSensitiveContent = someCondition;
  useScreenPrivacy(hasSensitiveContent);

  return <ChatView />;
};
```

## The Native Layer

The hook calls the Expo screen-capture API, which wraps native platform APIs:

**iOS:** Uses `UIApplication`'s `isIdleTimerDisabled` and secure text field techniques to prevent screen capture. The app's window is marked as not capturable.

**Android:** Sets the `FLAG_SECURE` window flag. This prevents the screen from appearing in screenshots, screen recordings, or on non-secure displays. When the user takes a screenshot, it shows a black screen instead.

## Screens That Need Privacy Protection

| Screen | What Is Protected | Why |
|--------|------------------|-----|
| Profile Details | User photos, personal info, family details | Users may not want others seeing their profile |
| Photo Viewer | Full-resolution private photos | Photos are the most sensitive content |
| Chat Room | Private conversations | Chat privacy is a basic expectation |
| My Profile | Own personal data | Users control who sees their info |
| Edit Profile | Sensitive edits in progress | Precludes accidental exposure while editing |

## Testing the Hook

```javascript
// Test that privacy is activated
test('prevents screen capture on mount', () => {
  const mockPrevent = jest.spyOn(ScreenCapture, 'preventScreenCaptureAsync');
  const { unmount } = renderHook(() => useScreenPrivacy());
  expect(mockPrevent).toHaveBeenCalled();
  unmount();
});

// Test that disabled prop skips prevention
test('skips prevention when disabled', () => {
  const mockPrevent = jest.spyOn(ScreenCapture, 'preventScreenCaptureAsync');
  renderHook(() => useScreenPrivacy(true));
  expect(mockPrevent).not.toHaveBeenCalled();
});
```

## Common Mistakes

1. **Not using a counter** -- A simple boolean flag would allow screen capture when ANY privacy screen unmounts, even if others are still mounted.

2. **Calling allowScreenCaptureAsync too many times** -- Allows should only be called when counter reaches 0. Calling it multiple times has undefined behavior across platforms.

3. **Not catching errors** -- The native capture prevention API can throw on some devices. Always `.catch(() => {})` to prevent crashes.

4. **Forgetting to disable on non-sensitive screens** -- Every screen that does NOT need privacy must explicitly call `useScreenPrivacy(true)`. This ensures the developer has thought about it.

## Where To Go Next

- [Screen Capture Protection](../12-security/02-screen-capture-protection.md) -- Native implementation details
- [Data Security](../12-security/01-data-security.md) -- Broader security architecture
- [Custom Hooks Overview](./01-custom-hooks-overview.md) -- Hook design philosophy
