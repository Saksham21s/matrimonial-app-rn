# Responsive Layout System -- Adapting to Every Screen

## Why Responsive Design Matters in Mobile Apps

Mobile apps run on devices ranging from the iPhone SE (375px wide) to the iPad Pro (1024px wide). A layout that looks perfect on an iPhone 15 Pro looks broken on a budget Android phone.

Unlike the web where responsive design means media queries and breakpoints, React Native gives you constant access to screen dimensions. This means you can build truly adaptive layouts that scale proportionally.

The responsive system must solve three problems:

1. **Text scaling** -- A 16px font on a 375px screen should be ~18px on a 414px screen
2. **Spacing scaling** -- 16px of padding on a small phone might need 20px on a tablet
3. **Layout adaptation** -- Single column on phones, multi-column on tablets

## The Scaling Foundation

```mermaid
flowchart TD
    subgraph Input["Device Properties"]
        Width["Dimensions.get('window').width"]
        Height["Dimensions.get('window').height"]
        Scale["PixelRatio.get()"]
        FontScale["PixelRatio.getFontScale()"]
    end

    subgraph Utilities["Scaling Functions"]
        ScaleFn["scale(size)\nLinear width-based scaling"]
        VertScale["verticalScale(size)\nLinear height-based scaling"]
        ModScale["moderateScale(size, factor)\nBalanced font scaling"]
        WP["wp(percent)\nWidth percentage"]
        HP["hp(percent)\nHeight percentage"]
    end

    subgraph Output["Token System Integration"]
        Spacing["Spacing tokens\nUsing scale()"]
        FontSize["Font size tokens\nUsing moderateScale()"]
        Dimensions["Component dimensions\nUsing wp()/hp()"]
    end

    Input --> Utilities
    Utilities --> Output
```

## The Base Design Width

Every scaling function references a base width and height. The standard is the iPhone 11/12/13/14 screen size:

```javascript
const guidelineBaseWidth = 375;   // Standard phone width
const guidelineBaseHeight = 812;  // Standard phone height
```

**Why 375 x 812?**

This is the most common mobile design dimension. Most designers use it. Most apps target it. By using 375 as the base, scaling is predictable:

- On a 375px device (iPhone SE, iPhone 12 mini), scale(16) = 16px (exact)
- On a 414px device (iPhone 14 Plus), scale(16) = 17.6px (slightly larger)
- On a 360px device (budget Android), scale(16) = 15.3px (slightly smaller)

## The Four Scaling Functions

### Width-Based Scaling (Most Common)

Use for padding, margins, widths, and most horizontal measurements:

```javascript
const scale = (size) => {
  const { width } = Dimensions.get('window');
  return (width / guidelineBaseWidth) * size;
};
```

**When to use:** All padding, margins, button widths, card sizes, icon sizes, horizontal gaps.

### Height-Based Scaling

Use for vertical elements that should fill the screen:

```javascript
const verticalScale = (size) => {
  const { height } = Dimensions.get('window');
  return (height / guidelineBaseHeight) * size;
};
```

**When to use:** Full-screen banners, hero images, modal heights, progress bars.

### Moderate Scaling (Best for Fonts)

Fonts should not scale as aggressively as spacing. A 16px font on a tablet should be ~18px, not 24px:

```javascript
const moderateScale = (size, factor = 0.5) => {
  return size + (scale(size) - size) * factor;
};
```

**The factor parameter controls how much the font scales:**

| Factor | Behavior | Best For |
|--------|----------|----------|
| 0 | No scaling (fixed size) | System text like badges |
| 0.5 | Half scaling (default) | Body text, labels |
| 1.0 | Full scaling | Headings, display text |

### Percentage-Based Scaling

For full-screen widths, heights, or complex layouts:

```javascript
export const wp = (percent) => {
  const { width } = Dimensions.get('window');
  return (width * percent) / 100;
};

export const hp = (percent) => {
  const { height } = Dimensions.get('window');
  return (height * percent) / 100;
};
```

**When to use:** Full-width banners (wp(90)), half-width cards (wp(48)), screen-height modals.

