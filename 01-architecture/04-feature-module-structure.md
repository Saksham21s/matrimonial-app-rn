# Feature Module Structure: Why Grouping by Feature Beats Grouping by Type

## The Folder Structure Decision

Every React Native project faces a decision early on: how to organize files. Two approaches dominate:

**Type-first** (group by technical role):
```
components/AuthButton.js
hooks/useAuth.js
screens/LoginScreen.js
services/authService.js
```

**Feature-first** (group by business domain):
```
features/auth/
  components/AuthButton.js
  hooks/useAuth.js
  screens/LoginScreen.js
  services/authService.js
```

The project chose feature-first. Here is why.

## The Problem With Type-First

In a type-first structure, building a single feature requires jumping across 5-6 folders. You open `screens/LoginScreen.js`, which imports from `hooks/useAuth.js`, which imports from `services/authService.js`, which uses constants from `constants/api.js`. The feature is scattered across the filesystem.

For a small app (10 files), this is fine. For an app with 200+ files, it becomes a productivity tax. Every context switch between folders costs focus. The cognitive load of remembering where each file lives adds up.

More critically, when you need to change how authentication works, you touch files in 5 different folders. A pull request for a single feature touches `screens/`, `hooks/`, `services/`, `constants/`, and `components/`. The reviewer has to understand how files in 5+ directories relate to each other.

## Why Feature-First Works Better

In a feature-first structure, everything related to authentication lives in one folder:

```
features/auth/
  components/     # Auth-specific UI (PhoneInput, OtpVerification, SocialLogin)
  hooks/          # Auth-specific logic (useLogin, useRegister, useOtp)
  screens/        # Full screens (Login, Register, Splash)
  services/       # Auth API calls
  styles/         # Auth-specific styles
  index.js        # Public exports
```

To understand how authentication works, you open `features/auth/` and read the files. The structure tells you the story: there are hooks for login and registration, services for API calls, components for OTP input and phone number entry, and screens that compose everything together.

**This is not about code organization. It is about cognitive load.** When you reduce the number of directories a developer needs to keep in their head, they can focus on the actual problem.

## The Composable Hook Architecture Within Features

Each feature follows an internal pattern where a main "orchestrator" hook composes smaller, focused hooks:

```
useMatches (orchestrator)
  |-- useMatchesQuery     (data fetching with TanStack Query)
  |-- useMatchesData      (data normalization and deduplication)
  |-- useMatchesActions   (mutation hooks for interactions)
  |-- useMatchesLifecycle (side effects and coordination)
```

The orchestrator does not implement logic -- it delegates to sub-hooks and composes their return values into a clean API for the screen.

**This pattern is not specific to this app.** It is the same approach used by React Router's composable route elements, Redux Toolkit's createSlice, and GraphQL's useQuery. Composition beats inheritance in UI development because it allows mixing and matching capabilities without deep class hierarchies.

## What About Shared Code?

A common concern with feature-first is duplication. Two features might need similar functionality -- say, both `matches` and `activity` need to send interest. Do you duplicate the code?

The answer is to promote shared code to the global `src/hooks/` or `src/utils/` directories:

```
src/
  hooks/
    useProfileInteractions.js  # Used by both matches and activity
  utils/
    profileStateUtils.js       # Pure functions for profile state
  components/
    ui/
      GradientButton.js        # Used everywhere
```

The rule of thumb: if the same function or hook is used by three or more features, promote it. Otherwise, keep it local. Premature extraction creates abstractions that fit no use case well.

## The Index File Pattern

Each feature has a barrel file (`index.js`) that exports everything external consumers need:

```typescript
export { Login, Register, Splash } from './screens';
export { useLogin, useRegister } from './hooks';
export { authService } from './services';
```

External features and navigators import from the barrel, not from deep paths:

```
import { Login } from '../features/auth';        // Clean
import Login from '../features/auth/screens/Login';  // Deep path, avoid
```

This creates a clear public API for each feature. Internal restructuring does not affect consumers as long as the barrel exports remain the same.

## Q&A

**Q: Feature-first works for a mobile app. Would you use the same structure for a web app built with React?**

A: Yes. Feature-first is not mobile-specific. Any medium-to-large React application (web or mobile) benefits from grouping by domain. The file organization concerns are the same: reducing cognitive load, isolating change, and creating clear ownership boundaries. The main difference is that a web app might have additional concerns (routing, SSR, data prefetching) that create slightly different sub-structures within each feature.

**Q: How do you handle cross-feature dependencies? For example, the chat feature needs to show profile details.**

A: Through the navigation system and shared hooks. The chat feature navigates to the profile detail screen using React Navigation's nested navigation. The shared `useProfileInteractions` hook (in `src/hooks/`) handles actions like block and report. The features remain independent -- they depend on shared utilities and navigation, not on each other's internal structure.

**Q: What happens when a feature grows too large? Say, matches has 20 hooks and 30 components.**

A: Split it into sub-features. If matches becomes too large, it might become `matches/feed/` and `matches/profile-detail/`. The split is driven by the same reasoning as the original feature-first decision -- when a folder becomes hard to navigate, it is time to subdivide. The parent `matches/` folder would re-export from its children through barrel files, maintaining backward compatibility for external consumers.

---

**Related**: [Architecture Overview](./01-overview.md), [Hook Architecture](../08-hooks-and-patterns/01-custom-hooks-overview.md), [Scalability Considerations](./06-scalability-considerations.md)

*The feature-first structure is widely used in production React applications. Companies like AWS, Uber, and Airbnb have published case studies on their migration from type-first to feature-first organization. The reasoning is the same across all of them: code organized by business domain is easier to own, change, and reason about than code organized by technical role.*
