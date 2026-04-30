# Premium Features & Gating

## Premium State Management

Premium status is maintained in two synchronized locations for instant and persistent access:

```
┌─────────────────────────────────────────────┐
│            Premium State Flow               │
├─────────────────────────────────────────────┤
│                                             │
│  Payment Complete                            │
│       │                                      │
│       ▼                                      │
│  AuthContext.setIsPremium(true)              │
│       │                                      │
│       ├─────► UI instantly updates            │
│       │      (no refetch needed)              │
│       │                                      │
│       └─────► SecureStore.setItem(            │
│                 IS_PREMIUM, 'true')           │
│                (survives app restart)         │
│                                             │
│  App Launch                                   │
│       │                                      │
│       ▼                                      │
│  AuthContext initialization                   │
│       │                                      │
│       ├─────► Read IS_PREMIUM from            │
│       │       SecureStore                     │
│       │                                      │
│       └─────► Fetch subscription from         │
│                API (syncs on mismatch)        │
│                                             │
└─────────────────────────────────────────────┘
```

```typescript
// AuthContext premium state
const [isPremium, setIsPremium] = useState(false);

// On login or payment success:
secureStorageService.setItem(STORAGE_KEYS.IS_PREMIUM, String(isPrem));
```

## Feature Gating Implementation

Premium features are gated at the component level using the `isPremium` boolean:

```typescript
// Generic gating pattern used throughout the app
const { isPremium } = useAuth();

// 1. Show upgrade prompt for premium-only actions
{!isPremium && (
    <UpgradeModal 
        visible={showUpgrade} 
        message="Upgrade to send unlimited messages"
    />
)}

// 2. Disable premium-only features with upgrade redirect
<ActionCircle
    icon="message"
    disabled={!isPremium}
    onPress={!isPremium 
        ? () => setShowUpgrade(true)  // Redirect to upgrade
        : handleMessage               // Execute action
    }
/>

// 3. Blur premium content
{!isPremium ? (
    <BlurView intensity={20}>
        <ProfilePhoto source={photo} />
    </BlurView>
) : (
    <ProfilePhoto source={photo} />
)}
```

## Premium Feature List

| Feature | Free | Premium |
|---------|------|---------|
| View Matches Feed | ✅ Yes | ✅ Yes |
| Send Interest | ✅ Yes (limited) | ✅ Unlimited |
| Shortlist Profiles | ✅ Yes | ✅ Yes |
| View Profile Photos | ⚠️ Blurred | ✅ Full |
| Send Messages | ⚠️ Limited (upgrade prompt) | ✅ Unlimited |
| See Who Viewed You | ❌ No | ✅ Yes |
| Priority Support | ❌ No | ✅ Yes |
| Filters | ✅ Basic | ✅ Advanced |
| Premium Badge | ❌ No | ✅ Visible on profile |

## Premium UI Components

### PremiumUpgradeState

A reusable upgrade prompt displayed when users try to access a premium feature:

```typescript
// From PremiumUpgradeState.js
const PremiumUpgradeState = ({ message, onUpgrade }) => (
    <View style={styles.container}>
        <LockIcon size={48} color={colors.grey} />
        <Text style={styles.message}>{message}</Text>
        <GradientButton 
            title="Upgrade Now" 
            onPress={onUpgrade}
            startColor="#FF6B6B"
            endColor="#FF8E53"
        />
    </View>
);
```

### PlanCard

Displays a subscription plan with feature list and CTA:

```typescript
// From PlanCard.js component
const PlanCard = ({ plan, isPopular, isSelected, onSelect }) => (
    <TouchableOpacity 
        style={[
            styles.card, 
            isPopular && styles.popularCard,
            isSelected && styles.selectedCard
        ]}
        onPress={() => onSelect(plan.id)}
    >
        {isPopular && <Badge text="Most Popular" variant="gradient" />}
        <Text style={styles.planName}>{plan.name}</Text>
        <Text style={styles.price}>
            {plan.currency} {plan.final_price || plan.price}
        </Text>
        <Text style={styles.duration}>
            {plan.duration_days} days
        </Text>
        <View style={styles.featureList}>
            {plan.features.map(f => (
                <FeatureItem key={f} icon="check-circle" text={f} />
            ))}
        </View>
        {isSelected ? (
            <View style={styles.selectedBadge}>
                <Text style={styles.selectedText}>Current Plan</Text>
            </View>
        ) : (
            <GradientButton 
                title="Select Plan" 
                onPress={() => onSelect(plan.id)}
            />
        )}
    </TouchableOpacity>
);
```

