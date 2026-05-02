# Partner Preferences System -- Filter, Save & Dynamic Lookups

## Why This Feature Exists

Partner preferences define what a user is looking for in a match. They serve two critical purposes:

1. **Mode A/B gating** -- In Mode A, users MUST set their preferences before viewing matches. Once all 4 sections are saved, they transition to Mode B (browsing).
2. **API filtering** -- Saved preferences are sent to the backend as filter parameters. The matches API returns only profiles matching these preferences.
3. **Local UX filtering** -- Dynamic dropdowns (state, city, tradition) are filtered based on previously selected values (selecting a country limits states).

The preferences system is complex because it involves:
- **4 parallel API endpoints** for save (basic, religion, location, education)
- **Dynamic cascade queries** (states → cities based on country)
- **Dual state management** (context for live editing + TanStack Query cache)
- **Lookup integration** (countries, religions, etc. from global lookup context)

## Architecture

```mermaid
flowchart TD
    subgraph Context["PartnerPreferencesContext"]
        PrefsQuery["useQuery: GET /partner-preferences/
        Maps API response to local state"]
        SaveMutation["useMutation: POST 4 endpoints
        Promise.all parallel save"]
        LocalState["useState: prefs object
        Editable local copy"]
        Expanded["useState: expandedSections
        Accordion UI state"]
        Filters["useMatchFilters
        Mode A/B + filter query"]
    end

    subgraph Hooks["Feature Hooks"]
        usePrefs["usePartnerPreferences
        Facade over context"]
        useQueries["usePartnerPreferenceQueries
        Dynamic cascade lookups"]
        useSelectOption["useSelectOption
        Selection screen logic"]
    end

    subgraph Utils["Utils"]
        mappers["partnerMappers.js
        API ↔ Local state conversion"]
        format["formatters.js
        Height conversion"]
    end

    subgraph Lookups["Lookups"]
        LookupContext["useLookups
        Global lookup cache"]
        LookupAPI["lookupService
        Countries, religions, etc."]
    end

    Context --> mappers
    Context --> Filters
    usePrefs --> Context
    usePrefs --> LookupContext
    useQueries --> LookupContext
    useQueries --> LookupAPI
    useSelectOption --> Context
    useSelectOption --> LookupContext
    mappers --> format
```

## State Shape

The preferences object is a flat dictionary of fields:

```typescript
interface PartnerPreferences {
    // Basic
    ageRange: { low: number; high: number };           // 18-45
    heightRange: { low: string; high: string };         // "4.1"-"7.0" (feet)
    weightRange: { low: number; high: number };         // 40-150 (kg)
    maritalStatus: string[];                            // Multi-select IDs
    
    // Religion & Community
    religion: string[];                                  // Multi-select IDs
    tradition: string[];
    tribe: string[];
    language: string[];
    
    // Location
    country: string[];
    state: string[];
    city: string[];
    
    // Education & Profession
    qualification: string[];
    employment: string[];
    occupation: string[];
    income: string;                                      // Single-select ID
}
```

## PartnerPreferencesContext

The context manages both the fetched preferences and the editable local copy:

```typescript
// From PartnerPreferencesContext.js -- core provider
export const PartnerPreferencesProvider = ({ children }) => {
    const { isAuthenticated } = useAuth();
    const { hydrateProfile } = useUser();
    const queryClient = useQueryClient();
    const { modeASatisfied, setModeASatisfied } = useMatchFilters();

    // Local editable state (separate from query cache)
    const [prefs, setPrefsState] = React.useState(initial);
    const setPrefs = useCallback((updater) => {
        setPrefsState(prev => {
            const current = prev || initial;
            return typeof updater === 'function' ? updater(current) : updater;
        });
    }, []);

    // Query: fetch from API
    const prefsQuery = useQuery({
        queryKey: PREFS_QUERY_KEY,
        queryFn: async () => {
            const res = await apiClient.get(PARTNER_PREF_ROUTES.base);
            if (!res.ok) throw new Error(res.message);
            const rawData = res.data.data;
            seedLookupCache(rawData); // Cache raw data for select options
            return mapPartnerResponseToState(res.data.data);
        },
        enabled: !!isAuthenticated,
        staleTime: 5 * 60 * 1000,
    });

    // Save mutation: 4 parallel API calls
    const saveMutation = useMutation({
        mutationFn: (currentPrefs) => {
            return Promise.all([
                apiClient.post(PARTNER_PREF_ROUTES.basic, mapPartnerBasicToApi(currentPrefs)),
                apiClient.post(PARTNER_PREF_ROUTES.religion, mapPartnerReligionToApi(currentPrefs)),
                apiClient.post(PARTNER_PREF_ROUTES.location, mapPartnerLocationToApi(currentPrefs)),
                apiClient.post(PARTNER_PREF_ROUTES.education, mapPartnerEducationToApi(currentPrefs))
            ]).then(results => {
                const error = results.find(res => !res.ok);
                if (error) throw new Error(error.message);
                return { ok: true };
            });
        },
        onSuccess: () => {
            queryClient.invalidateQueries({ queryKey: PREFS_QUERY_KEY });
            hydrateProfile();       // Refresh user profile with new prefs
            setModeASatisfied(true); // Transition from Mode A to Mode B
        }
    });

    // Expandable sections state (for accordion UI)
    const [expandedSections, setExpandedSections] = React.useState({
        ageRange: false,
        heightRange: false,
        maritalStatus: false,
        community: true,     // Default expanded
        more: false
    });

    const value = useMemo(() => ({
        preferences: prefs || initial,
        updatePreference: (f, v) => setPrefs(p => ({ ...p, [f]: typeof v === 'function' ? v(p[f]) : v })),
        savePreferences: () => saveMutation.mutateAsync(prefs || initial),
        isInitialLoading: prefsQuery.isLoading || !prefsQuery.data,
        isSaving: saveMutation.isPending,
        modeASatisfied, setModeASatisfied,
        matchesFilterQuery, setMatchesFilterQuery,
        expandedSections, toggleSection,
        fetchPartnerPreferences,
    }), [prefs, prefsQuery.isLoading, saveMutation.isPending, modeASatisfied, expandedSections]);
    
    return <PartnerPreferencesContext.Provider value={value}>{children}</PartnerPreferencesContext.Provider>;
};
```

## Data Mappers

The `partnerMappers.js` utility handles bidirectional conversion between API and local state:

### API → Local State

```typescript
// From partnerMappers.js -- API response to local state
export const mapPartnerResponseToState = (data) => {
    const root = (data && data.data && !data.basic_details) ? data.data : data;
    const b = root.basic_details || {};
    const r = root.religion_community || {};
    const l = root.location_details || {};
    const e = root.education_profession || {};

    return {
        state: {
            ageRange: { low: Number(b.age_min) || 18, high: Number(b.age_max) || 45 },
            heightRange: { low: cmToFeet(b.height_min_cm) || "4.1", high: cmToFeet(b.height_max_cm) || "7.0" },
            weightRange: { low: Number(b.weight_min_kg) || 40, high: Number(b.weight_max_kg) || 150 },
            maritalStatus: extractIds(b.marital_status),
            religion: extractIds(r.religion),
            tradition: extractIds(r.tradition),
            tribe: extractIds(r.tribe_ethnicity),
            language: extractIds(r.spoken_language),
            country: extractIds(l.country_of_residence),
            state: extractIds(l.province_of_residence),
            city: extractIds(l.city_of_residence),
            qualification: extractIds(e.highest_education_level),
            employment: extractIds(e.employment_type),
            occupation: extractIds(e.occupation),
            income: e.income_range?.id || 'Any',
        },
        labels: {} // Label cache for display
    };
};
```

### Local State → API (4 endpoints)

