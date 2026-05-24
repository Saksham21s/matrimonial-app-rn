# Glossary of Terms

This glossary explains all the key terms used in this project. If you are new to the codebase, start here. Each term includes a definition, why it matters, and where to see it in action.

---

## Architecture Terms

### Mode A

A matching mode where the user must set their partner preferences before seeing any matches. When the app is in Mode A, the matches feed shows a setup banner instead of profiles. This forces users to configure what they are looking for (age range, religion, location, etc.) so the matches shown are relevant from the start.

**Why it matters**: Without Mode A, new users see generic matches that may not be relevant, leading to a poor first impression. Mode A ensures a quality experience from day one.

**See it in**: `useMatchesLifecycle`, `PartnerPreferencesContext`, matches feed screen

### Mode B

The default matching mode. Shows matches immediately without requiring partner preferences. Users in Mode B can still set preferences later to refine their results, but they are not forced to.

**Why it matters**: Mode B is for users who have already set their preferences or who want to browse without restrictions. It provides a smoother experience for returning users.

**See it in**: `useMatches`, `Matching Modes` feature doc

### Stub Profile

Partial profile data restored from SecureStore cache on cold start. When the app launches, it reads cached user data (photo URL, name, premium status) from encrypted storage and creates a temporary "stub" profile. This stub is shown immediately while the full profile loads from the API in the background.

**Why it matters**: Without stubs, users would see a blank screen or loading spinner on every app launch while the profile API call completes. Stubs make the app feel instant.

**See it in**: `AuthContext.restore()`, hydration flow

### Primary Task

An expensive operation like loading a profile detail page or running a manual data refresh. The Priority Task System uses a counter to track how many primary tasks are active. Other components check this counter to decide whether to show loading states or wait.

**Why it matters**: Without primary tasks, multiple operations would each show their own loading spinner, causing flickering and confusion. The counter ensures only one loading indicator is shown at a time.

**See it in**: `usePriority` hook, `PriorityProvider`

### Thin Provider

A React Context provider component that renders `{children}` directly without wrapping them in a `<Context.Provider>`. The actual logic lives in a consumer hook. This is useful when a provider exists only to set up side effects (like WebSocket listeners) rather than to share state.

**Why it matters**: Thin providers reduce unnecessary re-renders. If a provider does not need to share state, wrapping children in a Provider would cause them to re-render whenever the provider's state changes.

**Examples**: `LookupProvider`, `PriorityProvider`, `ChatProvider`

### Orchestrator Hook

A hook that combines multiple focused sub-hooks into a single return value for a screen. For example, `useMatches` combines `useMatchesQuery` (data fetching), `useMatchesData` (normalization), `useMatchesActions` (mutations), and `useMatchesLifecycle` (side effects).

**Why it matters**: Instead of one giant hook doing everything, orchestrator hooks keep each sub-hook focused on one job. This makes testing easier, reduces merge conflicts, and keeps the code readable.

**See it in**: `useMatches`, `useChatRoom`, `useActivity`

### Query Key Factory

A centralized set of functions that generate consistent cache keys for TanStack Query. Instead of typing `['matches', 'all', filter]` in multiple places, you call `queryKeys.matches.list(tab, filter)`. The factory ensures every component uses the same key structure.

**Why it matters**: Inconsistent query keys cause cache misses. If one component fetches with `['matches', 'all']` and another invalidates with `['matches']`, the invalidation won't work. The factory prevents this.

**See it in**: `queryKeys.js` in constants folder

---

## State Management Terms

### Global Cache Synchronizer

The `updateGlobalProfileState` function that updates all in-memory TanStack Query caches after a profile interaction (like sending interest or blocking). It searches through every relevant cache (matches feed, profile detail, activity lists, etc.) and updates the target profile's state in-place.

**Why it matters**: Without this function, each screen would need to refetch data from the server after every interaction. This would cause loading spinners everywhere and waste bandwidth.

**See it in**: `profileStateUtils.js`, interaction mutations

### Priority Task System

A counter-based mechanism (`usePriority`) that tracks how many expensive operations are currently running. Components check `isPrimaryLoading` to decide whether to show loading indicators or wait. For example, the notification unread count query waits until primary tasks finish before fetching.

**Why it matters**: Multiple operations starting at the same time would each show their own loading spinner, causing the UI to flicker. The priority system coordinates them so only one spinner is visible.

**See it in**: `PriorityContext`, `useManualRefetch`, notification queries

### Reference Counting

