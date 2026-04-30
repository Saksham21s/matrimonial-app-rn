# Firebase Cloud Messaging (FCM) Integration

## Why This Exists

Push notifications are essential for user engagement. They deliver:
- **New matches** -- "Someone liked your profile!"
- **Messages** -- "You have a new message from Priya"
- **Interest updates** -- "Your interest was accepted!"
- **Reminders** -- "Complete your profile to get more matches"

The FCM integration handles the complete lifecycle: registration, permission requests, token management, message handling, and cleanup on logout.

## Service Architecture

The `fcmService` object provides a clean API over `@react-native-firebase/messaging` with graceful fallback to `expo-notifications` when Firebase is not available:

```typescript
// From fcmService.js -- compatible with both Firebase and Expo
const isFirebaseSupported = !!NativeModules.RNFBAppModule;
const getMessaging = () => {
    if (!isFirebaseSupported) return null;
    try { return require('@react-native-firebase/messaging').default; }
    catch { return null; }
};
```

## Token Lifecycle

```mermaid
flowchart TD
    Start["App Launch"] --> Register["registerAppWithFCM()
    iOS: Register for remote notifications"]
    Register --> Permission["requestPermission()
    Android 13+: POST_NOTIFICATIONS permission
    iOS: requestPermission from FCM SDK
    Fallback: expo-notifications"]
    Permission -->|Granted| GetToken["getFCMToken()
    Firebase → expo-notifications fallback"]
    Permission -->|Denied| Stop["Stop setup"]
    GetToken --> Sync["syncTokenWithBackend()
    POST /auth/push-device-tokens/"]
    Sync --> Listen["onTokenRefresh()
    Listen for token rotation"]
    Listen -->|Token Changed| Sync
    
    Logout["Logout"] --> DeleteToken["deleteToken()
    1. DELETE /auth/push-device-tokens/
    2. Firebase deleteToken()
    Cleanup on server + device"]
```

### 1. registerAppWithFCM

```typescript
// From fcmService.js
registerAppWithFCM: () => {
    const messaging = getMessaging();
    if (!messaging) return Promise.resolve();
    // iOS only: Register for remote messages via APNs
    if (Platform.OS === 'ios') return messaging().registerDeviceForRemoteMessages();
    return Promise.resolve();
}
```

### 2. requestPermission

Handles three permission paths based on platform and available SDKs:

```typescript
// From fcmService.js
requestPermission: () => {
    // Step 1: Android 13+ notification permission
    const requestAndroid13Permission = () => {
        if (Platform.OS === 'android' && Platform.Version >= 33) {
            return PermissionsAndroid.request('android.permission.POST_NOTIFICATIONS')
                .then(status => status === PermissionsAndroid.RESULTS.GRANTED);
        }
        return Promise.resolve(true); // Pre-Android 13: no runtime permission needed
    };

    // Step 2: Firebase Messaging permission (iOS)
    const requestFirebasePermission = (messaging) => {
        if (!messaging) return Promise.resolve(false);
        return messaging().requestPermission().then(status => {
            return status === messaging.AuthorizationStatus.AUTHORIZED 
                || status === messaging.AuthorizationStatus.PROVISIONAL;
        });
    };

    // Step 3: Expo Notifications fallback (cross-platform)
    const requestExpoPermission = () => {
        const Notifications = require('expo-notifications');
        return Notifications.getPermissionsAsync()
            .then(res => res.status === 'granted' 
                ? true 
                : Notifications.requestPermissionsAsync().then(r => r.status === 'granted')
            );
    };

    return requestAndroid13Permission()
        .then(androidGranted => {
            if (!androidGranted) return false;
            const messaging = getMessaging();
            return messaging 
                ? requestFirebasePermission(messaging).then(granted => granted ? true : requestExpoPermission())
                : requestExpoPermission();
        });
};
```

### 3. getFCMToken

```typescript
// From fcmService.js
getFCMToken: () => {
    const messaging = getMessaging();
    
    // Try Firebase first
    if (messaging) {
        return messaging().getToken()
            .then(token => token || getExpoToken());
    }
    
    // Fallback to expo-notifications
    return getExpoToken();
}

const getExpoToken = () => {
    const Notifications = require('expo-notifications');
    return Notifications.getDevicePushTokenAsync()
        .then(res => res.data)
        .catch(() => Notifications.getExpoPushTokenAsync().then(res => res.data))
        .catch(() => null);
};
```

### 4. syncTokenWithBackend

```typescript
// From fcmService.js
syncTokenWithBackend: () => {
    return fcmService.getFCMToken().then(token => {
        if (!token) return false;
        return apiClient.post(AUTH_ROUTES.pushDeviceTokens, {
            token,
            platform: Platform.OS,
            device_id: Device.modelName || 'device',
            app_version: Constants.expoConfig?.version || '1.0.0',
        }).then(res => res.ok).catch(() => false);
    });
};
```

### 5. deleteToken (On Logout)

