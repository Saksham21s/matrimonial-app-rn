# Registration Onboarding Flow

## Multi-Step Wizard Architecture

Registration is a 7-step wizard where each step is a standalone screen. Progress is tracked by the server's `profile_completion` API.

## Step Screens

| Step | Screen | Fields | Hook |
|------|--------|--------|------|
| 1 | PersonalDetails | DOB, gender, height, marital status | usePersonalDetails |
| 2 | ReligionCommunity | Religion, caste, sub-community, mother tongue | useReligionCommunity |
| 3 | LocationDetails | Country, state, city, residence | useLocationDetails |
| 4 | EducationProfession | Education, occupation, income, employed in | useEducationProfession |
| 5 | AboutYourself | Bio, lifestyle, interests description | useAboutYourself |
| 6 | HobbiesInterest | Hobbies and interests (multi-select chips) | useHobbiesInterest |
| 7 | UploadPhoto | Profile photos (up to 6, draggable grid) | useUploadPhoto |

## Registration State Management

All onboarding data is stored in TanStack Query under a custom key:

```typescript
const REGISTRATION_KEY = ['user', 'registrationDraft'];

// Merge new data with existing draft
const updateRegistrationBatch = useCallback((updates) => {
  queryClient.setQueryData(REGISTRATION_KEY, prev => ({
    ...prev,
    ...(typeof updates === 'function' ? updates(prev) : updates)
  }));
}, [queryClient]);
```

This means:
-   Data persists across screen navigations
-   Data survives app restarts (via query persistence)
-   Data is accessible from any onboarding screen

## Hook Pattern: usePersonalDetails

Each onboarding step has a dedicated hook with a consistent interface:

```typescript
const usePersonalDetails = (navigation) => {
  const { updateRegistrationBatch } = useUser();
  const [errors, setErrors] = useState({});
  const [isSaving, setIsSaving] = useState(false);

  const handleNext = useCallback(async () => {
    if (validate()) {
      setIsSaving(true);
      // Save to server
      const res = await userService.updatePersonalDetails(registration);
      if (res.ok) {
        navigation.navigate('ReligionCommunity');
      } else {
        setErrors(res.errors || {});
      }
      setIsSaving(false);
    }
  }, [registration, validate]);

  return { formState: registration, errors, isSaving, updateField, handleNext };
};
```

## Profile Completion API

The server tracks completion progress and returns pending steps:

```typescript
interface ProfileCompletion {
  completion_percentage: number;  // 0-100
  pending_steps: string[];        // e.g., ['personal_details', 'photos']
  completed_steps: string[];      // e.g., ['religion_community']
}
```

## Onboarding Completion

When all steps are complete, `completeOnboarding()` is called:

```typescript
const completeOnboarding = useCallback(() => {
  queryClient.setQueryData(ONBOARDING_STATUS_KEY, true);
  AsyncStorage.setItem('@matrimoon_onboarding_finished', 'true');
}, [queryClient]);
```

This allows the RootNavigator to transition to MainNavigator.

## RegistrationData Mapper

When the user has an existing profile, the response is mapped to the registration state format so the screens can pre-populate fields:

```typescript
const mapProfileResponseToRegistration = (profileData) => {
  return {
    first_name: profileData.first_name || '',
    last_name: profileData.last_name || '',
    date_of_birth: profileData.date_of_birth || '',
    gender: profileData.gender || '',
    // ... mapped for all fields
  };
};
```

## Related Documents

- [Auth Navigator](../02-navigation/02-auth-navigator.md)
- [Auth Flow Overview](./01-auth-flow-overview.md)
- [User Context](../03-state-management/02-context-providers.md)
