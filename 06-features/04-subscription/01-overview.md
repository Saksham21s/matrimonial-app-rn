# Subscription System -- Plans, Payments & Premium Gating

## Why This Feature Exists

The subscription system is the app's monetization engine. It manages:

- **Plan display** -- Feature comparison with multiple tiers (Free, Premium, Gold)
- **Payment processing** -- Two gateways (PawaPay for mobile money in Africa, Flutterwave for cards)
- **Premium gating** -- Feature restrictions across the entire app based on subscription status
- **Gifting** -- Purchase a subscription for another user (sending interest)
- **Transaction history** -- Past payments with receipt download

The system is designed with a clean separation of concerns:
- `useSubscription` handles plan selection and feature display
- `usePawaPay` encapsulates all payment gateway logic
- `subscriptionService` abstracts API calls
- Auth context holds the `isPremium` boolean for instant UI gating

## Architecture

```mermaid
flowchart TD
    subgraph Screens["Screens"]
        UA["UnlimitedAccess
        Plan listing with feature grid"]
        SC["SubscriptionCheckout
        Mobile money provider selection"]
        TH["TransactionHistory
        Past transaction list"]
        TD["TransactionDetail
        Single transaction + receipt"]
        PS["PremiumSuccess
        Celebration with fade-in animation"]
    end

    subgraph Hooks["Hooks"]
        useSub["useSubscription
        Plan display + selection logic"]
        useSubQ["useSubscriptionQueries
        8 query/mutation hooks"]
        usePP["usePawaPay
        Payment lifecycle (polling)"]
        usePS["usePremiumSuccess
        Fade + scale animation"]
        useTR["useTransactionReceipt
        PDF download + share"]
    end

    subgraph Services["Services"]
        subService["subscriptionService
        8 API call wrappers"]
    end

    subgraph External["External"]
        PP["PawaPay
        Mobile Money"]
        FW["Flutterwave
        Cards + Mobile Money"]
    end

    subgraph State["State"]
        Auth["AuthContext
        isPremium boolean"]
        User["UserContext
        subscriptionPlan (selected)"]
        SecureStore["SecureStore
        IS_PREMIUM key"]
    end

    UA --> useSub
    SC --> useSub
    SC --> usePP
    PS --> usePS
    TH --> useSubQ
    TD --> useTR

    useSub --> useSubQ
    usePP --> useSubQ
    useSubQ --> subService
    usePP --> PP
    subService --> Auth
    subService --> SecureStore
    Auth -->|isPremium| UA
    Auth -->|isPremium| SC
```

## Screens

| Screen | Route | Purpose | Key Hook |
|--------|-------|---------|----------|
| UnlimitedAccess | `UnlimitedAccess` | Plan listing with feature comparison grid | `useSubscription` |
| SubscriptionCheckout | `SubscriptionCheckout` | Mobile money provider + phone input | `usePawaPay` |
| PremiumSuccess | `PremiumSuccess` | Post-purchase celebration with fade/spring | `usePremiumSuccess` |
| TransactionHistory | `TransactionHistory` | Past transaction list with status badges | `useTransaction` |
| TransactionDetail | `TransactionDetail` | Single transaction + receipt download | `useTransactionReceipt` |

## Data Models

```typescript
interface Plan {
    id: string;
    name: string;              // "Basic", "Premium", "Gold"
    code: string;              // "free", "premium_1m", "premium_3m", "premium_6m"
    price: number;
    final_price?: number;      // Discounted price
    currency: string;
    duration_days: number;
    duration_months?: number;
    features: string[];
    is_popular: boolean;
}

interface ActiveSubscription {
    id: string;
    plan: Plan;
    start_date: string;
    end_date: string;
    is_active: boolean;
    is_premium: boolean;
    status: 'ACTIVE' | 'CANCELLED' | 'EXPIRED';
    auto_renew: boolean;
    days_remaining: number;
    upcoming_subscription?: { plan: Plan };
}

interface Transaction {
    id: string;
    transaction_id: string;
    plan_name: string;
    amount: number;
    currency: string;
    status: 'completed' | 'pending' | 'failed' | 'REFUNDED';
    gateway: 'pawaPay' | 'flutterwave';
    provider: string;
    created_at: string;
    receipt_url?: string;
}
```

## Subscription Hooks

