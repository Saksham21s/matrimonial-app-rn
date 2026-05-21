# Bundle Size Optimization -- Ship Less, Load Faster

## Why Bundle Size Matters

The JavaScript bundle is the biggest contributor to app startup time. On a fast device with a good network, a 20MB bundle takes 5-10 seconds to download, parse, and execute. On a budget Android phone with 3G, it can take 30+ seconds.

Every kilobyte matters because:
- App stores have download size limits (150MB on cellular in some regions)
- Users on metered data plans pay per megabyte
- Larger bundles take longer to parse (especially on older devices)
- More code means more memory usage and more startup time

## Bundle Composition

```mermaid
flowchart TD
    subgraph Bundle["Total Bundle (100%)"]
        NodeModules["node_modules\nThird-party libraries\nTypically 60-70% of bundle"]
        AppCode["App Source Code\nYour components, hooks, screens\nTypically 20-25% of bundle"]
        Assets["Assets\nIcons, images, fonts\nTypically 5-10% of bundle"]
        Config["Configuration\nMetro config, Babel\nTypically 1-2% of bundle"]
    end

    subgraph Optimization["Optimization Targets"]
        Libs["Libraries\n- Remove unused imports\n- Use lighter alternatives\n- Tree-shakable imports"]
        Code["App Code\n- Code splitting\n- Lazy loading\n- Dead code elimination"]
        Assets["Assets\n- Compress images\n- Use SVGs instead of PNGs\n- Load fonts on demand"]
    end

    Bundle --> Optimization
```

## Measuring Bundle Size

Before optimizing, measure:

```bash
# Analyze bundle composition
npx react-native bundle --platform android --dev false --entry-file index.js --bundle-output test.jsbundle
npx source-map-explorer test.jsbundle

# Check individual module sizes
npx metro-file-map --platform android 2>/dev/null | head -20
```

**What to look for in the analysis:**

| Red Flag | What It Means |
|----------|---------------|
| A single library is 500KB+ | That library dominates your bundle. Can you replace it? |
| Your app code is 30%+ | You may have dead code or duplicated logic |
| Icons are 10%+ | Switch from PNG icons to SVGs |
| Moment.js or Lodash are present | These are large. Use date-fns and native Array methods instead |

## Optimization Strategies

### 1. Tree-Shakeable Imports

```javascript
// BAD -- imports entire library
import { isEqual, debounce } from 'lodash';

// GOOD -- imports only what you use (tree-shakable)
import isEqual from 'lodash.isequal';
import debounce from 'lodash.debounce';

// EVEN BETTER -- no external library at all
const isEqual = (a, b) => JSON.stringify(a) === JSON.stringify(b);
```

### 2. Remove Unused Libraries

Every library in package.json should have a reason to be there:

```javascript
// CHECK: Is moment.js used?
// moment.js: ~500KB gzipped
// Replace with: date-fns (~20KB) or native Intl API

// CHECK: Is axios used?
// axios: ~30KB
// Replace with: native fetch (built into React Native)

// CHECK: Do you need the entire UI library?
// If using only Button and Input from a UI kit, import only those
```

### 3. Lazy Load Screens

```javascript
// BAD -- all screens loaded at startup
import { LoginScreen } from './screens/LoginScreen';
import { MatchesScreen } from './screens/MatchesScreen';
import { ChatScreen } from './screens/ChatScreen';

// GOOD -- screens load only when navigated to
const LoginScreen = React.lazy(() => import('./screens/LoginScreen'));
const MatchesScreen = React.lazy(() => import('./screens/MatchesScreen'));
const ChatScreen = React.lazy(() => import('./screens/ChatScreen'));
```

React Native does not support `React.lazy` natively. Use a navigation-based approach:

```javascript
// With React Navigation, screens are already lazy-loaded by default
// when using function components with stack navigator.

// To further optimize, split at the feature level:
const AuthStack = React.lazy(() => import('./navigation/AuthStack'));
const MainStack = React.lazy(() => import('./navigation/MainStack'));
```

### 4. Optimize Assets

| Asset Type | Before | After | Savings |
|-----------|--------|-------|---------|
| PNG icons | 30KB each | 5KB SVG | ~80% |
| JPEG photos | 500KB | 100KB (compressed) | ~80% |
| TTF/OTF fonts | 200KB per weight | 50KB (WOFF2 subset) | ~75% |
| Animation JSON | 100KB Lottie | 20KB compressed | ~80% |

### 5. Use Metro's Bundle Splitting

```javascript
// metro.config.js
module.exports = {
  transformer: {
    // Enable experimental tree shaking
    minifierConfig: {
      mangle: true,
      compress: {
        dead_code: true,
        unused: true,
        drop_console: true,
      },
    },
  },
};
```

## Bundle Size Budget

Set a budget and enforce it in CI:

```javascript
// CI check: reject PRs that increase bundle size beyond limit
const BUNDLE_SIZE_BUDGET = {
  android: 15 * 1024 * 1024,  // 15MB max
  ios: 12 * 1024 * 1024,      // 12MB max
};
```

**Typical bundle sizes for a social app:**

| Optimization Level | Android Bundle | iOS Bundle | Startup Time |
|-------------------|---------------|------------|--------------|
| No optimization | 25-35MB | 20-30MB | 8-15 seconds |
| Basic (tree-shaking) | 15-20MB | 12-18MB | 5-8 seconds |
| Good (optimized) | 10-15MB | 8-12MB | 3-5 seconds |
| Excellent (lazy loaded) | 8-12MB | 6-10MB | 2-4 seconds |

## Common Optimization Wins

| Library | Size | Alternative | Savings |
|---------|------|-------------|---------|
| moment.js | 500KB | date-fns | ~480KB |
| lodash | 200KB | Native Array methods | ~190KB |
| axios | 30KB | Native fetch | ~30KB |
| Full UI kit | 500KB+ | Custom components | ~500KB |
| Unused icons | 200KB+ | SVGs + tree-shaking | ~150KB |

## Where To Go Next

- [Caching Strategy](./01-caching-strategy.md) -- Data caching for performance
- [Flash List Optimization](./02-flash-list-optimization.md) -- List rendering performance
- [Network Optimization](./04-network-optimization.md) -- Network-level optimizations
- [Build Optimization Guide](../../docs/BUILD_OPTIMIZATION_GUIDE.md) -- Detailed build configuration
