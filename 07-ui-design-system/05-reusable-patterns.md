# Reusable UI Patterns -- Composing Screens from Patterns

## Why Reusable Patterns Matter

Building every screen from atomic components is still too low-level. Screens in a social app follow repeating patterns:

- **Form screens** -- Input fields, validation, save button at bottom
- **List screens** -- Header, scrollable list, pull-to-refresh, load more
- **Detail screens** -- Hero image, tabs, info sections, action buttons
- **Modal screens** -- Overlay, slide-up animation, confirm/cancel buttons

Reusable patterns capture these common screen structures so developers do not build them from scratch every time. They sit between components (atoms/molecules) and full screens.

## Pattern Hierarchy

```mermaid
flowchart TD
    subgraph Layout["Layout Patterns"]
        SC["ScreenContainer\nSafeArea + Padding + Scroll"]
        SF["StickyFooter\nFixed bottom bar"]
        DL["DashboardLayout\nMulti-card dashboard"]
    end

    subgraph Navigation["Navigation Patterns"]
        SH["ScreenHeader\nBack + Title + Actions"]
        TB["TabBar\nTab navigation with badges"]
        OL["OverlayLayout\nModal/slide-up container"]
    end

    subgraph Data["Data Display Patterns"]
        PA["ProfileAvatar\nPhoto + online + premium"]
        DG["DraggablePhotoGrid\nReorderable photo grid"]
        RS["RangeSlider\nDual-thumb slider"]
        OI["OptimizedImage\nLazy + thumbnail + cache"]
    end

    subgraph Interaction["Interaction Patterns"]
        CM["ConfirmationModal\nDestructive action confirm"]
        GB["GradientButton\nPrimary CTA with states"]
        TB["ToastProvider\nAction feedback"]
    end

    Layout --> Screens["Full Screens"]
    Navigation --> Screens
    Data --> Screens
    Interaction --> Screens
```

## Layout Patterns

### ScreenContainer

Every screen in the app starts with this pattern. It provides a consistent frame:

```javascript
<ScreenContainer scroll={true} style={styles.custom}>
  {children}
</ScreenContainer>
```

**What it handles:**

| Concern | Solution |
|---------|----------|
| Safe area (notch, home indicator) | `useSafeAreaInsets()` from react-native-safe-area-context |
| Consistent horizontal padding | `spacing.screen.horizontal` from design tokens |
| Scrolling | Optional `scroll` prop wraps in ScrollView with keyboardAvoidingView |
| Status bar | Sets bar style based on screen theme (light/dark) |
| Keyboard avoidance | Automatically adjusts for keyboard on scroll screens |

### StickyFooter

Used when the primary action needs to stay visible while content scrolls:

```javascript
<StickyFooter>
  <GradientButton title="Save Preferences" onPress={handleSave} loading={isSaving} />
</StickyFooter>
```

**The implementation pattern:**

1. The main content has `flex: 1` and scrolls independently
2. The footer has `position: absolute, bottom: 0` with safe area padding
3. Content above the footer gets bottom padding equal to footer height
4. When the keyboard opens, the footer moves up automatically

### DashboardLayout

For screens with multiple info cards (dashboard, summary screens):

```javascript
<DashboardLayout>
  <DashboardCard title="Profile Views" count={42} icon="eye" />
  <DashboardCard title="Interests" count={18} icon="heart" />
  <DashboardCard title="Matches" count={7} icon="star" />
</DashboardLayout>
```

The layout handles responsive columns (1 column on phone, 2 on tablet) and consistent card sizing.

## Navigation Patterns

### ScreenHeader

Standardized header that works on both platforms:

```javascript
<ScreenHeader
  title="Profile Details"
  onBack={goBack}
  rightAction={<OptionsIcon onPress={openOptions} />}
/>
```

**Platform considerations:**

| Feature | iOS | Android |
|---------|-----|---------|
| Back button | Chevron icon | Arrow icon |
| Back behavior | Swipe gesture + button | Button only (hardware back also works) |
| Title position | Centered | Left-aligned (material design) |

### OverlayLayout

For modals, slide-up panels, and bottom sheets:

```javascript
<OverlayLayout visible={showModal} onClose={handleClose}>
  {/* Overlay content */}
</OverlayLayout>
```

**Key behaviors:**
- Backdrop tap dismisses the overlay
- Slide-up animation from bottom (material design style)
- Content has rounded top corners
- Scrollable content inside the overlay
- Accessible focus trap (focus stays inside overlay)

## Data Display Patterns

### ProfileAvatar

The most commonly displayed data element -- user photo:

```javascript
<ProfileAvatar
  source={{ uri: user.avatar }}
  size={80}
  isOnline={user.isOnline}
  isPremium={user.isPremium}
/>
```

**What it renders:**
- Circular photo with border
- Green online indicator dot (positioned at bottom-right)
- Premium badge (gold crown or similar) for premium users
- Fallback to initials if no photo available

### DraggablePhotoGrid

For photo management with reorder support:

```javascript
<DraggablePhotoGrid
  photos={photos}
  onReorder={setPhotos}
  onAdd={handleAddPhoto}
  onRemove={handleRemovePhoto}
  maxPhotos={6}
/>
```