### useSubscription (Plan Selection Logic)

The main orchestrator handles plan display, selection, and upgrade navigation:

```typescript
// From useSubscription.js -- plan selection logic
const useSubscription = (navigation, route) => {
    const { subscriptionPlan, setSubscriptionPlan } = useUser();
    const { receiverId, receiverName } = route?.params || {};
    
    const { data: plans = [], isLoading: isPlansLoading } = useSubscriptionPlans();
    const { data: mySub, isLoading: isSubLoading } = useMySubscription();
    
    const currentPlanId = mySub?.plan?.id;
    const isLoading = isPlansLoading || isSubLoading;
    
    // Auto-select the current plan or a default on mount
    useEffect(() => {
        if (currentPlanId && !subscriptionPlan) {
            setSubscriptionPlan(currentPlanId);
        } else if (!subscriptionPlan && plans.length > 0) {
            const freePlan = plans.find(p => p.code === 'free');
            if (freePlan) setSubscriptionPlan(freePlan.id);
        }
    }, [currentPlanId, subscriptionPlan, setSubscriptionPlan, plans]);

    // Compute feature list and CTA state based on selected plan
    const appHeaderInfo = useMemo(() => {
        const selectedPlanObj = plans.find(p => p.id === selectedPlan);
        const currentPlanObj = plans.find(p => p.id === currentPlanId) || plans.find(p => p.code === 'free');
        
        const isCurrentSelected = selectedPlan === currentPlanId;
        const isActiveSelected = selectedPlan === mySub?.plan?.id && mySub?.status === 'ACTIVE';
        
        let ctaLabel = 'Upgrade Now';
        let showCtaButton = true;
        
        // Hide CTA if this plan is already selected/active
        if (isCurrentSelected || isActiveSelected) showCtaButton = false;
        
        // Hide CTA if selected plan costs less than current (downgrade not allowed)
        if (selectedPlanObj && currentPlanObj) {
            const selectedPrice = parseFloat(selectedPlanObj.final_price || 0);
            const currentPrice = parseFloat(currentPlanObj.final_price || 0);
            if (selectedPrice <= currentPrice) showCtaButton = false;
        }

        return { title, subtitle, activeFeatures, ctaLabel, showCtaButton };
    }, [plans, selectedPlan, currentPlanId, mySub]);

    const handleUpgrade = () => {
        const plan = plans.find(p => p.id === selectedPlan);
        if (!plan || plan.code === 'free') {
            showToast('Please select a premium plan', 'error');
            return;
        }
        navigation.navigate('SubscriptionCheckout', { planId: plan.id, planName: plan.name, price: plan.final_price });
    };

    return { selectedPlan, handleSelectPlan, handleUpgrade, plans, isLoading, ...appHeaderInfo };
};
```

### useSubscriptionQueries (8 Query/Mutation Hooks)

```typescript
// From useSubscriptionQueries.js -- all query hooks
export const useSubscriptionPlans = () => useQuery({
    queryKey: queryKeys.subscription.plans(),
    queryFn: () => subscriptionService.getSubscriptionPlans().then(res => res.ok ? res.data?.data : []),
    staleTime: 3600000, // Plans rarely change, cache for 1 hour
});

export const useMySubscription = () => useQuery({
    queryKey: queryKeys.subscription.me(),
    queryFn: () => subscriptionService.getMySubscription().then(res => res.ok ? res.data?.data : null),
    staleTime: 0,      // Always fresh (premium state changes immediately)
    gcTime: 0,         // Don't cache (cleared immediately on unmount)
});

export const useCheckoutConfig = (planId, receiverId) => useQuery({
    queryKey: queryKeys.payment.checkoutConfig(planId, receiverId),
    queryFn: () => subscriptionService.getCheckoutConfig(planId, receiverId).then(res => res.ok ? res.data?.data : null),
    enabled: !!planId,
    staleTime: 600000, // 10 min (config is static per plan)
});

export const useTransactionStatus = (transactionId, enabled) => useQuery({
    queryKey: queryKeys.payment.status(transactionId),
    queryFn: () => subscriptionService.getTransactionStatus(transactionId),
    enabled: !!transactionId && enabled,
    refetchInterval: (query) => {
        const status = query.state.data?.status;
        // Poll every 1 second until terminal status
        return ['COMPLETED', 'SUCCESS', 'FAILED', 'REJECTED'].includes(status) ? false : 1000;
    },
});
```