A pattern where a module-level counter tracks how many components need a resource. Used by `useScreenPrivacy` to track how many privacy-aware screens are mounted. Screen capture is only re-enabled when the counter reaches zero (all privacy screens unmounted).

**Why it matters**: Without reference counting, if two screens both prevent screen capture, and one unmounts and re-enables it, the second screen would lose its protection. Reference counting ensures protection stays active as long as at least one screen needs it.

**See it in**: `useScreenPrivacy` hook

### Dual State Source

A pattern where a piece of state exists in two places: React state for immediate updates and TanStack Query cache for persistence and cross-component access. Used by `AuthContext` where `isAuthenticated` is stored in both `useState` and `queryClient.setQueryData`.

**Why it matters**: React state updates instantly but does not survive page transitions or app restarts. Query cache persists across sessions. Using both gives instant updates AND persistence.

**See it in**: `AuthContext.setIsAuthenticated`

### Optimistic Update

A pattern where the UI updates immediately before the server confirms the change. For example, when sending interest, the button changes to "Interest Sent" instantly, even before the API call completes. If the API call fails, the change is rolled back.

**Why it matters**: Optimistic updates make the app feel fast. Without them, users would see a loading spinner every time they tap a button, which feels sluggish.

**See it in**: All profile interaction mutations in `useProfileInteractions`

---

## Data Terms

### Profile Interaction

Any action a user takes on another person's profile. The app supports 10 interaction types: send interest, cancel interest, accept interest, decline interest, remind interest, shortlist, unshortlist, block, unblock, and report.

**Why it matters**: Profile interactions are the core engagement loop of the app. Every interaction triggers optimistic updates, cache synchronization, and toast notifications.

**See it in**: `useProfileInteractions`, `profileStateUtils.js`

### Cursor-based Pagination

A pagination strategy where the server returns a cursor (an opaque token) instead of a page number. The client sends this cursor with the next request to get the next page. Used by the matches feed for infinite scroll.

**Why it matters**: Unlike page-based pagination, cursor-based pagination does not break when new items are added to the beginning of the list. This prevents duplicate items and missing items during infinite scroll.

**See it in**: Matches feed queries, activity infinite queries

### Offline-First Mode

A TanStack Query configuration where cached data is returned immediately even when the device is offline. When the network is restored, stale queries are refetched in the background. Mutations are queued and replayed when connectivity returns.

**Why it matters**: Mobile networks are unreliable. Offline-first mode ensures the user can always see something, even in an elevator or tunnel.

**See it in**: `queryClient` configuration

---

## UI and Component Terms

### Design Tokens

The smallest visual values in a design system: colors, typography sizes, spacing units, border radii, and shadow elevations. They are the single source of truth for the app's visual language. Every component imports from tokens instead of using hardcoded values.

Design tokens are organized in three layers:
1. **Foundation Tokens** -- Raw, immutable values (color hex values, font sizes in px)
2. **Semantic Tokens** -- Contextual mappings (button color = primary.main, card background = background.secondary)
3. **Component Tokens** -- Specific to individual components (gradientStart for GradientButton)

**Why it matters**: Without design tokens, every developer picks their own values and the app looks inconsistent. With tokens, changing one value updates the entire app. They also enable theming (light/dark mode) by swapping the semantic layer.

**See it in**: `src/styles/` folder, all component styles

### Atomic Design

A design methodology that breaks UIs into a hierarchy: atoms (smallest pieces like text, icons) -> molecules (combinations like buttons, inputs) -> organisms (complex sections like cards, headers) -> templates (layouts like screen containers).

**Why it matters**: Atomic design gives developers a shared vocabulary. A "molecule" is clearly defined. It also prevents duplication -- every button in the app comes from one source, not 50 custom implementations.

**See it in**: All UI components follow this hierarchy

### Shimmer Effect

An animated loading placeholder that mimics the layout of the actual content. Uses a pulsing opacity animation to create a "shimmer" or "skeleton" effect while data loads.

**Why it matters**: Shimmer effects are less jarring than spinner indicators. They show the user what the screen will look like, reducing perceived loading time.

**See it in**: All skeleton components in `src/components/skeletons/`

### Onboarding Flow

The 7-step wizard that new users complete after registration. Steps are: Personal Details, Religion and Community, Location Details, Education and Profession, About Yourself, Hobbies and Interests, Upload Photos.

**Why it matters**: The onboarding flow collects all the data needed for the matchmaking algorithm. Without complete data, the algorithm cannot find relevant matches. The flow supports resume-from-where-you-left-off.

**See it in**: Auth navigator, onboarding screens

