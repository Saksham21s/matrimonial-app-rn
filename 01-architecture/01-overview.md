# System Architecture Overview

## The Big Picture

This is a **three-layer React Native application** designed for a matrimonial/social discovery platform. The architecture prioritizes **offline resilience**, **real-time synchronization**, and **feature independence** -- qualities that become critical when building social applications at scale.

The app must handle:
-   Thousands of profile cards in an infinite-scrolling feed
-   Real-time chat with read receipts and presence indicators
-   Multi-step registration with resume-from-where-you-left-off
-   Payment processing with multiple gateway integrations
-   Push notifications with deep linking
-   Two languages (English/French) with server-side localization

Every architectural decision below was made to serve these requirements without premature optimization.

## Three-Layer Architecture

```mermaid
flowchart TD
    subgraph UI_Layer["Presentation Layer"]
        A["App.js -- Entry Point<br/><small>Provider composition, font loading, FCM init</small>"]
        B["Navigators<br/><small>React Navigation stacks & tabs</small>"]
        C["Screens<br/><small>Feature screens composed from hooks</small>"]
        D["Components<br/><small>Reusable UI primitives</small>"]
        E["Custom Hooks<br/><small>Business logic orchestrators</small>"]
    end

    subgraph State_Layer["State Layer"]
        F["TanStack Query Cache<br/><small>Server state with persistence</small>"]
        G["React Contexts<br/><small>Auth, Chat, Notification, Lookup</small>"]
        H["AsyncStorage<br/><small>Non-sensitive cache & preferences</small>"]
        I["SecureStore<br/><small>Encrypted tokens & credentials</small>"]
    end

    subgraph Service_Layer["Service Layer"]
        J["API Client<br/><small>fetch wrapper with retry & timeout</small>"]
        K["WebSocket Service<br/><small>Real-time bidirectional comms</small>"]
        L["Storage Services<br/><small>SecureStore + AsyncStorage wrappers</small>"]
        M["FCM Service<br/><small>Push notification lifecycle</small>"]
    end

    subgraph External["External Systems"]
        N["REST API Backend<br/><small>Django REST Framework</small>"]
        O["WebSocket Server<br/><small>Django Channels</small>"]
        P["Firebase FCM<br/><small>Push notification infrastructure</small>"]
        Q["Payment Gateways<br/><small>PawaPay + Flutterwave</small>"]
    end

    A --> B
    B --> C
    C --> D
    C --> E
    E --> F
    E --> G
    F --> J
    G --> K
    J --> N
    K --> O
    M --> P
    F --> H
    G --> I
    L --> H
    L --> I
```

### Layer 1: Presentation Layer

Everything the user sees and touches. Screens never call services directly -- they call hooks, which call services. This indirection is the key testability and maintainability pattern.

**What lives here:**
-   `App.js` -- Entry point with provider composition
-   `src/navigation/` -- All navigators (Root, Auth, Main, Tab, Feature-specific)
-   `src/components/` -- UI primitives (`ui/`), common patterns (`common/`), skeletons (`skeletons/`), layout (`layout/`)
-   `src/features/*/screens/` -- Feature screens
-   `src/features/*/components/` -- Feature-specific components

### Layer 2: State Layer

Two parallel state systems:
1.  **TanStack Query** manages ALL server-derived state with automatic caching, deduplication, and background refetching
2.  **React Context** manages truly global ephemeral state (auth status, premium status, WebSocket connectivity)

**Why not Redux?** TanStack Query gives us cache invalidation, pagination, retry, optimistic updates, and persistence out of the box. Redux would duplicate this functionality while adding boilerplate. The remaining global state (auth, chat, notifications) maps naturally to 7 focused Context providers.

### Layer 3: Service Layer

Stateless singleton objects that wrap external dependencies. They are pure I/O -- no business logic, just API calls, storage operations, and socket management.

## Tech Stack -- Why Each Choice

| Technology | Version | Why This Choice | Alternative Considered |
|-----------|---------|-----------------|----------------------|
| React Native | 0.81.5 | Cross-platform from single codebase | Flutter (larger bundle, smaller RN ecosystem) |
| Expo | 54 | Managed build pipeline, OTA updates | bare RN (more control, more maintenance) |
| TanStack Query | 5.x | Built-in cache, pagination, retry | Redux Toolkit Query (more opinionated) |
| React Navigation | 7.x | Industry standard, deep linking, native transitions | react-native-navigation (less flexible) |
| FlashList | 2.x | 10x faster than FlatList for large datasets | RecyclerListView (less maintained) |
| i18next | 26.x | Lazy loading, namespace isolation, framework-agnostic | react-i18next (part of the same ecosystem) |
| Firebase FCM | 24.x | Free, reliable push infrastructure | OneSignal (paid at scale) |

## Design Decisions Explained

### Why Feature-First over Type-First?

**Type-first** (all components in one folder, all hooks in another) causes:
-   Files from unrelated features in the same folder
-   Difficulty finding what belongs to what
-   Merge conflicts when multiple features touch the same file
-   No clear ownership boundary

**Feature-first** solves this:
```
src/features/matches/  -- Everything matches-related
src/features/chat/     -- Everything chat-related
src/features/auth/     -- Everything auth-related
```

Each feature can be developed, tested, and even code-split independently.

### Why Custom WebSocket over Socket.IO?

Socket.IO requires the server to run the Socket.IO protocol. Since the backend uses Django Channels (standard WebSocket), Socket.IO would require adapter middleware. The custom wrapper is ~200 lines and gives full control over:
-   Token-based authentication in URL params
-   Heartbeat interval (30s ping)
-   Reconnection strategy (5 attempts, 10s delay)
-   Listener subscription management

### Why Exported Theme Object over Global Stylesheet?

The `theme` object (colors, spacing, typography, radius, shadows) is: 
1.  **Tree-shakeable** -- unused values are removed at build time
2.  **Importable selectively** -- components import only what they need
3.  **Type-checkable** -- TypeScript catches typos
4.  **Testable** -- can be mocked or overridden in tests
5.  **Single source of truth** -- no magic values anywhere

## Build & Dependency Management

Package.json overrides patch known vulnerabilities in transitive dependencies:

```json
{
  "overrides": {
    "braces": "^3.0.3",
    "ws": "^8.19.0",
    "micromatch": "^4.0.8",
    "fast-xml-parser": "^5.3.7",
    "postcss": "^8.5.10",
    "uuid": "^14.0.0",
    "flatted": "^3.3.0",
    "@xmldom/xmldom": "^0.9.1",
    "minimatch": "^9.0.0",
    "tar": "^7.5.15",
    "lodash": "^4.17.21",
    "undici": "^6.13.0",
    "node-forge": "^1.3.1",
    "protobufjs": "^7.4.0",
    "@protobufjs/utf8": "^1.1.0"
  }
}
```

## Where To Go Next

-   **For a deep dive into how data flows**: [Layer Architecture](./02-layer-architecture.md) explains the strict dependency rules between layers
-   **For understanding the provider tree**: [Provider Composition](./03-provider-composition.md) shows how 11 providers are composed in App.js
-   **For feature module organization**: [Feature Module Structure](./04-feature-module-structure.md) shows the directory convention with a complete matches feature example
-   **For scalability patterns**: [Scalability Considerations](./06-scalability-considerations.md) covers caching, pagination, and network optimization
-   **For dependency injection patterns**: [Dependency Injection Patterns](./05-dependency-injection-patterns.md) covers hook composition, context injection, and service factories