### usePawaPay (Payment Lifecycle)

The most complex hook. Handles provider selection, phone input, transaction submission, and polling:

```typescript
// From usePawaPay.js -- payment lifecycle
export const usePawaPay = (planId, receiverId, navigation, receiverName) => {
    const { showToast } = useToast();
    const { data: config, isLoading: isLoadingConfig } = useCheckoutConfig(planId, receiverId);
    
    const [selectedProvider, setSelectedProvider] = useState(null);
    const [selectedCurrency, setSelectedCurrency] = useState(null);
    const [countryCode, setCountryCode] = useState('+243');
    const [phoneNumber, setPhoneNumber] = useState('');
    const [transactionId, setTransactionId] = useState(null);
    const [isPolling, setIsPolling] = useState(false);
    
    // Auto-select recommended provider on config load
    useEffect(() => {
        if (config?.providers?.length > 0) {
            const recommended = config.providers.find(p => p.is_recommended) || config.providers[0];
            setSelectedProvider(recommended.provider_code);
            setSelectedCurrency(recommended.currencies[0]?.payable_currency);
        }
    }, [config]);
    
    // Handle Pay Now button press
    const handlePayNow = useCallback(() => {
        if (!phoneNumber || phoneNumber.length < 5) {
            setError(t('checkout.errors.phone_invalid'));
            return;
        }
        
        const payload = {
            plan_id: planId,
            phone_number: `${countryCode.replace('+', '')}${phoneNumber}`,
            provider: selectedProvider,
            currency: selectedCurrency || 'CDF',
        };
        
        const mutation = receiverId ? giftMutation : subscribeMutation;
        mutation.mutate(receiverId ? { ...payload, receiver_id: receiverId } : payload, {
            onSuccess: (res) => {
                if (!res?.ok) {
                    showToast(res?.message || 'Subscription failed', 'error');
                    return;
                }
                const txId = res?.data?.data?.payment?.transaction_id || res?.data?.data?.transaction_id;
                if (txId) {
                    setTransactionId(txId);
                    setIsPolling(true); // Start polling for status
                }
            },
            onError: (err) => showToast(err?.message || 'An error occurred', 'error'),
        });
    }, [config, phoneNumber, countryCode, selectedProvider, selectedCurrency, planId, receiverId]);
    
    // Poll transaction status (automatic via useTransactionStatus refetchInterval)
    useEffect(() => {
        if (!pollData) return;
        if (['COMPLETED', 'SUCCESS', 'ACCEPTED'].includes(pollData?.status)) {
            setIsPolling(false);
            queryClient.invalidateQueries({ queryKey: queryKeys.subscription.me() });
            hydrateProfile().catch(() => {});
            navigation.replace('PremiumSuccess', { receiverName });
        } else if (['FAILED', 'REJECTED'].includes(pollData?.status)) {
            setError(pollData.failure_message || 'Payment failed');
            setIsPolling(false);
        }
    }, [pollData, navigation, pollCount]);
    
    return {
        isLoadingConfig, isSubmitting: subscribeMutation.isPending || giftMutation.isPending,
        isPolling, providers: config?.providers || [], selectedProvider, selectedCurrency,
        phoneNumber, error, displayPrice, handleSelectProvider, handlePayNow, stopPolling
    };
};
```

### usePremiumSuccess (Celebration Animation)

```typescript
// From usePremiumSuccess.js -- animated entry
export const usePremiumSuccess = () => {
    const fadeAnim = useRef(new Animated.Value(0)).current;
    const scaleAnim = useRef(new Animated.Value(0.8)).current;

    useEffect(() => {
        Animated.parallel([
            Animated.timing(fadeAnim, { toValue: 1, duration: 800, useNativeDriver: true }),
            Animated.spring(scaleAnim, { toValue: 1, friction: 6, tension: 40, useNativeDriver: true })
        ]).start();
    }, []);

    return { fadeAnim, scaleAnim };
};
```

### useTransactionReceipt (PDF Download)

