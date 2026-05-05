# Component Library -- Building Blocks of the UI

## Why a Component Library Matters

A component library is the second layer of a design system (after tokens). It turns raw values (colors, spacing) into reusable pieces that developers can compose to build screens.

Without a component library, every screen reinvents the wheel:
- Each developer writes their own button
- Each form has different-looking inputs
- Each list has different empty states
- Toasts, modals, and error screens look different everywhere

A good component library gives you:
- **Visual consistency** -- Same button looks same everywhere
- **Development speed** -- New screens are assembly, not creation
- **Accessibility by default** -- One place to fix accessibility for all buttons
- **Design system enforcement** -- Developers cannot accidentally break the design

## Atomic Design Hierarchy

```mermaid
flowchart TD
    subgraph Atoms["Atoms\n(Basic building blocks)"]
        Text["Text\nTypography styles"]
        Icon["Icon\nSVG/vector icons"]
        Spacer["Spacer\nConsistent gaps"]
        Gradient["Gradient\nLinear gradients"]
    end

    subgraph Molecules["Molecules\n(Combined atoms)"]
        Button["GradientButton\nText + Gradient + Touchable"]
        Input["Input\nLabel + TextInput + Error"]
        Avatar["ProfileAvatar\nImage + OnlineDot"]
        Chip["Chip\nText + Pressable + Icon"]
    end

    subgraph Organisms["Organisms\n(Complex UI sections)"]
        Card["MatchCard\nAvatar + Name + Actions"]
        Header["ScreenHeader\nBack + Title + RightAction"]
        Modal["ConfirmationModal\nTitle + Message + Buttons"]
        List["EmptyState\nIcon + Title + Action"]
    end

    subgraph Templates["Templates\n(Layout containers)"]
        Screen["ScreenContainer\nSafeArea + Scroll + Padding"]
        Footer["StickyFooter\nFixed bottom bar"]
        Overlay["OverlayLayout\nModal overlay + content"]
        Toast["ToastProvider\nNotification system"]
    end

    Atoms --> Molecules
    Molecules --> Organisms
    Organisms --> Templates
```

## Atoms -- The Smallest Pieces

### Text Component

A text component enforces the typography system. Developers cannot accidentally use a wrong font size:

```javascript
// Usage: <Text variant="heading" color="primary">Hello</Text>
// Instead of: <Text style={{ fontSize: 24, fontFamily: 'Poppins-Bold' }}>Hello</Text>
```

The text component accepts a `variant` prop that maps to the typography styles defined in the design tokens. This is the single most impactful atom because text is everywhere.

### Icon Component

Icons are SVGs rendered as React Native components. Key decisions:

| Decision | Why |
|----------|-----|
| Use SVGs, not font icons | Better rendering at all sizes, easier to animate |
| Use single color + size props | Keeps icons simple and consistent |
| Prefer filled over outlined | Filled icons are more visible on mobile screens |

### Gradient Component

Gradients are used for primary buttons, premium badges, and section backgrounds:

```javascript
// Encapsulates the LinearGradient from expo-linear-gradient
// With consistent start/end point configuration
```

## Molecules -- Common Combinations

### GradientButton

The most-used molecule in the app. It combines text, gradient background, touch feedback, and loading state:

```javascript
<GradientButton
  title="Continue"           // Text to display
  onPress={handlePress}      // Action on tap
  loading={isLoading}        // Show spinner instead of text
  disabled={!isValid}        // Gray out when not ready
  gradientColors={['#A59AEC', '#5429CC']}  // Gradient stops
/>
```

**States every button must handle:**

```mermaid
flowchart LR
    Default["Default\nNormal appearance"] --> Pressed["Pressed\nDarker with opacity"]
    Default --> Disabled["Disabled\nGrayed out, no interaction"]
    Default --> Loading["Loading\nSpinner, no text"]
    Loading --> Success["Success\n(Optional) Brief checkmark"]
    Loading --> Error["Error\n(Optional) Brief shake animation"]
```

### Input Field

Form inputs are complex because they need labels, error states, helper text, icons, and keyboard customization:

```javascript
<Input
  label="Phone Number"        // Floating label
  value={phoneNumber}         // Controlled value
  onChangeText={updateField}  // Update handler
  error={errors.phoneNumber}  // Error message
  keyboardType="phone-pad"    // Platform-specific keyboard
  leftIcon={<PhoneIcon />}    // Prefix icon
/>
```

**Error handling pattern:**

```javascript
// Error appears as:
// 1. Border turns red (immediate visual feedback)
// 2. Error message appears below input (contextual explanation)
// 3. Screen-level error shows at the top (general failures)
```

### OTP Input

OTP input is deceptively complex. It needs to handle:
- Auto-focus on the first digit
- Auto-advance to the next input on digit entry
- Paste handling (users paste 6-digit codes)
- Backspace to go back
- Timer with resend functionality

```javascript
<OtpInput
  code={otp}
  setCode={setOtp}
  length={6}                 // Number of digits
  onCodeFilled={handleVerify} // Auto-submit when all digits entered
  error={error}
/>
```

### Chip Group (Multi-select)

Used extensively for partner preferences, hobbies, and interest tags:

```javascript
<ChipGroup
  options={hobbies}
  selected={selectedHobbies}
  onSelect={toggleHobby}
  max={5}                    // Maximum selections
  label="Select your hobbies"
/>
```

**Key UX decisions:**
- Chips wrap naturally (flexWrap layout)
- Selected chips have filled background, unselected have outline
- A "max" limit shows a toast when reached
- Search/filter available for long lists

### Toggle/Switch

Standard binary control with platform-native feel:

```javascript
<Toggle
  label="Show Online Status"
  value={showOnlineStatus}
  onValueChange={setShowOnlineStatus}
/>
```

## Organisms -- Complex UI Sections

### Match Card

The most important organism in the app. It shows profile photo, name, age, location, and action buttons:

```javascript
<MatchCard
  profile={profile}
  onInterest={handleInterest}
  onShortlist={handleShortlist}
  onBlock={handleBlock}
  isInterestSent={check.isInterestSent}
  isShortlisted={check.isShortlisted}
/>
```

The MatchCard must:
- Handle 10+ interaction states (interest sent, shortlisted, blocked, etc.)
- Show loading indicators per-action (not global loading)
- Navigate to profile details on tap
- Render efficiently in a FlashList (React.memo, useCallback)

### Screen Header

Consistent header across all screens:

```javascript
<ScreenHeader
  title="Profile Details"
  onBack={goBack}
  rightAction={<OptionsIcon onPress={openOptions} />}
/>
```

### Empty State

What users see when there is no data. Critical for first-run experience:

```javascript
<EmptyState
  icon="search-outline"
  title="No Matches Found"
  subtitle="Try adjusting your filters"
  actionLabel="Clear Filters"
  onAction={handleClearFilters}
/>
```

**When to show empty states:**

| Situation | Empty State |
|-----------|-------------|
| First time user | Welcome message with setup CTA |
| No search results | "Try different filters" suggestion |
| No activity (blocked, shortlisted) | "You haven't blocked anyone" |
| Network error | "Check your connection" with retry |

### Confirmation Modal

Standard confirmation dialog for destructive actions:

```javascript
<ConfirmationModal
  visible={showConfirm}
  title="Block User?"
  message="They will not be able to see your profile."
  confirmLabel="Block"
  cancelLabel="Cancel"
  onConfirm={handleBlock}
  onCancel={() => setShowConfirm(false)}
  destructive    // Red confirm button for dangerous actions
/>
```

## Templates -- Layout Containers

### Screen Container

Provides safe area insets, consistent padding, and optional scrolling:

```javascript
<ScreenContainer scroll={true}>
  {/* Content automatically gets correct padding */}
  {/* Android status bar is handled */}
  {/* Safe area on iPhone X+ is automatic */}
</ScreenContainer>
```

Uses `useSafeAreaInsets` from react-native-safe-area-context internally.

### Sticky Footer

Fixed bottom bar for primary actions (submit, save, continue):

```javascript
<StickyFooter>
  <GradientButton title="Save Preferences" onPress={handleSave} />
</StickyFooter>
```

**Why a separate footer component instead of just putting a button at the bottom?**
- The footer stays fixed while content scrolls behind it
- Keyboard pushes it up (keyboard-avoiding behavior)
- Consistent padding from bottom safe area
- Visual separation from content (top border shadow)

### Toast System

Global toast notifications for action feedback:

```javascript
// Wrap at app level
<ToastProvider>
  <RootNavigator />
</ToastProvider>

// Use anywhere
const { showToast } = useToast();
showToast('Profile updated!', 'success');
showToast('Network error', 'error');
showToast('New message received', 'info');
```

**Toast variants and their use cases:**

| Variant | Use Case | Duration | Icon |
|---------|----------|----------|------|
| success | Action completed successfully | 2 seconds | Checkmark |
| error | Action failed | 4 seconds | X mark |
| info | General notification | 3 seconds | Info icon |
| warning | Important notice | 3 seconds | Warning icon |

### Provider Composer

Flattens nested context providers into readable syntax:

```javascript
// Instead of:
<AuthProvider>
  <UserProvider>
    <ChatProvider>
      <App />
    </ChatProvider>
  </UserProvider>
</AuthProvider>

// Use:
<ProviderComposer providers={[AuthProvider, UserProvider, ChatProvider]}>
  <RootNavigator />
</ProviderComposer>
```

## Component Patterns for Performance

```mermaid
flowchart TD
    subgraph Patterns["Performance Patterns"]
        Memo["React.memo\nPrevent re-render when props\nhaven't changed"]
        Calback["useCallback\nStable function references\nfor child components"]
        Mem["useMemo\nCache expensive computations"]
        Lazy["Lazy Loading\nLoad heavy components\nonly when needed"]
    end

    subgraph Example["MatchCard Example"]
        Card["MatchCard\nWrapped in React.memo"]
        Actions["Actions\nuseCallback handlers"]
        Image["Image\nLazy loaded with placeholder"]
    end

    Patterns --> Example
```

## Testing the Component Library

Every component in the library should be tested for:

1. **Render correctness** -- Does it render the expected output for given props?
2. **State coverage** -- Default, loading, error, disabled states
3. **Interaction** -- Press handlers fire correctly
4. **Accessibility** -- Labels and roles are correct

## Common Mistakes

1. **Components that do too much** -- A match card should not also handle API calls. It should just render props and call callbacks.

2. **Missing loading states** -- Every component that shows data needs a loading state (usually a skeleton variant).

3. **Hardcoded dimensions** -- All sizes come from spacing/radius tokens, never hardcoded.

4. **No accessibility labels** -- `accessibilityLabel`, `accessibilityRole`, and `accessibilityState` should be standard props.

## Where To Go Next

- [Design Tokens](./01-design-tokens.md) -- The values that power these components
- [Responsive Layout System](./03-responsive-layout-system.md) -- Making components work on every screen size
- [Skeleton Loading](./04-skeleton-loading.md) -- Loading states for every component
- [Reusable Patterns](./05-reusable-patterns.md) -- Higher-order patterns combining multiple components
