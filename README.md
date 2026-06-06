# Matrimonial Application -- Engineering Architecture & Developer Documentation

## A Production-Grade React Native Social Discovery Platform

This documentation is a comprehensive reference for the architecture, design patterns, and engineering decisions behind a full-featured matrimonial/social discovery application. Every pattern documented here follows proven production engineering standards -- from state management to real-time communication, payment processing, and beyond.

Whether you are evaluating this codebase for a senior engineering role, looking to build something similar, or studying production React Native patterns, each document stands alone while cross-referencing deeper context across the entire documentation tree.

---

## 01-architecture -- System Design & Engineering Philosophy

| Doc | Topic | What You Will Learn |
|-----|-------|---------------------|
| [01-overview](./01-architecture/01-overview.md) | High-level system architecture | Three-layer architecture, tech stack decisions, why no Redux, dependency management |
| [02-layer-architecture](./01-architecture/02-layer-architecture.md) | Separation of concerns | Presentation vs business logic vs service layers, data flow diagrams |
| [03-provider-composition](./01-architecture/03-provider-composition.md) | Provider pattern | ProviderComposer, thin provider pattern, provider ordering |
| [04-feature-module-structure](./01-architecture/04-feature-module-structure.md) | Feature-first organization | Directory conventions, composable hook pattern, barrel exports |
| [05-dependency-injection](./01-architecture/05-dependency-injection-patterns.md) | DI patterns | Hook composition, context injection, service factory, query key factory |
| [06-scalability](./01-architecture/06-scalability-considerations.md) | Scale readiness | Horizontal scaling, FlashList, cursor pagination, offline-first, cache syncing |

**Start here** if you want to understand the big picture. The [Layer Architecture](./01-architecture/02-layer-architecture.md) doc is the best entry point for understanding how data flows through the system.

## 02-navigation -- Routing & Screen Architecture

| Doc | Topic | What You Will Learn |
|-----|-------|---------------------|
| [01-routing-architecture](./02-navigation/01-routing-architecture.md) | Navigation tree | Full navigation tree diagram, RootNavigator decision logic, stack composition |
| [02-auth-navigator](./02-navigation/02-auth-navigator.md) | Auth routing | Login flow, registration flow, onboarding flow, dynamic initial route |
| [03-main-navigator](./02-navigation/03-main-navigator.md) | Post-auth routing | Tab wrapper, global modals, subscription stack |
| [04-tab-navigator](./02-navigation/04-tab-navigator.md) | Bottom tabs | Tab configuration, feature navigators, custom tab bar |
| [05-deep-linking](./02-navigation/05-deep-linking.md) | Deep links | URL scheme, push notification routing, parameter handling |

**Start here** if you are debugging a navigation issue or adding a new screen. The [Routing Architecture](./02-navigation/01-routing-architecture.md) doc has a complete navigation tree diagram.

## 03-state-management -- Server State & Context

| Doc | Topic | What You Will Learn |
|-----|-------|---------------------|
| [01-react-query-cache-strategy](./03-state-management/01-react-query-cache-strategy.md) | TanStack Query setup | Cache configuration, persistence, query key factory, invalidation strategy |
| [02-context-providers](./03-state-management/02-context-providers.md) | React Context providers | All 7 providers, thin provider pattern, dual state source pattern |
| [03-auth-context-deep-dive](./03-state-management/03-auth-context-deep-dive.md) | Auth state | Session restore, login flow diagram, logout sequence, inactivity detection |
| [04-chat-realtime-sync](./03-state-management/04-chat-realtime-sync.md) | WebSocket sync | Event handling, app state lifecycle, read receipt optimization |
| [05-lookup-cache-strategy](./03-state-management/05-lookup-cache-strategy.md) | Reference data | Priority sequence fetching, dual cache layers, dynamic lookups |
| [06-priority-task-system](./03-state-management/06-priority-task-system.md) | Task coordination | Counter-based loading, profile details coordination, manual refetch |

**Start here** if you are confused about where data lives. The [TanStack Query Cache Strategy](./03-state-management/01-react-query-cache-strategy.md) doc is foundational -- it explains the caching philosophy that everything else builds on.

## 04-api-services -- Network & Storage Layer