```typescript
// From useTransactionReceipt.js -- receipt download + share
export const useTransactionReceipt = (transaction) => {
    const [isDownloading, setIsDownloading] = useState(false);

    const downloadReceipt = useCallback(() => {
        if (!transaction) return;
        const txId = transaction.id || transaction.transaction_id;
        const receiptUrl = `${config.api.baseUrl}${PAYMENT_ROUTES.receipt(txId)}`;
        
        setIsDownloading(true);
        secureStorageService.getItem(STORAGE_KEYS.ACCESS_TOKEN)
            .then(res => FileSystem.downloadAsync(receiptUrl, fileUri, {
                headers: { 'Authorization': `Bearer ${res.data}` }
            }))
            .then(({ uri }) => {
                setIsDownloading(false);
                showToast('Receipt downloaded', 'success', {
                    secondaryText: 'Open',
                    onSecondaryAction: () => Sharing.shareAsync(uri),
                });
            })
            .catch(() => { setIsDownloading(false); showToast('Download failed', 'error'); });
    }, [transaction]);

    return { isDownloading, downloadReceipt };
};
```

## Polling Transaction Status

The transaction status poller uses TanStack Query's `refetchInterval` instead of `setInterval`. This is more robust because:

1. **Automatic cleanup** -- No need to clear interval manually on unmount
2. **Conditional polling** -- Returns `false` to stop when terminal status is reached
3. **Background management** -- TanStack Query pauses polling when app is in background
4. **Error handling** -- Polling continues on network errors (retries)

```typescript
refetchInterval: (query) => {
    const status = query.state.data?.status;
    return ['COMPLETED', 'SUCCESS', 'FAILED', 'REJECTED'].includes(status) ? false : 1000;
}
```

## Plan Comparison Logic

The `useSubscription` hook computes CTA visibility with careful edge case handling:

```
┌─────────────────────────────────────────────────────────┐
│                    Plan Comparison Logic                 │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Is this a gift? → Always show CTA                │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Is this the FREE plan? → Show CTA only if no     │   │
│  │ active subscription exists                       │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Is this plan already selected? → Hide CTA        │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Is this plan cheaper than current? → Hide CTA   │   │
│  │ (downgrades not allowed mid-cycle)               │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Otherwise → Show CTA "Upgrade Now"              │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

## Lessons Learned

### 1. Premium State Must Update Instantly

When a payment completes, the user should see premium features immediately. But the WebSocket polling has a 1-second interval, and the API call adds latency.

**Solution**: Three-tier state update:
1. **Immediate (optimistic)**: On payment `onSuccess`, set `isPremium` in AuthContext
2. **Confirmed (polling)**: When `pollData.status === 'COMPLETED'`, hydrate profile and invalidate queries
3. **Persistent (SecureStore)**: AuthContext syncs premium state to SecureStore on each change

### 2. Plan Selection Auto-Recovery on Payment Failure

If a payment fails and the user selected a higher plan, the selected plan should revert to the actual active plan. Otherwise, the UI shows a misleading "Upgrade" button for a plan the user tried but failed to purchase:

```typescript
// Revert selected plan on failure
const activePlanId = mySub?.plan?.id;
if (activePlanId) {
    setSubscriptionPlan(activePlanId);
} else {
    const freePlan = plans.find(p => p.code === 'free');
    if (freePlan) setSubscriptionPlan(freePlan.id);
}
```

### 3. Upgrade Alerts for Same-Tier Plans

When a user with an active 3-month plan selects a 6-month plan, they should be informed that the existing subscription will be upgraded (not replaced). The `usePawaPay` hook shows a toast for this:

```typescript
if ((currentDur === 3 && newDur === 6) || (currentCode.includes('3') && newCode.includes('6'))) {
    showToast(t('checkout.upgrade_activation_note'), 'success', { title: 'Active Plan' });
}
```

### 4. Gift Flow Skips Free Plan

When `receiverId` is present (gifting flow), free plans are filtered out of the plan list:

```typescript
plans: receiverId ? plans.filter(p => p.code !== 'free') : plans
```

The checkout also uses `giftMutation` instead of `subscribeMutation` when `receiverId` is set.

## Where To Go Next

- [Payment Gateway Integration](./02-payment-gateway-integration.md) -- PawaPay provider selection, transaction flow, polling
- [Premium Features](./03-premium-features.md) -- Feature gating, plan cards, upgrade UI components
- [Auth Context Deep Dive](../../03-state-management/03-auth-context-deep-dive.md) -- How `isPremium` flows through the app
