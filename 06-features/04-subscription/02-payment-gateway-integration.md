# Payment Gateway Integration -- PawaPay & Transaction Handling

## Supported Gateways

The app integrates with **PawaPay** for mobile money payments across Africa. Flutterwave (card payments) is supported on the backend but has no direct SDK integration on the mobile side -- it's triggered via the backend API.

| Gateway | Type | Coverage | Integration |
|---------|------|----------|-------------|
| PawaPay | Mobile Money | DR Congo (+243), Cameroon (+237), Ghana (+233), Kenya (+254), Nigeria (+234), Tanzania (+255), Uganda (+256), Zambia (+260) | Client-side provider/currency selection, server initiates transaction |
| Flutterwave | Cards + Mobile Money | Broad African coverage | Backend-driven, client sends card details to backend which forwards to Flutterwave |

## PawaPay Integration

### Checkout Configuration

Before showing the payment form, the app fetches checkout configuration from the backend. This config specifies:
- Available mobile money **providers** (e.g., Airtel, Orange, M-Pesa, MTN)
- Each provider's **currencies** and **payable amounts**
- The user's **country** for default phone prefix

```typescript
// From usePawaPay.js -- fetching checkout config
const { data: config, isLoading: isLoadingConfig, error: configError } = useCheckoutConfig(planId, receiverId);

// Config shape:
interface CheckoutConfig {
    providers: Provider[];
    country: string;        // e.g., "COD"
}

interface Provider {
    provider_code: string;  // e.g., "AIRTEL", "ORANGE", "MPESA"
    provider_name: string;  // e.g., "Airtel Money"
    is_recommended: boolean;
    currencies: Currency[];
}

interface Currency {
    payable_currency: string;   // e.g., "CDF", "USD"
    payable_amount: number;     // e.g., 20000
    currency_symbol: string;    // e.g., "FC"
}
```

### Provider & Currency Selection

When config loads, the hook auto-selects the recommended provider:

```typescript
// From usePawaPay.js -- auto-select provider
useEffect(() => {
    if (config?.providers?.length > 0) {
        const recommended = config.providers.find(p => p.is_recommended) || config.providers[0];
        setSelectedProvider(recommended.provider_code);
        
        // Prefer local currency over USD
        const localCurr = recommended.currencies.find(c => c.payable_currency !== 'USD');
        setSelectedCurrency(localCurr?.payable_currency || recommended.currencies[0]?.payable_currency);
    }
}, [config]);
```

When the user switches providers, currencies update accordingly:

```typescript
const handleSelectProvider = useCallback((code) => {
    setSelectedProvider(code);
    const provider = config?.providers?.find(p => p.provider_code === code);
    if (provider) {
        const localCurr = provider.currencies.find(c => c.payable_currency !== 'USD');
        setSelectedCurrency(localCurr?.payable_currency || provider.currencies[0]?.payable_currency);
    }
}, [config]);
```

### Phone Number Autofill

The user's phone number is automatically extracted from their profile and pre-filled:

```typescript
useEffect(() => {
    if (!phoneNumber && user) {
        let userPhone = (user?.phone_number || user?.phone || '').replace('+', '');
        const cleanDial = countryCode.replace('+', '');
        if (cleanDial && userPhone.startsWith(cleanDial)) {
            userPhone = userPhone.slice(cleanDial.length);
        }
        setPhoneNumber(userPhone);
    }
}, [config, user, phoneNumber, countryCode]);
```

## Transaction Flow

```mermaid
sequenceDiagram
    participant U as User
    participant App as App (usePawaPay)
    participant API as Backend API
    participant PG as PawaPay Gateway

    Note over U,PG: 1. Pre-checkout
    App->>API: GET /payments/checkout-config/?plan_id=X
    API-->>App: Providers list with currencies

    Note over U,PG: 2. User Input
    U->>App: Select provider + enter phone
    App->>App: Auto-select recommended provider
    App->>App: Pre-fill user's phone number

    Note over U,PG: 3. Initiate Payment
    U->>App: Tap "Pay Now"
    App->>API: POST /subscriptions/subscribe/
    Note right of App: { plan_id, phone_number, provider, currency }
    API->>PG: Initiate mobile money charge
    PG-->>API: Transaction ID
    API-->>App: Transaction ID + status

    Note over U,PG: 4. Poll for Status
    App->>API: GET /payments/status/:txId/
    Note right of App: Polls every 1 second
    API-->>App: status: 'PENDING'
    App->>API: GET /payments/status/:txId/
    API-->>App: status: 'COMPLETED' | 'FAILED'

    alt Payment Successful
        App->>App: Invalidate subscription queries
        App->>App: hydrateProfile()
        App->>App: Navigate to PremiumSuccess
    else Payment Failed
        App->>App: Show error toast
        App->>App: Revert selected plan
    end
```

## Polling Strategy

The transaction status is polled using TanStack Query's `refetchInterval` with automatic backoff:

```typescript
// From useSubscriptionQueries.js -- transaction status polling
export const useTransactionStatus = (transactionId, enabled = false) => useQuery({
    queryKey: queryKeys.payment.status(transactionId),
    queryFn: () => subscriptionService.getTransactionStatus(transactionId).then(res => {
        return res.ok ? res.data?.data : null;
    }),
    enabled: !!transactionId && enabled,
    refetchInterval: (query) => {
        const status = query.state.data?.status;
        // Stop polling when we reach a terminal state
        return ['COMPLETED', 'SUCCESS', 'FAILED', 'REJECTED'].includes(status) ? false : 1000;
    },
});
```

### Polling Completion Handler

```typescript
// From usePawaPay.js -- handle poll data changes
useEffect(() => {
    if (!pollData) return;

    if (['COMPLETED', 'SUCCESS', 'ACCEPTED'].includes(pollData?.status)) {
        setIsPolling(false);
        queryClient.invalidateQueries({ queryKey: queryKeys.subscription.me() });
        hydrateProfile().catch(() => {});
        navigation.replace('PremiumSuccess', { receiverName });
    } else if (['FAILED', 'REJECTED'].includes(pollData?.status)) {
        setError(pollData.failure_message || t('checkout.failed_message'));
        // Revert selected plan
        const activePlanId = mySub?.plan?.id;
        if (activePlanId) setSubscriptionPlan(activePlanId);
        setIsPolling(false);
    } else {
        // Still pending -- after 10 polls, redirect to transaction detail
        if (nextCount >= 10) {
            setIsPolling(false);
            navigation.replace('TransactionDetail', { transactionId, isPending: true });
        }
    }
}, [pollData, navigation, queryClient, pollCount, transactionId]);
```

### Why TanStack Query refetchInterval Instead of setInterval?

| Factor | `setInterval` | `refetchInterval` |
|--------|---------------|-------------------|
| Cleanup on unmount | Manual | Automatic |
| Background pause | Manual | Automatic (TanStack pauses when app is backgrounded) |
| Error handling | Continues on errors | Retries with configured `retry` policy |
| Conditional polling | Manual check | Return `false` to stop |
| React lifecycle | Requires `useRef` + `useEffect` | Built into query lifecycle |

## Payment Validation

Before initiating payment, the hook validates:

1. **Phone number**: Must be at least 5 digits
2. **Provider**: Selected from available providers
3. **Currency**: Selected from provider's supported currencies
4. **Plan**: Valid plan ID

## Gift Subscription Flow

The same `usePawaPay` hook handles gift subscriptions when `receiverId` is provided:

```typescript
const mutation = receiverId ? giftMutation : subscribeMutation;
mutation.mutate(receiverId 
    ? { ...payload, receiver_id: receiverId } 
    : payload, 
    { onSuccess, onError }
);
```

The only difference is:
- Payload includes `receiver_id`
- Uses `giftMutation` instead of `subscribeMutation`
- Free plans are filtered out from the plan list
- PremiumSuccess screen shows receiver name

## Error Handling Matrix

| Error Scenario | User Experience | Recovery |
|---------------|-----------------|----------|
| Invalid phone number | Inline error below input | User corrects phone |
| Network timeout | Error toast | Retry payment |
| Provider unavailable | Config fetch fails | Retry or contact support |
| Payment declined | Server returns failure | Try different provider/card |
| Polling timeout (>10s) | Redirect to transaction detail | User checks transaction list manually |
| Backend validation error | Error toast with message | Show specific error from API |

## Transaction History

```typescript
// From TransactionHistory.js -- listing transactions
const { data: transactions = [], isLoading } = useTransactions();

// From TransactionDetail.js -- detail + receipt
const { data: transaction } = useTransactionDetail(transactionId);
const { isDownloading, downloadReceipt } = useTransactionReceipt(transaction);
```

The receipt download uses `expo-file-system` and `expo-sharing` to save and share the PDF:

```typescript
// Download flow
receiptUrl -> FileSystem.downloadAsync(headers: { Authorization }) -> Sharing.shareAsync(uri)
```

## Lessons Learned

### 1. Polling Must Handle Multiple Terminal States

Different payment gateways return different status values for success/failure. The polling handler checks for:
- Success: `'COMPLETED'`, `'SUCCESS'`, `'ACCEPTED'`
- Failure: `'FAILED'`, `'REJECTED'`, `'CANCELLED'`

Missing any of these would cause infinite polling or incorrect state transitions.

### 2. `isPolling` State Prevents Duplicate Polling

The `useTransactionStatus` query is only enabled when `isPolling` is true. This prevents polls from being active when:
- The component mounts without a pending transaction
- The user navigates away and comes back
- The payment screen is unmounted and remounted

### 3. Phone Number Normalization Is Tricky

User phone numbers from the profile may include country code, may not, may include leading `+` or `00`, may have spaces. The phone input always strips the country code from display and reconstructs it for the API payload.

## Related Documents

- [Subscription Overview](./01-overview.md) -- Plan selection, premium success animation, receipt download
- [Premium Features](./03-premium-features.md) -- Feature gating, plan cards, upgrade UI
- [API Client Architecture](../../04-api-services/01-api-client-architecture.md) -- AbortSignal integration, error handling
- [Auth Context Deep Dive](../../03-state-management/03-auth-context-deep-dive.md) -- Premium state in auth
