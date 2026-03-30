# Deep Linking -- Navigating from Outside the App

## Why Deep Linking Matters

Deep linking allows external sources to navigate the user directly to a specific screen inside the app. In a social discovery app, deep links come from:

- **Push notifications** -- Tap a notification and go directly to the relevant screen
- **Email links** -- Password reset, email verification, promotional campaigns
- **SMS links** -- Invitations, verification links
- **Web-to-app** -- Links from the website or social media that open the app

Without deep linking, every external click would open the app's home screen, forcing the user to manually navigate. With deep linking, a tap on "You have a new message from Priya" opens the Chat Room directly.

## Deep Linking Flow

```mermaid
flowchart TD
    subgraph Sources["Deep Link Sources"]
        Notif["Push Notification\nTapped by user"]
        Email["Email Link\nPassword reset"]
        SMS["SMS Link\nApp invitation"]
        Web["Web Browser\nOpen in app"]
    end

    subgraph Resolution["Link Resolution"]
        OS["Operating System\nMatches URL scheme\nOpens app"]
        RN["React Navigation\nParses linking config\nExtracts route + params"]
    end

    subgraph Navigation["Navigation Result"]
        AuthCheck{"User is\nauthenticated?"}
        GoToScreen["Navigate to\nTarget screen"]
        GoToAuth["Navigate to\nLogin first"]
    end

    Sources --> OS
    OS --> RN
    RN --> AuthCheck
    AuthCheck -->|"Yes"| GoToScreen
    AuthCheck -->|"No"| GoToAuth
```

## Linking Configuration

The linking configuration maps URL patterns to screens:

```javascript
const prefix = 'myapp://';  // Custom URL scheme registered with the OS

const linking = {
  prefixes: [prefix],
  config: {
    screens: {
      // When not authenticated
      Auth: {
        screens: {
          Login: 'login',
          Register: 'register',
        },
      },
      // When authenticated
      Main: {
        screens: {
          MainTabs: {
            screens: {
              MatchesTab: {
                screens: {
                  Matches: 'matches',
                  ProfileDetails: 'profile/:profileId',
                  Filter: 'filter',
                },
              },
              MessagesTab: {
                screens: {
                  Messages: 'messages',
                  ChatRoom: 'chat/:conversationId',
                },
              },
              ActivityTab: {
                screens: {
                  Activity: 'activity',
                },
              },
              AccountTab: {
                screens: {
                  MyAccount: 'account',
                  AccountSettings: 'settings',
                },
              },
            },
          },
          // Screens above tabs
          SubscriptionStack: {
            screens: {
              UnlimitedAccess: 'premium',
            },
          },
        },
      },
    },
  },
};
```

## URL Examples

| URL | Target Screen | Use Case |
|-----|--------------|----------|
| `myapp://matches` | Matches feed | General app open |
| `myapp://profile/abc-123` | Profile Details (id: abc-123) | Notification: someone viewed your profile |
| `myapp://chat/456` | Chat Room (conversation: 456) | Notification: new message |
| `myapp://premium` | Subscription Plans | Promotion: limited time offer |
| `myapp://settings` | Account Settings | Email: account verification |
| `myapp://login` | Login screen | Email: session expired |

## Handling URL Parameters

URL path parameters are automatically extracted by React Navigation:

```javascript
// URL: myapp://profile/abc-123
// The screen receives:
route.params = { profileId: 'abc-123' }

// URL: myapp://chat/456
// The screen receives:
route.params = { conversationId: '456' }
```

## Push Notification Deep Links

When a push notification is tapped, the app extracts navigation data from the notification payload:

```javascript
// FCM notification data payload
{
  "type": "new_message",
  "conversation_id": "456",
  "sender_name": "Priya",
  // The app maps this to a deep link URL
}

// Mapping function
const getDeepLinkFromNotification = (data) => {
  switch (data.type) {
    case 'new_message':
      return `myapp://chat/${data.conversation_id}`;
    case 'profile_view':
      return `myapp://profile/${data.profile_id}`;
    case 'interest_received':
      return `myapp://activity`;
    case 'payment_success':
      return `myapp://premium`;
    default:
      return `myapp://matches`;
  }
};
```

## Cold Start vs Warm Start

Deep linking behaves differently based on app state:

| App State | Behavior | Implementation |
|-----------|----------|----------------|
| **Cold Start** (app not running) | OS opens app with the URL. App boots, navigation container mounts, React Navigation parses the URL and navigates | `getInitialURL()` in NavigationContainer |
| **Warm Start** (app running, backgrounded) | OS brings app to foreground. React Navigation intercepts the URL and navigates | `linking.subscribe()` listener |
| **Already Open** (app in foreground) | React Navigation handles the URL immediately | Automatic via linking config |

```javascript
// NavigationContainer handles both cases
<NavigationContainer
  linking={linking}
  onReady={() => {
    // Deep links will be handled automatically
  }}
>
  {/* ... */}
</NavigationContainer>
```

## Common Mistakes

1. **Not handling unauthenticated deep links** -- If a deep link targets a screen that requires auth, the app should redirect to login and then continue to the target. Without this, authenticated routes silently fail.

2. **Deep links that do not match any screen** -- If the URL does not match any screen pattern, React Navigation shows an error. Always provide a fallback route (like `matches`).

3. **Not testing cold start deep links** -- Warm start links are easy to test (app is already open). Cold start links require killing the app and opening from a notification or link. Many developers forget to test this path.

4. **URL scheme collisions** -- Common schemes like `app://` or `myapp://` can collide with other apps. Use a unique scheme that is unlikely to conflict.

## Where To Go Next

- [Routing Architecture](./01-routing-architecture.md) -- Overall navigation structure
- [FCM Integration](../06-features/05-notifications/01-fcm-integration.md) -- How push notifications trigger deep links
- [Auth Flow](../05-authentication/01-auth-flow-overview.md) -- How auth state interacts with deep linking
