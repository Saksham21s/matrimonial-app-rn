# Design Tokens -- Building a Consistent Visual Language

## Why Design Tokens Matter

Design tokens are the foundational building blocks of any scalable UI system. They are the smallest visual atoms -- colors, typography, spacing, radius, shadows -- that every component in your app depends on.

The problem they solve is simple: without design tokens, every developer picks their own values. One button uses `#6B4EFF`, another uses `#6C5CE7`, and soon your app looks like it was designed by five different people. Design tokens give you:

- **Single source of truth** -- One file defines every visual value
- **Consistent theming** -- Change one token, update the entire app
- **Designer-developer alignment** -- Tokens match the design system spec
- **Platform adaptability** -- Same tokens work on iOS and Android with native rendering

In a matrimonial app with hundreds of screens, design tokens are not optional. They are the difference between a professional product and a hobby project.

## The Token Hierarchy

```mermaid
flowchart TD
    subgraph Foundations["Foundation Tokens\n(Global, Immutable)"]
        Colors["Colors\nPrimary, Text, Background, Border"]
        Typography["Typography\nFont families, Sizes, Weights"]
        Spacing["Spacing\n4px grid, Scale ratios"]
        Radius["Border Radius\nCorner rounding values"]
        Shadows["Shadows\nElevation levels\nWith platform differences"]
    end

    subgraph Semantic["Semantic Tokens\n(Contextual, Mutable)"]
        Button["Button Colors\nDefault, Pressed, Disabled"]
        Input["Input Colors\nBorder, Focus, Error"]
        Cards["Card Colors\nBackground, Shadow"]
        Text["Text Styles\nHeading, Body, Caption"]
    end

    subgraph Component["Component Tokens\n(Specific to Components)"]
        GradientBtn["GradientButton\ngradientStart, gradientEnd"]
        MatchCard["MatchCard\nbadgeBg, interestColor"]
        PremiumUI["PremiumUI\ngold, purple, success"]
    end

    Foundations --> Semantic
    Semantic --> Component
```

### Level 1: Foundation Tokens

These are raw, immutable values that never change once defined:

```javascript
// Color palette -- single source of truth
const colors = {
  primary: {
    main: '#6B4EFF',        // Brand primary
    light: 'rgba(84, 41, 204, 0.1)', // 10% opacity for backgrounds
    gradientStart: '#A59AEC',
    gradientEnd: '#5429CC',
  },
  text: {
    dark: '#0B020F',        // Primary text
    light: '#71727A',       // Secondary/helper text
    white: '#FFFFFF',       // On-dark text
    error: '#FF0015',       // Validation errors
  },
  background: {
    primary: '#FFFFFF',
    secondary: '#F5F5F5',   // Card backgrounds
    tertiary: '#F0F0F5',    // Screen backgrounds
  },
  border: {
    default: '#E0E0E0',    // Default borders
    focus: '#5429CC',       // Active/focused state
    error: '#FF0015',       // Error state
  },
  matches: {
    primary: '#6C5CE7',
    interest: '#00C853',    // Green for interest actions
    shortlist: '#FFD700',   // Gold for bookmarks
  },
  premium: {
    gold: '#FFD700',
    success: '#10B981',
    failed: '#EF4444',
    pending: '#F59E0B',
  },
};
```

**Key decisions when building your color system:**

| Decision | Why It Matters |
|----------|---------------|
| Use semantic names (text, background, border) instead of generic names (red, blue) | When the brand color changes, you update ONE value instead of 50 components |
| Include opacity variants (light10, light20) | These are used constantly for backgrounds, hover states, and pressed states |
| Separate feature-specific colors (matches, premium) from global ones | Features may have their own design language without polluting the global palette |
| Use hex for solid colors, rgba for transparent variants | Hex is concise for opaque colors; rgba gives precise opacity control |

### Level 2: Semantic Tokens

These map foundation tokens to specific contexts and can change based on theme (light/dark):

```javascript
// Theme object -- maps tokens to contexts
const theme = {
  colors: {
    button: {
      primary: colors.primary.main,
      disabled: colors.text.light,
      gradient: [colors.primary.gradientStart, colors.primary.gradientEnd],
    },
    input: {
      border: colors.border.default,
      focus: colors.border.focus,
      error: colors.border.error,
      placeholder: colors.text.placeholder,
    },
    card: {
      background: colors.background.secondary,
      border: colors.border.light,
    },
  },
};
```

Semantic tokens are where you implement theme switching. For dark mode, you only change the semantic layer -- the foundation stays the same:

```javascript
const darkTheme = {
  ...theme,
  colors: {
    ...theme.colors,
    card: {
      background: '#1A1A2E',    // Dark card bg instead of light gray
      border: '#2A2A3E',
    },
  },
};
```

## Typography System

Typography needs four decisions: font family, size scale, weight scale, and line height.

```javascript
// Font families -- loaded via expo-font at app launch
const fontFamily = {
  regular: 'Poppins-Regular',
  medium: 'Poppins-Medium',
  semiBold: 'Poppins-SemiBold',
  bold: 'Poppins-Bold',
};

// Size scale -- every size is responsive
const fontSize = {
  xs: 12,     // Captions, timestamps
  sm: 14,     // Body text, descriptions
  md: 16,     // Default text size
  lg: 18,     // Section headers
  xl: 20,     // Screen titles
  xxl: 24,    // Primary headings
  xxxl: 32,   // Hero/display text
};
```