### UpgradeModal

A modal that appears when a free user tries to access a premium feature:

```typescript
// In ChatRoom -- upgrade prompt for messaging limit
const [showUpgrade, setShowUpgrade] = useState(false);

return (
    <>
        <ChatInput onSend={handleSend} />
        <UpgradeModal 
            visible={showUpgrade}
            onClose={() => setShowUpgrade(false)}
            onUpgrade={goToUpgrade}
        />
    </>
);
```

## Premium Badge Display

Premium users have a badge shown on their profile and in matches lists:

```typescript
// In ProfileHeader or MatchCard
{isPremium && (
    <PremiumBadge 
        icon="crown" 
        text="Premium" 
        variant="gold"
    />
)}
```

## Active Subscription Card

```typescript
// From ActiveSubscriptionCard.js
const ActiveSubscriptionCard = ({ subscription }) => (
    <View style={styles.card}>
        <Text style={styles.planName}>{subscription.plan.name}</Text>
        <Text style={styles.status}>
            {subscription.is_active ? 'Active' : 'Expired'}
        </Text>
        <ProgressBar 
            progress={subscription.days_remaining / 365}
            label={`${subscription.days_remaining} days remaining`}
        />
        <Text style={styles.endDate}>
            Renews: {new Date(subscription.end_date).toLocaleDateString()}
        </Text>
        {subscription.auto_renew && (
            <Text style={styles.autoRenew}>Auto-renewal enabled</Text>
        )}
    </View>
);
```

## Integration Points

| Feature | Where Premium Is Checked | Behavior |
|---------|-------------------------|----------|
| Message sending | `ChatRoom.js` send handler | Shows upgrade modal if not premium |
| Profile photos | `ProfileDetailView.js` | Blurs photos with overlay CTA |
| Profile views (who viewed me) | `ProfileViews.js` screen | Shows upgrade prompt with mock data |
| Contact info visibility | `ProfileDetailLayout.js` | Hides contact details behind paywall |
| Advanced filters | `Filter.js` screen | Disables advanced filter options |
| Unlimited connections | Backend enforces | API returns 403 for non-premium |

## Lessons Learned

### 1. `isPremium` Must Be Synchronous

Using `isPremium` from context means the check is synchronous (instant). This is crucial for UI gating -- you don't want a loading state between tapping "Send" and seeing the upgrade modal.

### 2. SecureStore + Context Dual Source

Premium state is persisted to SecureStore because AsyncStorage could be cleared (e.g., on logout). SecureStore survives app uninstall/reinstall on iOS. However, the source of truth is always the API subscription endpoint -- SecureStore is only a cache for initial load speed.

### 3. Don't Gate on the Client Alone

Client-side gating is UX-only. All premium features must be enforced on the backend as well. The client gates for:
- **UX quality**: Show upgrade prompt instead of error toast
- **Instant feedback**: No loading state while checking premium status
- **Visual gating**: Blur content instead of showing a "Feature not available" message

The backend returns 403 for unauthorized premium feature access, which the `useActivityInf` factory already handles (skips retry on 403).

### 4. Upgrade Modal Should Not Block Navigation

The upgrade modal should be dismissable (user can continue browsing free features). Only the specific action should be blocked. For example, the user can still browse matches but cannot send an introductory message.

## Related Documents

- [Subscription Overview](./01-overview.md) -- Plan selection, payment flow, transaction history
- [Payment Gateway Integration](./02-payment-gateway-integration.md) -- PawaPay payment flow
- [Auth Context Deep Dive](../../03-state-management/03-auth-context-deep-dive.md) -- Premium state management
- [Screen Privacy Hook](../../08-hooks-and-patterns/05-screen-privacy-hook.md) -- Blur view for non-premium users