| Doc | Topic | What You Will Learn |
|-----|-------|---------------------|
| [01-api-client-architecture](./04-api-services/01-api-client-architecture.md) | HTTP client | Request pipeline, response normalization, timeout management, FormData support |
| [02-token-refresh](./04-api-services/02-token-refresh-mechanism.md) | Token lifecycle | 401 handling, subscriber pattern, auth route blacklist, refresh queue |
| [03-retry-timeout](./04-api-services/03-retry-and-timeout-strategy.md) | Resilience strategy | Exponential backoff, AbortController signals, dual retry layers |
| [04-websocket-service](./04-api-services/04-websocket-service.md) | Real-time transport | Connection lifecycle, heartbeat, reconnection, listener pattern |
| [05-secure-storage](./04-api-services/05-secure-storage-strategy.md) | Storage architecture | Two-tier storage, data classification, SecureStore vs AsyncStorage |
| [06-lookup-fetching](./04-api-services/06-lookup-data-fetching.md) | Reference data API | Service methods, API routes, signal propagation |

**Start here** if you need to understand how the app communicates with servers. The [API Client Architecture](./04-api-services/01-api-client-architecture.md) doc has a complete request pipeline diagram.

## 05-authentication -- Auth & User Lifecycle

| Doc | Topic | What You Will Learn |
|-----|-------|---------------------|
| [01-auth-flow-overview](./05-authentication/01-auth-flow-overview.md) | Auth system | Two auth methods, flow diagram, token architecture, service layer |
| [02-phone-otp](./05-authentication/02-phone-otp-authentication.md) | SMS-based auth | useLogin hook, useRegister hook, useOtp hook, isMounted pattern |
| [03-google-auth](./05-authentication/03-google-authentication.md) | Social login | Google OAuth flow, useGoogleAuth hook, SocialLogin component |
| [04-session-restore](./05-authentication/04-session-restore-flow.md) | Cold start restore | Token hydration, stub profile pattern, inactivity detection |
| [05-onboarding-flow](./05-authentication/05-registration-onboarding-flow.md) | Registration wizard | 7-step wizard, registration state, profile completion API, data mappers |
| [06-logout-cleanup](./05-authentication/06-logout-and-cleanup.md) | Clean logout | Multi-step cleanup sequence, FCM deletion, selective cache clearing |

**Start here** if you are working on login/registration issues. The [Auth Flow Overview](./05-authentication/01-auth-flow-overview.md) doc has the complete flow diagram.

## 06-features -- Feature Modules Deep Dive

### 06.1 Matches Feed

| Doc | Topic | What You Will Learn |
|-----|-------|---------------------|
| [01-overview](./06-features/01-matches-feed/01-overview.md) | Discovery engine | Architecture diagram, screens, data flow, composable hooks |
| [02-hook-architecture](./06-features/01-matches-feed/02-hook-architecture.md) | Hook composition | Orchestrator pattern, 4 sub-hooks, state shape, return values |
| [03-profile-interactions](./06-features/01-matches-feed/03-profile-interactions.md) | User actions | 10 interaction types, profile states, normalization, state utils |
| [04-cache-synchronization](./06-features/01-matches-feed/04-cache-synchronization.md) | Cross-screen sync | updateGlobalProfileState, search strategy, invalidation schedule |
| [05-matching-modes](./06-features/01-matches-feed/05-matching-modes.md) | Mode A/B system | Preference gating, mode logic, checklist, preference fulfillment flow |

### 06.2 Chat System

| Doc | Topic | What You Will Learn |
|-----|-------|---------------------|
| [01-overview](./06-features/02-chat/01-overview.md) | Chat architecture | Architecture diagram, components, hooks, data models |
| [02-real-time-messaging](./06-features/02-chat/02-real-time-messaging.md) | WebSocket messaging | Connection lifecycle, send paths, message status flow, predefined messages |
| [03-message-sync](./06-features/02-chat/03-message-sync-mechanism.md) | Sync & dedup | Message deduplication, read receipt flow, optimistic conversation updates |
| [04-failed-messages](./06-features/02-chat/04-failed-message-handling.md) | Offline queue | Failed message queue, AsyncStorage persistence, retry logic |

### 06.3 Activity Feed

| Doc | Topic | What You Will Learn |
|-----|-------|---------------------|
| [01-overview](./06-features/03-activity/01-overview.md) | Activity system | 6 tabs, hook architecture, activity list base, queries |
| [02-hooks](./06-features/03-activity/02-activity-hooks-architecture.md) | Activity hooks | Composable hooks, activity stats, tab components |

