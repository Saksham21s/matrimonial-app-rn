# Routing Architecture -- React Navigation 7

## Navigation Tree

```mermaid
flowchart TD
    RN[RootNavigator] -->|isAuthenticated?| AN[AuthNavigator]
    RN -->|isAuthenticated & !onboardingRequired| MN[MainNavigator]

    AN --> Welcome
    AN --> Login
    AN --> Otp
    AN --> Register
    AN --> RegisterName
    AN --> PersonalDetails
    AN --> ReligionCommunity
    AN --> LocationDetails
    AN --> EducationProfession
    AN --> AboutYourself
    AN --> HobbiesInterest
    AN --> UploadPhoto
    AN --> RegistrationSuccess

    MN --> MT[MainTabs - TabNavigator]
    MN --> SubscriptionStack
    MN --> Notifications{fullScreenModal}

    MT --> MatchesTab[MatchesNavigator]
    MT --> ActivityTab[ActivityNavigator]
    MT --> MessagesTab[ChatNavigator]
    MT --> AccountTab[AccountNavigator]
```

## Navigator Structure

### RootNavigator

RootNavigator is the entry point (rendered inside ProviderComposer). It decides which top-level navigator to show based on auth state:

```typescript
const RootNavigator = () => {
  const { isAuthenticated, isLoading } = useAuth();
  const { onboardingRequired, isLoading: isUserLoading } = useUser();

  if (isLoading) return <Splash />;

  return (
    <NavigationContainer theme={DefaultTheme} linking={linking}>
      <Stack.Navigator screenOptions={{ headerShown: false }}>
        {isAuthenticated && !onboardingRequired ? (
          <Stack.Screen name="Main" component={MainNavigator} />
        ) : (
          <Stack.Screen name="Auth" component={AuthNavigator} />
        )}
      </Stack.Navigator>
    </NavigationContainer>
  );
};
```

### Key Decision: Single Root Stack

Using a single native stack at the root level means screen transitions (auth to main or vice versa) are handled by the OS-native stack animation. There is no conditional rendering of separate NavigationContainers, which would lose navigation state.

### AuthNavigator

The AuthNavigator handles both the pre-auth login/register flow AND the post-registration onboarding flow. This is because onboarding is part of the "unauthenticated" experience -- the user has an account but hasn't completed their profile.

```typescript
const AuthNavigator = () => {
  const { initialOnboardingRoute } = useUser();

  const initialRoute = useMemo(() => {
    if (onboardingRequired && initialOnboardingRoute) return initialOnboardingRoute;
    return 'Welcome';
  }, []);  // Computed once on mount for stability

  return (
    <Stack.Navigator initialRouteName={initialRoute}>
      <Stack.Screen name="Welcome" component={Welcome} />
      <Stack.Screen name="Login" component={Login} />
      <Stack.Screen name="Otp" component={Otp} />
      {/* Registration screens... */}
      {/* Onboarding screens: PersonalDetails, ReligionCommunity, etc. */}
    </Stack.Navigator>
  );
};
```

### MainNavigator

Post-authentication, MainNavigator wraps the TabNavigator and provides global modals (notifications) and feature stacks (subscription):

```typescript
const MainNavigator = () => {
  return (
    <Stack.Navigator>
      <Stack.Screen name="MainTabs" component={TabNavigator} />
      <Stack.Screen name="SubscriptionStack" component={SubscriptionNavigator} />
      <Stack.Screen name="Notifications" component={Notifications}
        options={{ presentation: 'fullScreenModal' }} />
    </Stack.Navigator>
  );
};
```

## Navigation Patterns

### 1. Global Modal Pattern

The Notifications screen is presented as a fullScreenModal from the main navigator. This allows it to slide over any tab without losing the tab context.

### 2. Feature-Specific Navigators

Each tab has its own navigator (MatchesNavigator, ChatNavigator, etc.) containing its own stack of screens. For example, ChatNavigator has:

```typescript
const ChatNavigator = () => {
  return (
    <Stack.Navigator>
      <Stack.Screen name="Messages" component={Messages} />
      <Stack.Screen name="ChatRoom" component={ChatRoom} />
      <Stack.Screen name="ProfileDetails" component={ProfileDetails} />
      <Stack.Screen name="ReportReason" component={ReportReason} />
    </Stack.Navigator>
  );
};
```

### 3. Cross-Tab Navigation

Navigating from one tab to a specific screen in another tab uses the parent navigator:

```typescript
navigation.navigate('MainTabs', {
  screen: 'MessagesTab',
  params: { screen: 'ChatRoom', params: { conversationId } }
});
```

Or navigate to the subscription stack (which lives one level above the tab navigator):

```typescript
navigation.navigate('SubscriptionNavigator', {
  screen: 'SubscriptionCheckout'
});
```

## Related Documents

- [Auth Navigator](./02-auth-navigator.md)
- [Main Navigator](./03-main-navigator.md)
- [Tab Navigator](./04-tab-navigator.md)
- [Deep Linking](./05-deep-linking.md)
- [Auth Flow](../05-authentication/01-auth-flow-overview.md)