### Stale-While-Revalidate

A caching strategy where the app shows cached data immediately (while it is stale) and then refetches fresh data in the background. When the fresh data arrives, the UI updates automatically.

**Why it matters**: This gives users instant loading (from cache) with fresh data (from background refetch). Without this, users would see a loading spinner on every screen transition.

**See it in**: TanStack Query with 5-minute staleTime

### Shimmer Effect

An animated loading placeholder that mimics the layout of the actual content. Uses a pulsing opacity animation to create a "shimmer" or "skeleton" effect while data loads.

**Why it matters**: Shimmer effects are less jarring than spinner indicators. They show the user what the screen will look like, reducing perceived loading time.

**See it in**: All skeleton components in `src/components/skeletons/`

---

## Network and Service Terms

### Bundle Size Budget

A size limit enforced on the JavaScript bundle to ensure fast app startup. The budget is typically 12-15MB for the full bundle. PRs that exceed the budget are flagged in CI. Optimization techniques include tree-shaking, lazy loading, removing unused libraries, and compressing assets.

**Why it matters**: On budget Android devices with slow networks, a 20MB+ bundle can take 30+ seconds to download, parse, and execute. A sub-12MB bundle loads in 3-5 seconds.

**See it in**: `metro.config.js`, bundle analysis scripts

### Draw Distance

A FlashList configuration that controls how many pixels ahead of the viewport items are pre-rendered. A draw distance of 3000px means items 3000px below the visible area are already rendered and ready to display when the user scrolls.

**Why it matters**: Too small a draw distance causes blank areas during fast scrolling. Too large a draw distance wastes memory and GPU. 3000px is the sweet spot for profile cards.

**See it in**: `PaginatedFlashList` component

### FlashList

A high-performance replacement for React Native's FlatList, built by Shopify. It achieves 55-60 FPS scrolling for lists of thousands of items by using estimated item sizes, UI thread layout calculation, and efficient viewport recycling.

**Why it matters**: FlatList janks at 100+ items. FlashList stays smooth at 10,000+ items. For social feeds with hundreds of profile cards, FlashList is essential.

**See it in**: `PaginatedFlashList` component, matches feed

### FCM Token

A unique token generated by Firebase Cloud Messaging for each device. The app registers this token with the backend so the server can send push notifications to this specific device.

**Why it matters**: Without FCM tokens, the server would not know which device to send notifications to. Token management (registration on login, deletion on logout) is critical for push notification delivery.

**See it in**: `fcmService.js`, auth context

### Token Refresh Subscriber Pattern

A pattern where multiple API requests that fail with 401 simultaneously are queued. Only one refresh request is made to get a new access token. When it completes, all queued requests retry with the new token.

**Why it matters**: Without this pattern, every failed 401 request would trigger its own refresh call, flooding the server with redundant requests. The subscriber pattern ensures only one refresh happens.

**See it in**: `apiClient.js`, token refresh mechanism

### Temp ID

A temporary identifier assigned to a message when it is sent optimistically. The format is `temp-{timestamp}`. When the server confirms the message, the temp ID is replaced with the real server ID.

**Why it matters**: Temp IDs allow the UI to show the message instantly while the server processes it. Without temp IDs, the message would appear only after the API call completes.

**See it in**: Chat message sending, message deduplication

---

## General Developer Terms

### Feature-First Structure

A project organization where files are grouped by business domain (feature) instead of by technical role (type). For example, all authentication files live under `features/auth/` instead of being spread across `screens/`, `hooks/`, `services/`.

**Why it matters**: Feature-first structure reduces cognitive load. When you work on authentication, you only open files in one folder. Type-first structure forces you to jump between 5-6 folders for a single feature.

**See it in**: The entire `src/features/` directory

### Three-Layer Architecture

A pattern where the codebase is divided into three layers: Presentation (screens, components), Business Logic (hooks, contexts, utils), and Service (API calls, storage, WebSocket). Each layer can only talk to the layer directly below it.

**Why it matters**: This strict separation makes the code testable (you can mock the service layer), maintainable (changing an API endpoint only affects the service layer), and scalable (new features follow the same pattern).

**See it in**: All feature modules follow this pattern

### Barrel File (Index File)

A file named `index.js` that re-exports everything a feature makes public. External features and navigators import from the barrel file instead of deep paths.

**Why it matters**: Barrel files create a clear public API for each feature. Internal restructuring does not affect consumers as long as the barrel exports remain the same.

**Example**: `import { Login } from '../features/auth'` instead of `import Login from '../features/auth/screens/Login'`