### 06.4 Subscription

| Doc | Topic | What You Will Learn |
|-----|-------|---------------------|
| [01-overview](./06-features/04-subscription/01-overview.md) | Subscription system | Architecture diagram, screens, data models |
| [02-payment-gateway](./06-features/04-subscription/02-payment-gateway-integration.md) | Payment processing | PawaPay integration, Flutterwave, transaction flow, receipt handling |
| [03-premium-features](./06-features/04-subscription/03-premium-features.md) | Premium gating | State management, feature gating, plan cards, upgrade UI |

### 06.5 Notifications

| Doc | Topic | What You Will Learn |
|-----|-------|---------------------|
| [01-fcm-integration](./06-features/05-notifications/01-fcm-integration.md) | Firebase Cloud Messaging | FCM service, foreground notifications, token lifecycle, permission handling |
| [02-notification-sync](./06-features/05-notifications/02-notification-sync.md) | Notification sync | WebSocket sync, unread count, optimistic mark-as-read, rollback |

### 06.6 Partner Preferences

| Doc | Topic | What You Will Learn |
|-----|-------|---------------------|
| [01-preferences-system](./06-features/06-partner-preferences/01-preferences-system.md) | Preference engine | State shape, context provider, data mappers, DualThumbSlider, filter integration |

## 07-ui-design-system -- Visual Language & Components

| Doc | Topic | What You Will Learn |
|-----|-------|---------------------|
| [01-design-tokens](./07-ui-design-system/01-design-tokens.md) | Design system | Color system, typography (Poppins), spacing, radius, shadows, theme export |
| [02-component-library](./07-ui-design-system/02-component-library.md) | UI components | GradientButton, Input, Dropdown, OtpInput, Toggle, ChipGroup, Toast, StatusModal, EmptyState |
| [03-responsive-layout](./07-ui-design-system/03-responsive-layout-system.md) | Screen adaptation | Scaling utilities, device detection, layout components (ScreenContainer, StickyFooter) |
| [04-skeleton-loading](./07-ui-design-system/04-skeleton-loading.md) | Loading states | ShimmerEffect, skeleton components for each screen, usage pattern |
| [05-reusable-patterns](./07-ui-design-system/05-reusable-patterns.md) | Composition patterns | ScreenContainer, ProfileAvatar, DraggablePhotoGrid, RangeSlider, ConfirmationModal |

## 08-hooks-and-patterns -- Custom Hooks Architecture

| Doc | Topic | What You Will Learn |
|-----|-------|---------------------|
| [01-overview](./08-hooks-and-patterns/01-custom-hooks-overview.md) | Hook categories | Feature hooks, shared hooks, context hooks, design principles |
| [02-data-fetching](./08-hooks-and-patterns/02-data-fetching-hooks.md) | Query hooks | Query pattern, infinite query, selectors, enabled conditions, signal propagation |
| [03-form-handling](./08-hooks-and-patterns/03-form-handling-hooks.md) | Form engine | useProfileForm, validation, save workflow, error handling |
| [04-interaction-engine](./08-hooks-and-patterns/04-profile-interaction-engine.md) | Profile actions | createProfileMutation factory, 10 mutation configs, ID resolution, name extraction |
| [05-screen-privacy](./08-hooks-and-patterns/05-screen-privacy-hook.md) | Screenshot protection | Reference counting pattern, preventScreenCapture, lifecycle integration |
| [06-action-notify](./08-hooks-and-patterns/06-action-notification-pattern.md) | Action feedback | useActionNotify, loading state, toast integration, error handling |
| [07-manual-refetch](./08-hooks-and-patterns/07-manual-refetch-pattern.md) | Data refresh | Priority coordination, Promise.all pattern, cleanup |

## 09-i18n -- Internationalization

| Doc | Topic | What You Will Learn |
|-----|-------|---------------------|
| [01-internationalization](./09-i18n/01-internationalization.md) | i18n architecture | i18next setup, namespace organization, usage patterns, language change detection |
| [02-language-detection](./09-i18n/02-language-detection.md) | Language detection | Custom detector, priority chain, API headers, supported languages |

## 10-testing -- Quality Assurance

