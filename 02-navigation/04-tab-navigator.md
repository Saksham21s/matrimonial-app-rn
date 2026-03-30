# TabNavigator -- Bottom Tab Navigation

## Why a Tab Navigator

Bottom tabs are the primary navigation pattern in the app. They give users quick access to the four most important sections: discovery (matches), engagement (activity), communication (messages), and self-management (account).

The tab navigator keeps these sections always accessible while each tab maintains its own navigation stack for sub-screens like profile details, chat room, and edit screens.

## Tab Configuration

```mermaid
flowchart TD
    subgraph TabNavigator["TabNavigator\n4 Bottom Tabs"]
        MT["MatchesTab\nDiscovery Feed\nIcon: search/heart"]
        AT["ActivityTab\nEngagement Feed\nIcon: bell/activity"]
        MsgT["MessagesTab\nChat & Messages\nIcon: chat/bubble"]
        AccT["AccountTab\nProfile & Settings\nIcon: person/gear"]
    end

    subgraph MatchesStack["MatchesNavigator"]
        M1["Matches\nMain feed"]
        M2["ProfileDetails\nFull profile"]
        M3["Filter\nSearch/filter"]
        M4["ActionSuccess\nConfirmation"]
        M5["ReportReason\nReport form"]
    end

    subgraph ActivityStack["ActivityNavigator"]
        A1["Activity\nTabbed feed"]
        A2["ProfileViews\nWho viewed me"]
        A3["Interest\nSent/received"]
        A4["Connections\nAccepted matches"]
        A5["BlockedProfiles\nBlocked users"]
    end

    subgraph ChatStack["ChatNavigator"]
        C1["Messages\nConversation list"]
        C2["ChatRoom\nMessage thread"]
        C3["ProfileDetails\nPartner profile"]
        C4["ReportReason\nReport user"]
    end

    subgraph AccountStack["AccountNavigator"]
        Ac1["MyAccount\nProfile menu"]
        Ac2["MyProfile\nView own profile"]
        Ac3["AccountSettings\nPreferences"]
        Ac4["EditPersonalDetails\nEdit form"]
        Ac5["EditPhotos\nPhoto management"]
        Ac6["EditHobbies\nHobby selection"]
        Ac7["...more\nEdit screens"]
    end

    MT --> MatchesStack
    AT --> ActivityStack
    MsgT --> ChatStack
    AccT --> AccountStack
```

## Tab Screens

Each tab has its own native stack navigator with feature-specific screens:

| Tab | Navigator | Key Screens | Purpose |
|-----|-----------|-------------|---------|
| MatchesTab | MatchesNavigator | Matches, ProfileDetails, Filter, ActionSuccess, ReportReason | Profile discovery and interaction |
| ActivityTab | ActivityNavigator | Activity, ProfileViews, Interest, Connections, Shortlisted, BlockedProfiles | User engagement history |
| MessagesTab | ChatNavigator | Messages, ChatRoom, ProfileDetails, ReportReason | Real-time communication |
| MyAccountTab | AccountNavigator | MyAccount, MyProfile, AccountSettings, Edit screens (10+) | Profile and settings management |

### MatchesNavigator

The most-used navigator. Handles profile browsing, detailed viewing, filtering, and post-action feedback:

```javascript
const MatchesNavigator = () => (
  <Stack.Navigator>
    <Stack.Screen name="Matches" component={Matches} />
    <Stack.Screen name="ProfileDetails" component={ProfileDetails} />
    <Stack.Screen name="Filter" component={Filter} />
    <Stack.Screen name="ActionSuccess" component={ActionSuccess} />
    <Stack.Screen name="ReportReason" component={ReportReason} />
  </Stack.Navigator>
);
```

### AccountNavigator

The largest navigator with 10+ edit screens for different profile sections:

```javascript
const AccountNavigator = () => (
  <Stack.Navigator>
    <Stack.Screen name="MyAccount" component={MyAccountMenu} />
    <Stack.Screen name="MyProfile" component={MyProfile} />
    <Stack.Screen name="AccountSettings" component={AccountSettings} />
    <Stack.Screen name="EditPersonalDetails" component={EditPersonalDetails} />
    <Stack.Screen name="EditReligion" component={EditReligion} />
    <Stack.Screen name="EditLocation" component={EditLocation} />
    <Stack.Screen name="EditEducation" component={EditEducation} />
    <Stack.Screen name="EditAbout" component={EditAbout} />
    <Stack.Screen name="EditPhotos" component={EditPhotos} />
    <Stack.Screen name="EditHobbies" component={EditHobbies} />
    <Stack.Screen name="EditPreferences" component={EditPreferences} />
  </Stack.Navigator>
);
```

## Shared Screens Across Tabs

Some screens are shared between navigators. For example, `ProfileDetails` appears in both MatchesNavigator and ChatNavigator. This is intentional -- each navigator has its own instance so the back button returns to the correct context:

- From Matches tab: ProfileDetails -> back to Matches feed
- From Messages tab: ProfileDetails -> back to ChatRoom

## Custom Tab Bar

The native tab bar is hidden using `tabBarStyle: { display: 'none' }`, allowing a fully custom tab bar component if needed. The current implementation relies on each tab having its own navigation UI (headers, back buttons).

## Navigation Between Tabs

Navigating to a specific screen in another tab requires the full nested path:

```javascript
// From Matches tab, navigate to ChatRoom in Messages tab
navigation.navigate('MainTabs', {
  screen: 'MessagesTab',
  params: {
    screen: 'ChatRoom',
    params: { conversationId: 123 }
  }
});
```

This syntax is verbose but explicit. It tells React Navigation exactly which navigator, tab, and screen to navigate to.

## Common Mistakes

1. **Sharing screen components across tabs without duplicating navigator entries** -- If ProfileDetails is only registered in MatchesNavigator, navigating to it from ChatNavigator will fail. Register commonly needed screens in each navigator that needs them.

2. **Deep tab nesting without stable IDs** -- When navigating with nested params, each level must specify `screen` and `params`. Omitting any level causes navigation to fail silently.

3. **Not hiding the tab bar on push screens** -- When pushing ProfileDetails from within a tab, the tab bar should usually be hidden. Use `tabBarStyle: { display: 'none' }` on push screens or handle it with the navigation options.

## Where To Go Next

- [Routing Architecture](./01-routing-architecture.md) -- Overall navigation design
- [Main Navigator](./03-main-navigator.md) -- How tabs integrate with the main stack
- [Deep Linking](./05-deep-linking.md) -- External URL to tab navigation