**Why this size scale works:**

| Size | Use Case | Accessibility |
|------|----------|---------------|
| 12px (xs) | Captions, timestamps, helper text | Not for primary content |
| 14px (sm) | Body text, descriptions | Minimum comfortable reading size |
| 16px (md) | Default text, input labels | WCAG recommended minimum |
| 20px (xl) | Screen titles | Clear hierarchy without shouting |

### Typography Styles

Pre-built style combinations prevent every developer from guessing:

```javascript
const typography = {
  heading: {
    fontFamily: fontFamily.bold,
    fontSize: fontSize.xxl,
    textTransform: 'uppercase',
    textAlign: 'center',
  },
  buttonText: {
    fontFamily: fontFamily.semiBold,
    fontSize: fontSize.md,
    fontWeight: '600',
  },
  body: {
    fontFamily: fontFamily.regular,
    fontSize: fontSize.sm,
  },
  caption: {
    fontFamily: fontFamily.regular,
    fontSize: fontSize.xs,
    color: colors.text.light,
  },
};
```

## Spacing System

A consistent spacing grid ensures visual rhythm across screens:

```javascript
const spacing = {
  xs: 4,     // Minimum padding between elements
  sm: 8,     // Tight spacing (icon to text)
  md: 12,    // Default padding
  lg: 16,    // Card padding
  xl: 20,    // Section spacing
  xxl: 24,   // Screen padding
  xxxl: 32,  // Large section gaps
};
```

**The 4px grid principle:** All spacing values are multiples of 4 (4, 8, 12, 16, 20, 24, 32). This creates visual rhythm. Values like 13 or 15 feel random and break the grid.

## Border Radius

```javascript
const radius = {
  none: 0,
  sm: 4,      // Input fields, cards
  md: 8,      // Cards, dialogs
  lg: 12,     // Modals
  xl: 16,     // Large containers
  button: 25, // Pill-shaped buttons
  full: 9999, // Circular avatars, badges
};
```

**Platform consideration:** iOS uses more rounded corners natively. Android uses sharper corners. Your design system should pick ONE set of values and apply them consistently across both platforms.

## Shadow System

Shadows are the trickiest token because iOS and Android render them completely differently:

```javascript
const createShadow = (elevation, shadowColor = '#000000') => {
  if (Platform.OS === 'android') {
    return { elevation };  // Android uses material elevation
  }
  return {
    shadowColor,
    shadowOffset: { width: 0, height: Math.round(elevation / 2) },
    shadowOpacity: 0.1 + (elevation * 0.02),
    shadowRadius: elevation,
  };
};

const shadows = {
  none: createShadow(0),
  sm: createShadow(2),    // Subtle card shadow
  md: createShadow(4),    // Raised card
  lg: createShadow(8),    // Modal overlay
  xl: createShadow(12),   // Top-level modal
};
```

**Platform shadow differences:**

| Property | iOS | Android |
|----------|-----|---------|
| Implementation | shadowColor + shadowOffset + shadowOpacity + shadowRadius | elevation only |
| Performance | GPU-accelerated, fast | Renders shadow on CPU, slower |
| Visual style | Soft, natural shadows | Hard, material-style shadows |
| Color | Configurable (use rgba for subtlety) | Always uses ambient light color |

## How Tokens Flow Through the App

```mermaid
flowchart LR
    Tokens["design-tokens.js\nColors, Typography, Spacing,\nRadius, Shadows"]
    Theme["theme.js\nMaps tokens to\nsemantic contexts"]
    Components["Components\nUse theme values\nvia StyleSheet"]
    Screens["Screens\nCompose components\nwith theme"]
    
    Tokens --> Theme
    Theme --> Components
    Components --> Screens
    
    Style["StyleSheet.create()\nUses theme object\nNo hardcoded values"]
```

The key rule: **No file in the entire app should hardcode a color, font size, or spacing value.** Everything comes from the theme object. This seems strict, but it is what makes a design system actually work.

## Common Mistakes

1. **Hardcoding values in components** -- A developer needs a quick fix and types `color: '#333'`. Now you have an unmanaged color that breaks theming.

2. **Too many tokens** -- Every shade of every color does not need a token. If a color is used exactly once, a token adds noise. Add tokens for patterns, not one-offs.

3. **Platform-specific rendering without abstraction** -- If every component separately handles iOS vs Android shadow rendering, you have duplication. The `createShadow` utility handles it once.

4. **No dark mode support from day one** -- Even if you only launch with light mode, structure your semantic tokens to support dark mode later. Retrofitting dark mode into a flat token system is painful.

## Where To Go Next

- [Component Library](./02-component-library.md) -- How tokens become reusable components
- [Responsive Layout System](./03-responsive-layout-system.md) -- Making tokens work across screen sizes
- [Reusable Patterns](./05-reusable-patterns.md) -- Higher-level UI patterns built from components