## Device Detection

Different devices need different layouts:

```javascript
export const isSmallDevice = Dimensions.get('window').width < 375;
export const isTablet = Dimensions.get('window').width > 600;

// Dynamic versions for runtime checks
export const getIsSmallDevice = () => Dimensions.get('window').width < 375;
export const getIsTablet = () => Dimensions.get('window').width > 600;
```

**What changes on different devices:**

| Device Type | Column Count | Font Scale | Spacing | Layout |
|-------------|--------------|------------|---------|--------|
| Small phone (<375px) | 1 column | Base | Compact | Stack vertically |
| Normal phone (375-428px) | 1-2 columns | Base | Normal | Default layout |
| Large phone (428-600px) | 2 columns | 1.1x | Generous | Side-by-side cards |
| Tablet (>600px) | 2-3 columns | 1.2x | Spacious | Multi-column grid |

## Common Layout Components

### ScreenContainer

Every screen starts with this. It handles safe areas, consistent padding, and optional scrolling:

```javascript
<ScreenContainer scroll={true}>
  {/* Content */}
</ScreenContainer>
```

**What ScreenContainer does internally:**

1. Reads safe area insets (notch, home indicator)
2. Applies horizontal padding from spacing.screen.horizontal
3. Applies vertical padding from spacing.screen.vertical
4. Optionally wraps content in ScrollView
5. Sets status bar style based on screen

### StickyFooter

Fixed bottom bar that stays in place:

```javascript
<StickyFooter>
  <GradientButton title="Continue" onPress={handleNext} />
</StickyFooter>
```

**Implementation considerations:**

- Uses `position: 'absolute'` with `bottom: 0`
- Adds padding equal to bottom safe area inset
- Content above footer gets bottom padding equal to footer height
- Keyboard avoids the footer (keyboard-aware-scroll-view integration)

## Responsive Grid System

For multi-column layouts (matches feed, photo grid):

```javascript
const useResponsiveColumns = () => {
  const { width } = Dimensions.get('window');
  if (width > 600) return 3;  // Tablet
  if (width > 400) return 2;  // Large phone
  return 1;                    // Small phone
};
```

## Handling Orientation Changes

By default, most social apps lock to portrait mode. If you support landscape:

```javascript
useEffect(() => {
  const subscription = Dimensions.addEventListener('change', ({ window }) => {
    // Window dimensions changed -- recalculate layouts
    setOrientation(window.width > window.height ? 'landscape' : 'portrait');
  });
  return () => subscription?.remove();
}, []);
```

## Performance Considerations

**Using `Dimensions.get('window')` in render is expensive.** It causes synchronous layout calculation. Best practices:

1. Call scaling functions in module scope or StyleSheet.create -- not in render
2. Cache scaled values in state, not computing them fresh each render
3. Use `useWindowDimensions()` hook in components that need responsive values
4. Memoize expensive scaling calculations

```javascript
// Good -- computed once
const styles = StyleSheet.create({
  container: {
    padding: scale(16),  // Computed at module load
  },
});

// Bad -- computed on every render
const MyComponent = () => {
  const padding = scale(16);  // Runs every render
  return <View style={{ padding }} />;
};
```

## Common Mistakes

1. **Scaling everything** -- Not every value needs scaling. A 1px border should stay 1px on all devices. Line heights should not scale independently of font sizes.

2. **Ignoring font scale accessibility** -- Some users set their device font scale to maximum. Use `PixelRatio.getFontScale()` to cap text size.

3. **Not testing on small devices** -- The iPhone SE is still widely used. Test layouts on 320px width minimum.

4. **Using `Dimensions` in hot paths** -- Calling `Dimensions.get('window')` inside render or in `useEffect` without caching causes layout thrashing.

## Where To Go Next

- [Design Tokens](./01-design-tokens.md) -- The spacing and typography tokens that use these scaling functions
- [Component Library](./02-component-library.md) -- Components built with responsive layout
- [FlashList Optimization](../11-performance-optimization/02-flash-list-optimization.md) -- List rendering performance
