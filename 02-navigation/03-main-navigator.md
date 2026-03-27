# MainNavigator -- Post-Authentication Screen Management

## Why a Main Navigator

Once the user is authenticated and has completed onboarding, they enter the main app. The Main Navigator wraps the tab interface and provides access to global screens that need to appear above the tabs:

- **Subscription flow** -- Plan selection and checkout (needs full screen)
- **Notifications screen** -- Full-screen notification list
- **Future global modals** -- Image preview, profile detail from any tab

The key design decision: global screens live ABOVE the tab navigator. This means they slide over the tabs and preserve the tab state when dismissed.

## Navigator Structure

```mermaid
flowchart TD
    subgraph MainNavigator["MainNavigator (Root Stack)"]
        Tabs["MainTabs\nBottom Tab Navigator\nDefault screen"]
        SubStack["SubscriptionStack\nFull-screen stack\nPlans -> Checkout -> Success"]
        Notifs["Notifications\nFull-screen modal\nSlides over tabs"]
    end

    subgraph TabNavigator["TabNavigator (4 Tabs)"]
        Matches["MatchesTab\nDiscovery feed"]
        Activity["ActivityTab\nEngagement feed"]
        Messages["MessagesTab\nChat"]
        Account["AccountTab\nSettings & Profile"]
    end

    MainNavigator --> Tabs
    MainNavigator --> SubStack
    MainNavigator --> Notifs
    Tabs --> Matches
    Tabs --> Activity
    Tabs --> Messages
    Tabs --> Account
```

## Screens in MainNavigator

| Screen | Type | Purpose | Navigation |
|--------|------|---------|------------|
| MainTabs | Tab Navigator | Default view with 4 bottom tabs | None (default) |
| SubscriptionStack | Feature Stack | Plan selection, checkout, transactions | Navigated from any tab |
| Notifications | Full-screen modal | Notification list with read/unread | Navigated from any tab |

### SubscriptionStack (Feature Stack)

The subscription flow needs its own stack because it contains multiple screens (plans, checkout, transaction history, transaction detail) that should feel like a continuous flow:

```javascript
const SubscriptionNavigator = () => (
  <Stack.Navigator>
    <Stack.Screen name="UnlimitedAccess" component={UnlimitedAccess} />
    <Stack.Screen name="SubscriptionCheckout" component={SubscriptionCheckout} />
    <Stack.Screen name="PremiumSuccess" component={PremiumSuccess} />
    <Stack.Screen name="TransactionHistory" component={TransactionHistory} />
    <Stack.Screen name="TransactionDetail" component={TransactionDetail} />
  </Stack.Navigator>
);
```

**Why a separate stack?** The subscription screens need full-screen presentation without tab bar interference. Placing them in a stack above the tabs achieves this naturally.

### Notifications (Global Modal)

The notifications screen uses `presentation: 'fullScreenModal'` to slide up from the bottom over any tab:

```javascript
<Stack.Screen
  name="Notifications"
  component={Notifications}
  options={{ presentation: 'fullScreenModal' }}
/>
```

This preserves the underlying tab state. When the user dismisses notifications, they return exactly to what they were viewing.

## Cross-Tab and Global Navigation

Navigating to a screen in another tab:

```javascript
// Navigate to Chat tab, then open ChatRoom with conversation
navigation.navigate('MainTabs', {
  screen: 'MessagesTab',
  params: { screen: 'ChatRoom', params: { conversationId } }
});

// Navigate to subscription (above tabs)
navigation.navigate('SubscriptionStack', {
  screen: 'SubscriptionCheckout',
  params: { planId, planName, price }
});

// Open notifications modal
navigation.navigate('Notifications');
```

## Future Expansion

The MainNavigator is designed for easy expansion:

```javascript
<Stack.Screen
  name="ImagePreview"
  component={ImagePreview}
  options={{ presentation: 'fullScreenModal' }}
/>
<Stack.Screen
  name="ProfileDetailModal"
  component={ProfileDetailModal}
  options={{ presentation: 'modal' }}
/>
```

Any screen that needs to appear above the tabs can be added here without modifying the tab navigator.

## Common Mistakes

1. **Placing screens inside tab navigators that should be global** -- Subscription screens placed inside a tab navigator would show the tab bar and lose the modal feel.

2. **Deep nesting for cross-tab navigation** -- Using `navigation.getParent()` to navigate up and then down creates fragile code. Use the nested `screen` and `params` syntax instead.

3. **Not preserving state on modal dismiss** -- When dismissing a modal like Notifications, the underlying tab state should be preserved. Using `fullScreenModal` presentation does this automatically.

## Where To Go Next

- [Routing Architecture](./01-routing-architecture.md) -- Overall navigation design
- [Tab Navigator](./04-tab-navigator.md) -- Bottom tab configuration
- [Deep Linking](./05-deep-linking.md) -- External URL navigation