| Doc | Topic | What You Will Learn |
|-----|-------|---------------------|
| [01-testing-strategy](./10-testing/01-testing-strategy.md) | Test architecture | Jest configuration, test types (unit/hook), test counts, test wrapper |
| [02-hook-testing](./10-testing/02-hook-testing-patterns.md) | Hook test patterns | renderHook pattern, API mocking, async state testing, error scenarios |
| [03-mock-setup](./10-testing/03-mock-and-test-wrapper-setup.md) | Test infrastructure | TestWrapper, react-native mocks, AsyncStorage mock, navigation mock |

## 11-performance-optimization -- Speed & Efficiency

| Doc | Topic | What You Will Learn |
|-----|-------|---------------------|
| [01-caching-strategy](./11-performance-optimization/01-caching-strategy.md) | Multi-tier caching | 4 cache tiers, persistence, stale-while-revalidate, selective invalidation |
| [02-flash-list](./11-performance-optimization/02-flash-list-optimization.md) | List performance | PaginatedFlashList, estimated item size, draw distance, memory management |
| [03-bundle-size](./11-performance-optimization/03-bundle-size-optimization.md) | Bundle optimization | Dependency overrides, tree shaking, SVG transformer, bundle analysis |
| [04-network](./11-performance-optimization/04-network-optimization.md) | Network optimization | Offline-first, exponential backoff, deduplication, connection-aware behavior |

## 12-security -- Protection & Privacy

| Doc | Topic | What You Will Learn |
|-----|-------|---------------------|
| [01-data-security](./12-security/01-data-security.md) | Data classification | 4-tier classification, SecureStore encryption, token protection, logout security |
| [02-screen-capture](./12-security/02-screen-capture-protection.md) | Screenshot prevention | ScreenCapture API, reference counting, protected screens list |
| [03-token-management](./12-security/03-token-management.md) | Token lifecycle | Token types, lifecycle diagram, injection, subscriber pattern, cleanup |

## 13-backend -- Server-Side Architecture

| Doc | Topic | What You Will Learn |
|-----|-------|---------------------|
| [01-api-design](./13-backend/01-api-design.md) | REST API design | Authenticatin, profile, matches, chat endpoints, WebSocket events, ERD diagram |
| [02-database-schema](./13-backend/02-database-schema.md) | Data models | Entity relationship diagram, 12 core models, key relationships, indexed fields |

## Quick Reference

- [Glossary of Terms](./GLOSSARY.md) -- Definitions of domain-specific terms used throughout the documentation

---

## How to Read This Documentation

**For architecture understanding**: Start at [01-architecture/01-overview.md](./01-architecture/01-overview.md), then [02-layer-architecture.md](./01-architecture/02-layer-architecture.md), then follow the data flow to [03-state-management/01-react-query-cache-strategy.md](./03-state-management/01-react-query-cache-strategy.md).

**For feature implementation**: Start at the feature overview (e.g. [06-features/01-matches-feed/01-overview.md](./06-features/01-matches-feed/01-overview.md)), then dive into hooks, components, and services from the internal links.

**For contributing**: Read [01-architecture/04-feature-module-structure.md](./01-architecture/04-feature-module-structure.md) first to understand the folder conventions, then the feature module relevant to your work.

**For testing**: Start at [10-testing/01-testing-strategy.md](./10-testing/01-testing-strategy.md), then [02-hook-testing-patterns.md](./10-testing/02-hook-testing-patterns.md) for practical examples.

## Learning Path -- Recommended Reading Order

For maximum learning, follow these docs in order. Each step links to the specific document you should read next.

### Step 1: Understand the Big Picture

Start with [Layer Architecture](./01-architecture/02-layer-architecture.md) to understand how data flows between presentation, business logic, and service layers. Then read [System Architecture Overview](./01-architecture/01-overview.md) for the complete tech stack and design philosophy.

### Step 2: Learn the State Management Strategy

Read [TanStack Query Cache Strategy](./03-state-management/01-react-query-cache-strategy.md) -- this is the most important architectural decision in the app. Every feature builds on this. Then read [Context Providers](./03-state-management/02-context-providers.md) to understand how React Context complements the query cache.

### Step 3: Explore the API Communication Layer

Study [API Client Architecture](./04-api-services/01-api-client-architecture.md) and [Token Refresh Mechanism](./04-api-services/02-token-refresh-mechanism.md) to understand how the app talks to the backend securely and resiliently.