```typescript
// From partnerMappers.js -- local state to API payloads
export const mapPartnerBasicToApi = (s) => ({
    age_min: s.ageRange?.low || 18,
    age_max: s.ageRange?.high || 45,
    height_min_cm: feetToCm(s.heightRange?.low || "4.1"),
    height_max_cm: feetToCm(s.heightRange?.high || "7.0"),
    weight_min_kg: s.weightRange?.low || 40,
    weight_max_kg: s.weightRange?.high || 150,
    marital_status_ids: getIds(s.maritalStatus),
});

export const mapPartnerReligionToApi = (s) => ({
    religion_ids: getIds(s.religion),
    tradition_ids: getIds(s.tradition),
    tribe_ethnicity_ids: getIds(s.tribe),
    spoken_language_ids: getIds(s.language),
});

export const mapPartnerLocationToApi = (s) => ({
    country_of_residence_ids: getIds(s.country),
    province_of_residence_ids: getIds(s.state),
    city_of_residence_ids: getIds(s.city),
});

export const mapPartnerEducationToApi = (s) => ({
    highest_education_level_ids: getIds(s.qualification),
    employment_type_ids: getIds(s.employment),
    occupation_ids: getIds(s.occupation),
    income_range_id: s.income !== 'Any' ? s.income : null,
});
```

## Dynamic Cascade Lookups

The `usePartnerPreferenceQueries` hook fetches dependent data based on selected values:

```mermaid
flowchart LR
    subgraph UserSelections["User Selections"]
        Country["Country: Congo"]
        State["State: Kinshasa"]
        Religion["Religion: Christian"]
    end
    
    subgraph APIQueries["Cascade Queries (staleTime: Infinity)"]
        States["GET /states/?country=COD"]
        Cities["GET /cities/?state=Kinshasa"]
        Trads["GET /traditions/?religion=Christian"]
    end
    
    Country --> States
    State --> Cities
    Religion --> Trads
    
    subgraph Result["Merged Lookups"]
        Options["Provinces, Cities, Traditions
        Deduplicated by ID"]
    end
    
    States --> Options
    Cities --> Options
    Trads --> Options
```

```typescript
// From usePartnerPreferenceQueries.js -- waterfall queries
export const usePartnerPreferenceQueries = (preferences) => {
    const selRelIds = useMemo(() => 
        (preferences.religion || []).filter(id => id !== 'Any'), [preferences.religion]);
    const selCountIds = useMemo(() => 
        (preferences.country || []).filter(id => id !== 'Any'), [preferences.country]);
    const selStateIds = useMemo(() => 
        (preferences.state || []).filter(id => id !== 'Any'), [preferences.state]);

    // Fetch ALL states for each selected country
    const stateResults = useQueries({
        queries: selCountIds.map(id => ({
            queryKey: ['lookup', 'states', id],
            queryFn: () => fetchLookup(lookupService.getStates, id),
            staleTime: Infinity, // Cache forever (static data)
        })),
    });

    // Fetch ALL cities for each selected state
    const cityResults = useQueries({
        queries: selStateIds.map(id => ({
            queryKey: ['lookup', 'cities', id],
            queryFn: () => fetchLookup(lookupService.getCities, id),
            staleTime: Infinity,
        })),
    });

    // Merge + deduplicate
    const filteredData = useMemo(() => ({
        provinces: wrap([...new Map(
            stateResults.flatMap(r => r.data || []).map(s => [s.id, s])
        ).values()]),
        cities: wrap([...new Map(
            cityResults.flatMap(r => r.data || []).map(c => [c.id, c])
        ).values()]),
        traditions: wrap([...new Map(
            tradResults.flatMap(r => r.data || []).map(t => [t.id, t])
        ).values()]),
        countries: wrap(lookups.countries),
        religions: wrap(lookups.religions),
        // ... more lookups
    }), [stateResults, cityResults, tradResults, lookups]);

    return { lookups: filteredData, isLoading, locationLoading: { traditions, states, cities } };
};
```

## Selection Screen (SelectOption)

The `useSelectOption` hook powers the option selection screen. It resolves options from 3 sources:

```typescript
// From useSelectOption.js -- option resolution
const options = useMemo(() => {
    // 1. Pre-filtered options passed from handleSelectOption
    if (passedOptions) return passedOptions.map(i => ({ label, value: i.id, id: i.id, ...i }));
    
    // 2. From cached partner-preference raw data (no API call)
    if (lookupKey === 'provinces') {
        return rawData?.location_details?.province_of_residence?.map(i => ({ ... }));
    }
    if (lookupKey === 'cities') {
        return rawData?.location_details?.city_of_residence?.map(i => ({ ... }));
    }
    if (lookupKey === 'traditions') {
        return rawData?.religion_community?.tradition?.map(i => ({ ... }));
    }
    
    // 3. From LookupContext global cache
    return (lookups[lookupKey] || []).map(i => ({ ... }));
}, [passedOptions, lookupKey, lookups, rawData]);
```

## Filter Integration

The `useMatchFilters` hook connects partner preferences to the matches feed:

```typescript
// From useMatchFilters.js
export const useMatchFilters = () => {
    const [modeASatisfied, setModeASatisfied] = useState(false);
    const [matchesFilterQuery, setMatchesFilterQuery] = useState('');
    const [refreshTrigger, setRefreshTrigger] = useState(0);

    return { modeASatisfied, setModeASatisfied, matchesFilterQuery, setMatchesFilterQuery, refreshTrigger };
};
```

When preferences are saved, `setModeASatisfied(true)` is called in `onSuccess`. This triggers:
1. The matches feed to switch from Mode A (setup banner) to Mode B (profile grid)
2. The filter query string to be sent with match API requests
3. The refresh trigger to increment, causing a re-fetch

## Lessons Learned

### 1. Separate Local State from Query Cache

The initial implementation used `prefsQuery.data` directly as the editable state. This caused:
- **Save on every change**: React re-renders triggered refetches
- **Dirty state tracking**: Hard to tell if user made changes
- **Accidental overwrites**: Background refetches overwrote user edits

**Solution**: Store preferences in `useState` (`prefs`). The query data is only used to initialize the local state. The user edits the local copy, and only calls `savePreferences` (mutation) to persist.

### 2. Parallel Save Is Idempotent

Saving 4 parallel API calls means one could succeed while another fails. The `Promise.all` pattern rejects on the first error, but the successful endpoints have already written data. The user's retry re-saves ALL 4 sections, but since each is idempotent (overwrites the same fields), this is safe.

### 3. Dynamic Lookups Use `staleTime: Infinity`

Countries, religions, and other static lookup data rarely change. Setting `staleTime: Infinity` means each lookup is fetched once per session and never re-fetched. This is safe because:
- Lookup data is managed by admin panel (changes are rare)
- If a new option is added, the user would need to restart the app to see it
- This is an acceptable trade-off for performance

### 4. The "Any" Selection Logic

The preferences system uses `'Any'` as a special sentinel value. Multi-select fields use a complex toggle:

```typescript
const toggleMaritalStatus = useCallback((s) => {
    updatePreference('maritalStatus', (prev) => {
        if (String(s) === 'Any') return ['Any']; // Selecting Any clears others
        const cur = (prev || []).filter(i => i !== 'Any');
        return cur.includes(s) 
            ? (cur.filter(i => i !== s).length ? cur.filter(i => i !== s) : ['Any'])
            : [...cur, s];
    });
}, [updatePreference]);
```

Key rules:
- Selecting `'Any'` clears all other selections
- Deselecting the last item returns to `['Any']`
- When `'Any'` is present, all other items are ignored by the API

### 5. `fetchPartnerPreferences` vs `refetch`

The context exposes `fetchPartnerPreferences` (uses `queryClient.fetchQuery` with `staleTime: 0`) instead of just calling `refetch()`. This is because `fetchQuery`:
- Forces a fresh API call regardless of cache state
- Returns the promise for the caller to await
- Can be used to sync preferences across screens after save

## Related Documents

- [Matching Modes](../01-matches-feed/05-matching-modes.md) -- Mode A/B transition on preference save
- [Lookup Cache Strategy](../../03-state-management/05-lookup-cache-strategy.md) -- Global lookup caching
- [Profile Data Utils](../../utils/profileDataUtils.md) -- Normalization of profile state
- [Custom Hooks Overview](../../08-hooks-and-patterns/01-custom-hooks-overview.md) -- Composable hook pattern
- [WebSocket Service](../../04-api-services/04-websocket-service.md) -- Real-time notification on preference save
