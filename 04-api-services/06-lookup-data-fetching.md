# Lookup Data Fetching

## Service Layer

The `lookupService` provides typed methods for each lookup endpoint:

```typescript
const lookupService = {
  getReligions: (signal) => apiClient.get(LOOKUP_ROUTES.religions, { signal }),
  getLanguages: (signal) => apiClient.get(LOOKUP_ROUTES.spokenLanguages, { signal }),
  getMaritalStatuses: (signal) => apiClient.get(LOOKUP_ROUTES.maritalStatuses, { signal }),
  getCountries: (signal) => apiClient.get(LOOKUP_ROUTES.countries, { signal }),
  getNationalities: (signal) => apiClient.get(LOOKUP_ROUTES.nationalities, { signal }),
  getEducationLevels: (signal) => apiClient.get(LOOKUP_ROUTES.educationLevels, { signal }),
  getIncomeRanges: (signal) => apiClient.get(LOOKUP_ROUTES.incomeRanges, { signal }),
  getEmploymentTypes: (signal) => apiClient.get(LOOKUP_ROUTES.employmentTypes, { signal }),
  getOccupations: (signal) => apiClient.get(LOOKUP_ROUTES.occupations, { signal }),
  getTribesEthnicities: (signal) => apiClient.get(LOOKUP_ROUTES.tribesEthnicities, { signal }),
  getHobbies: (signal) => apiClient.get(LOOKUP_ROUTES.hobbies, { signal }),

  // Dynamic lookups (depend on parent ID)
  getTraditions: (religionId, signal) => apiClient.get(LOOKUP_ROUTES.traditionsByReligion(religionId), { signal }),
  getStates: (countryId, signal) => apiClient.get(LOOKUP_ROUTES.statesByCountry(countryId), { signal }),
  getCities: (stateId, signal) => apiClient.get(LOOKUP_ROUTES.citiesByState(stateId), { signal }),
};
```

## API Routes

```typescript
const LOOKUP_ROUTES = {
  hobbies: '/lookups/hobbies/',
  countries: '/lookups/countries/',
  nationalities: '/lookups/nationalities/',
  religions: '/lookups/religions/',
  maritalStatuses: '/lookups/marital-statuses/',
  spokenLanguages: '/lookups/spoken-languages/',
  educationLevels: '/lookups/education-levels/',
  incomeRanges: '/lookups/income-ranges/',
  employmentTypes: '/lookups/employment-types/',
  occupations: '/lookups/occupations/',
  tribesEthnicities: '/lookups/tribes-ethnicities/',
  traditionsByReligion: (religionId) => `/lookups/traditions/?religion_id=${religionId}`,
  statesByCountry: (countryId) => `/lookups/states/?country_id=${countryId}`,
  citiesByState: (stateId) => `/lookups/cities/?state_id=${stateId}`,
};
```

## Usage in LookupContext

The `useLookup(key)` hook provides a single lookup value:

```typescript
const { data: religions } = useLookup('religions');
const { data: countries } = useLookup('countries');
```

While `useLookups()` provides all lookups at once with a flat object:

```typescript
const { countries, religions, languages, isGlobalLookupLoading } = useLookups();
```

## Cache Invalidation

Lookups never go stale (staleTime: Infinity). They are fetched once and cached forever. Explicit refresh is only needed if the server-side data changes.

## Related Documents

- [Lookup Cache Strategy](../03-state-management/05-lookup-cache-strategy.md)
- [API Client Architecture](./01-api-client-architecture.md)