```typescript
// From fcmService.js -- cleanup on logout
deleteToken: () => {
    return fcmService.getFCMToken().then(token => {
        // 1. Delete from backend
        if (token) {
            return apiClient.delete(AUTH_ROUTES.pushDeviceTokens, { 
                body: JSON.stringify({ token }) 
            }).catch(() => {});
        }
    }).then(() => {
        // 2. Delete from Firebase
        const messaging = getMessaging();
        return messaging ? messaging().deleteToken().catch(() => {}) : Promise.resolve();
    });
};
```

## App.js Setup

The notification setup is called once on app launch in `App.js`:

```typescript
// From App.js -- notification setup
useEffect(() => {
    fcmService.registerAppWithFCM()
        .then(() => fcmService.requestPermission())
        .then(hasPermission => {
            if (!hasPermission) return;

            // Handle notification that launched the app (killed state)
            fcmService.getInitialNotification(invalidateNotifs);

            // Handle notification that opened app from background
            unsubOpen = fcmService.onNotificationOpenedApp(invalidateNotifs);

            // Handle foreground messages
            unsubMsg = fcmService.onMessageReceived(remoteMessage => {
                invalidateNotifs();
                
                // Foreground notifications must be shown manually
                Notifs.scheduleNotificationAsync({
                    content: {
                        title: remoteMessage.data?.title || 'Matrimoon',
                        body: remoteMessage.data?.body || '',
                        data: remoteMessage.data,
                        sound: 'default',
                    },
                    trigger: null, // Show immediately
                });
            });

            // Auto-sync on token rotation
            unsubTokenRefresh = fcmService.onTokenRefresh(() => {
                fcmService.syncTokenWithBackend();
            });
        });
}, []);
```

## Foreground Notifications

FCM does not display notifications when the app is in the foreground (by design). The app uses `expo-notifications` to schedule an immediate local notification as a workaround:

```typescript
const showForegroundNotif = (remoteMessage) => {
    const title = remoteMessage.data?.title 
        || remoteMessage.notification?.title 
        || 'Matrimoon';
    const body = remoteMessage.data?.body 
        || remoteMessage.data?.message 
        || remoteMessage.notification?.body 
        || '';

    Notifs.scheduleNotificationAsync({
        content: { 
            title, 
            body, 
            data: remoteMessage.data, 
            sound: 'default',
            channelId: 'default',
        },
        trigger: null, // Immediate
    });
};
```

## Listeners Cleanup

All listeners are cleaned up when the component unmounts:

```typescript
// Returns unsubscribe functions
unsubMsg = fcmService.onMessageReceived(callback);    // Returns () => void
unsubOpen = fcmService.onNotificationOpenedApp(callback); // Returns () => void
unsubTokenRefresh = fcmService.onTokenRefresh(callback);  // Returns () => void

// Cleanup in useEffect return:
return () => {
    unsubMsg?.();
    unsubOpen?.();
    unsubTokenRefresh?.();
};
```

## Platform Differences

| Feature | Android | iOS |
|---------|---------|-----|
| Notification permission | Runtime (Android 13+) | System dialog via FCM SDK |
| Token rotation | Automatic (Google Play Services) | Automatic (APNs) |
| Foreground display | Manual via expo-notifications | Manual via expo-notifications |
| Background handling | System tray automatically | System notification center automatically |
| Data-only messages | Handled by `onMessage` (background) | Handled by `onMessage` (background) |

## Lessons Learned

### 1. Firebase SDK Availability Is Not Guaranteed

Some builds may not include `@react-native-firebase/messaging` (e.g., Expo Go, development builds). The service gracefully falls back to `expo-notifications`:

```typescript
const isFirebaseSupported = !!NativeModules.RNFBAppModule;
```

This check must happen at runtime, not at import time, because the native module may not be linked in all build configurations.

### 2. Token Sync on Reconnect

When a user logs in on a new device, the old device's token becomes stale. The `syncTokenWithBackend` call on each app launch ensures the backend always has the latest token. The `onTokenRefresh` handler covers token rotation (e.g., when the OS reassigns a token).

### 3. Foreground Notifications Need Special Handling

The most common user complaint is "I didn't see the notification." On both platforms, FCM silently delivers messages to the app in the foreground without displaying them. The app must explicitly schedule a local notification for each foreground message.

### 4. `getInitialNotification` Must Be Called Early

`getInitialNotification` checks if the app was opened by tapping a notification while in the killed state. This must be called before any navigation setup to allow deep linking to the correct screen. The callback invalidates notification queries to refresh the badge count.

## Related Documents

- [Notification Sync](./02-notification-sync.md) -- Real-time notification sync via WebSocket
- [NotificationContext](../../03-state-management/02-context-providers.md) -- Unread count and mark-as-read logic
- [Deep Linking](../../02-navigation/05-deep-linking.md) -- Handling notification tap navigation
- [FCM Service](../../04-api-services/04-websocket-service.md) -- Integration with WebSocket for real-time sync
