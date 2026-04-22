# Matching Modes -- Mode A / Mode B System

## Why This Exists

The matching modes system solves a user psychology problem: when users first join a social discovery app, they want to see matches immediately. But without setting partner preferences (age range, religion, location, etc.), the matches shown are generic and often irrelevant.

Mode A forces users to set preferences before seeing matches. Mode B shows matches immediately without preferences. The app starts in Mode A for new users and only switches to Mode B once preferences are set.

This design is inspired by dating apps that show a "setup your preferences" screen before the main feed, but implemented as a server-side toggle so the behavior can be changed without app updates.

## How Mode Detection Works

The mode is determined by the FIRST page of the matches feed API response:

```typescript
const firstPage = profilesQ.data?.pages?.[0]
  || { items: [], total: 0, mode: 'B', checklist: [] };

const modeFromApi = firstPage.mode;   // 'A' or 'B'
const checklist = firstPage.checklist; // e.g., ['basic-details', 'religion-community']
```

The mode can be overridden locally:

```typescript
// If user has already satisfied Mode A requirements, treat as Mode B
const mode = (modeASatisfied || modeFromApi === 'B' || profilesQ.isLoading)
  ? 'B'
  : modeFromApi;
```

### Mode States

| State | Meaning | User Experience |
|-------|---------|-----------------|
| `modeASatisfied = true` | User saved preferences | Works as Mode B (show matches) |
| `modeFromApi === 'B'` | Server says Mode B | Show matches normally |
| `modeFromApi === 'A'` | Server says Mode A | Show setup banner, no matches |

## Preference Fulfillment Flow

When the user is in Mode A:

```mermaid
flowchart TD
    Start["User Opens Matches"] --> Check{"Mode = A or B?"}

    Check -->|"A (no preferences set)"| Banner["Show Setup Preferences Banner\n<small>With checklist of required sections</small>"]
    Banner --> Click["User taps 'Setup Preferences'"]
    Click --> Navigate["Navigate to Partner Preferences Screen"]

    Navigate --> Fill["User fills preferences\n<small>Age range, religion, location, etc.</small>"]
    Fill --> Save["Save 4 preference sections\n<small>POST to 4 API endpoints</small>"]
    Save --> Success["Show Success Modal"]
    Success --> Refetch["Wait 1 second\n<small>For modal animation</small>"]
    Refetch --> RefetchAPI["Refetch Matches Feed"]
    RefetchAPI --> ModeB["Now Mode B\n<small>Matches appear</small>"]

    Check -->|"B (preferences set)"| ShowMatches["Show Matches Feed\n<small>Normal infinite scroll</small>"]
```

## The Checklist System

The API returns a checklist of preference sections that still need to be filled:

```typescript
checklist = firstPage.checklist;
// Example: ['basic-details', 'religion-community', 'location-details', 'education-profession']
```

These correspond to the four preference API endpoints:

| Checklist Item | API Endpoint | UI Section |
|---------------|-------------|------------|
| `basic-details` | `POST /partner-preference/basic-details/` | Age range, height, marital status |
| `religion-community` | `POST /partner-preference/religion-community/` | Religion, tradition, tribe, language |
| `location-details` | `POST /partner-preference/location-details/` | Country, state, city |
| `education-profession` | `POST /partner-preference/education-profession/` | Education, employment, income |

## Integration with Partner Preferences

The mode logic is tightly coupled with the [Partner Preferences System](../06-partner-preferences/01-preferences-system.md):

```typescript
const useMatchFilters = () => {
  const [modeASatisfied, setModeASatisfied] = useState(false);
  const [matchesFilterQuery, setMatchesFilterQuery] = useState('');
  const [refreshTrigger, setRefreshTrigger] = useState(0);

  return {
    modeASatisfied,
    setModeASatisfied,
    matchesFilterQuery,
    setMatchesFilterQuery,
    refreshTrigger,
  };
};
```

When preferences are saved successfully:

```typescript
// In PartnerPreferencesProvider
const saveMutation = useMutation({
  mutationFn: saveAllPreferences,
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: PREFS_QUERY_KEY });
    hydrateProfile();
    setModeASatisfied(true);  // Switch to Mode B
  }
});
```

The `refreshTrigger` is incremented, which `useMatchesLifecycle` picks up to show the success modal and refetch the feed.

## Lessons Learned

1.  **The 1-second delay for success modal is critical**: Without it, the modal flashes on screen and disappears before users can read it. The refetch must wait for the modal animation to complete.
2.  **Mode override during loading**: When `profilesQ.isLoading` is true, the mode defaults to 'B' to prevent showing the setup banner during the initial loading state. Without this, the banner flashes before disappearing.
3.  **Checklist can be empty even in Mode A**: If the API returns mode 'A' but an empty checklist, something is wrong on the server side. The fallback should show all four sections in this case.
4.  **Mode persistence across sessions**: Mode preference (`modeASatisfied`) is NOT stored in AsyncStorage. It's re-evaluated on each app launch based on the API response. This ensures the mode always reflects the server state.

## Where To Go Next

-   [Partner Preferences System](../06-partner-preferences/01-preferences-system.md) -- The preferences that feed into mode logic
-   [Matches Feed Overview](./01-overview.md) -- The discovery engine
-   [Profile Interactions](./03-profile-interactions.md) -- What happens when users interact with matches
-   [Lookup Cache Strategy](../../03-state-management/05-lookup-cache-strategy.md) -- How reference data is loaded