**Key features:**
- Long-press to enter reorder mode
- Drag to reposition photos
- Add button for empty slots
- Delete button (with confirmation) on populated slots
- Max photo limit with visual indicator

### OptimizedImage

Image component with progressive loading:

```javascript
<OptimizedImage
  source={{ uri: photo.image }}
  thumbnail={{ uri: photo.thumbnail }}
  style={styles.image}
  resizeMode="cover"
/>
```

**Loading strategy:**
1. Show blurred thumbnail immediately (from API response)
2. Load full resolution image in background
3. Cross-fade from thumbnail to full image
4. Cache full image for subsequent loads

### RangeSlider

Dual-thumb slider for age, height, weight ranges:

```javascript
<RangeSlider
  min={18}
  max={60}
  low={currentLow}
  high={currentHigh}
  onValuesChange={(low, high) => updatePreference('ageRange', { low, high })}
  label="Age Range"
/>
```

**UX considerations:**
- Labels above both thumbs show current values
- Minimum gap enforced (e.g., 5 years for age range)
- Thumbs cannot cross each other
- Visual track fills between thumbs (vs standard slider)
- Haptic feedback on thumb movement (iOS)

## Interaction Patterns

### ConfirmationModal

Standardized confirmation for destructive or important actions:

```javascript
<ConfirmationModal
  visible={showConfirm}
  title="Block User?"
  message="They will not be able to see your profile."
  confirmLabel="Block"
  cancelLabel="Cancel"
  onConfirm={handleBlock}
  onCancel={() => setShowConfirm(false)}
  destructive    // Red confirm button
/>
```

**When to show a confirmation modal:**

| Action Type | Confirm Required? | Example |
|-------------|-------------------|---------|
| Destructive (no undo) | Always | Block user, delete account |
| Destructive (can undo) | Sometimes | Remove shortlist |
| Non-destructive | No | Send interest, shortlist |
| Navigation with unsaved data | Always in forms | Back without saving |

### Toast Feedback Pattern

Action feedback without blocking the user:

```javascript
// Show after successful action
showToast('Profile updated!', 'success');

// Show after failed action
showToast('Network error', 'error');

// Show info
showToast('New message received', 'info');
```

**The pattern in action:**

1. User performs an action (send interest, save profile)
2. Show loading state on the button (spinner)
3. API responds -- success or failure
4. Hide loading state
5. Show toast with result
6. Toast auto-dismisses after 2-4 seconds

### Keyboard Avoidance Pattern

Forms need to stay visible when keyboard opens:

```javascript
// Wrapping pattern for form screens
<KeyboardAvoidingView
  behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
  keyboardVerticalOffset={Platform.OS === 'ios' ? 90 : 0}
>
  <ScrollView keyboardShouldPersistTaps="handled">
    {/* Form fields */}
  </ScrollView>
</KeyboardAvoidingView>
```

**Platform differences:**

| Feature | iOS | Android |
|---------|-----|---------|
| Keyboard avoidance | `behavior='padding'` adjusts view position | `behavior='height'` adjusts ScrollView height |
| Offset | Header height (90px) | Usually 0 |
| Tap to dismiss keyboard | No native way | `keyboardShouldPersistTaps='handled'` |

## Composing Patterns into Screens

```mermaid
flowchart TD
    subgraph Components["Reusable Components"]
        Text["Text\nInput\nButton\nChip\nToggle\nAvatar"]
    end

    subgraph Patterns["Reusable Patterns"]
        SC["ScreenContainer\nStickyFooter\nScreenHeader"]
        CM["ConfirmationModal\nToast\nOverlayLayout"]
        RS["RangeSlider\nDraggablePhotoGrid\nOptimizedImage"]
    end

    subgraph Screen["Full Screen Example\nEdit Personal Details"]
        Header["ScreenHeader\nWith save action"]
        Form["ScrollView\nWith text inputs,\ndropdown, date picker"]
        Footer["StickyFooter\nWith GradientButton"]
        Toast["Toast feedback\nOn save success"]
    end

    Components --> Patterns
    Patterns --> Screen
```

## Common Mistakes

1. **Over-abstracting** -- Not every three lines of similar code needs a pattern. If a pattern has more than 5 configuration props or handles 10 edge cases, it is probably doing too much.

2. **Patterns that hide important details** -- The `StickyFooter` pattern should not silently disable scrolling. Patterns should be transparent about what they do.

3. **Inconsistent pattern usage** -- If some screens use `ScreenHeader` and others build custom headers, the design system breaks. Patterns must be enforced, not suggested.

4. **Missing loading/error states in patterns** -- Every pattern that fetches or displays data should have built-in handling for loading, empty, and error states.

## Where To Go Next

- [Component Library](./02-component-library.md) -- The components that patterns compose
- [Design Tokens](./01-design-tokens.md) -- The values that style all patterns
- [Skeleton Loading](./04-skeleton-loading.md) -- Loading states for each pattern
- [Custom Hooks Overview](../08-hooks-and-patterns/01-custom-hooks-overview.md) -- The hooks that power pattern behavior