### Step 4: Dive into Authentication

Walk through [Auth Flow Overview](./05-authentication/01-auth-flow-overview.md) and [Session Restore Flow](./05-authentication/04-session-restore-flow.md) to understand the complete auth lifecycle from cold start to logout.

### Step 5: Master the Core Feature: Matches Feed

Read [Matches Feed Overview](./06-features/01-matches-feed/01-overview.md), then [Hook Architecture](./06-features/01-matches-feed/02-hook-architecture.md), and finally [Cache Synchronization](./06-features/01-matches-feed/04-cache-synchronization.md) -- this is the most sophisticated feature in the app.

### Step 6: Understand Real-time Chat

Study [Chat System Overview](./06-features/02-chat/01-overview.md) and [Real-time Messaging](./06-features/02-chat/02-real-time-messaging.md) to learn the WebSocket-powered chat system.

### Step 7: Learn the UI Design System

Read [Design Tokens](./07-ui-design-system/01-design-tokens.md) and [Component Library](./07-ui-design-system/02-component-library.md) to understand the visual language.

### Step 8: Study Custom Hooks

Read [Custom Hooks Overview](./08-hooks-and-patterns/01-custom-hooks-overview.md) and [Profile Interaction Engine](./08-hooks-and-patterns/04-profile-interaction-engine.md) to learn the hook architecture patterns.

### Step 9: Performance & Security

Finish with [Caching Strategy](./11-performance-optimization/01-caching-strategy.md) and [Data Security](./12-security/01-data-security.md) to understand how the app performs at scale and protects user data.

## Tech Stack Summary

| Layer | Technology | Purpose | Key Doc |
|-------|-----------|---------|---------|
| Framework | React Native 0.81.5 / Expo 54 | Cross-platform mobile | [Architecture](./01-architecture/01-overview.md) |
| Language | JavaScript (JS) | Application logic | [Layer Architecture](./01-architecture/02-layer-architecture.md) |
| Navigation | React Navigation 7 | Stack, tab, deep link | [Routing](./02-navigation/01-routing-architecture.md) |
| Server State | TanStack Query 5 | API caching & sync | [Cache Strategy](./03-state-management/01-react-query-cache-strategy.md) |
| Real-time | Custom WebSocket | Chat, presence, notifs | [WebSocket](./04-api-services/04-websocket-service.md) |
| Storage | expo-secure-store + AsyncStorage | Secure + cache | [Storage Strategy](./04-api-services/05-secure-storage-strategy.md) |
| Styling | StyleSheet + theme object | Design system | [Design Tokens](./07-ui-design-system/01-design-tokens.md) |
| i18n | i18next + react-i18next | Multi-language | [i18n](./09-i18n/01-internationalization.md) |
| Payments | PawaPay + Flutterwave | Billing | [Payment Gateway](./06-features/04-subscription/02-payment-gateway-integration.md) |
| Push | Firebase Cloud Messaging | Notifications | [FCM](./06-features/05-notifications/01-fcm-integration.md) |
| Lists | @shopify/flash-list | Performance lists | [FlashList](./11-performance-optimization/02-flash-list-optimization.md) |
| Testing | Jest + RN Testing Lib | Verification | [Testing](./10-testing/01-testing-strategy.md) |

## Architecture Principles

1.  **Feature-First Organization** -- Every feature is a self-contained module. See [Feature Module Structure](./01-architecture/04-feature-module-structure.md).
2.  **Separation of Concerns** -- UI never calls APIs directly. See [Layer Architecture](./01-architecture/02-layer-architecture.md).
3.  **Server State as Source of Truth** -- TanStack Query manages all server data. See [Cache Strategy](./03-state-management/01-react-query-cache-strategy.md).
4.  **Optimistic UI Everywhere** -- Cache updates before server confirms. See [Profile Interactions](./06-features/01-matches-feed/03-profile-interactions.md).
5.  **Composable Hooks** -- Feature hooks composed from focused sub-hooks. See [Hook Architecture](./08-hooks-and-patterns/01-custom-hooks-overview.md).
6.  **Design Token System** -- All visuals from single theme object. See [Design Tokens](./07-ui-design-system/01-design-tokens.md).
7.  **Offline-First** -- Graceful network failure handling. See [Network Optimization](./11-performance-optimization/04-network-optimization.md).
