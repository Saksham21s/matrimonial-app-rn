# Form Handling Hooks -- Managing User Input at Scale

## Why Form Handling Needs a Hook

Forms are everywhere in a social app: registration, profile editing, partner preferences, filters, reporting. Each form needs:
- Field-level state management
- Validation rules
- Error display (field-level and API-level)
- Loading states (saving indicator)
- Success/error feedback
- Navigation on success

Without a standardized hook, every form screen re-implements the same patterns with inconsistent behavior. The form handling hook provides:

- **Unified state** -- All form fields managed in one place
- **Standardized validation** -- Run before save, show errors per field
- **API error handling** -- Server validation errors mapped to fields
- **Loading states** -- Single isSaving flag for all submit buttons
- **Success flow** -- Toast, profile refresh, navigation

## The Form Hook Architecture

```mermaid
flowchart TD
    subgraph Hook["useProfileForm Hook"]
        State["formState\nuseUser().registration\n(live editable copy)"]
        Update["updateField(name, value)\nImmediate state update\n+ clear field error"]
        Validator["Validate Function\n(configurable per screen)\nReturns boolean"]
        Save["save(saveFn, successMessage)\n1. Validate\n2. Call API\n3. Handle errors\n4. Refresh + navigate"]
        Errors["errors / apiError\nField-level + API errors\nState management"]
    end

    subgraph Screen["Form Screen"]
        Inputs["Form Fields\nTextInput, Dropdown, Toggle"]
        Submit["Submit Button\nGradientButton\nDisabled when invalid"]
        Feedback["Validation Feedback\nRed borders + error text"]
        Toast["Success/Error Toast"]
    end

    subgraph Dependencies["External Dependencies"]
        UserContext["useUser\nProfile state provider"]
        Toast["useToast\nGlobal toast system"]
        i18n["useTranslation\nLocalized error messages"]
        Nav["navigation\nNavigate on success"]
    end

    Hook --> Screen
    Hook --> Dependencies
    Screen --> Submit
    Submit --> Hook
    Hook --> Feedback
```

## Core Hook Implementation

```javascript
const useProfileForm = (options = {}) => {
  const { onSaveSuccess, validate: customValidate } = options;
  const { registration, updateRegistrationBatch, hydrateProfile } = useUser();
  const { showToast } = useToast();
  const { t } = useTranslation(['common', 'accounts']);
  const navigation = useNavigation();

  const [isSaving, setIsSaving] = useState(false);
  const [errors, setErrors] = useState({});
  const [apiError, setApiError] = useState('');

  // Update a single field and clear its error
  const updateField = useCallback((name, value) => {
    updateRegistrationBatch({ [name]: value });
    if (errors[name]) {
      setErrors(prev => ({ ...prev, [name]: '' }));
    }
    if (apiError) setApiError('');
  }, [updateRegistrationBatch, errors, apiError]);

  // Save: validate, call API, handle response
  const save = useCallback(async (saveFn, successMessage) => {
    // Step 1: Client-side validation
    if (customValidate && !customValidate(registration)) {
      return { ok: false, validationError: true };
    }

    setIsSaving(true);
    setApiError('');

    try {
      const res = await saveFn(registration);
      
      if (res.ok) {
        // Step 3: Refresh profile with new data
        await hydrateProfile();
        
        // Step 4: Show success toast
        showToast(successMessage || 'Saved successfully', 'success');
        
        // Step 5: Navigate or run callback
        if (onSaveSuccess) {
          onSaveSuccess(res);
        } else {
          navigation.goBack();
        }
        
        return { ok: true };
      } else {
        // API returned an error (validation, server error)
        setApiError(res.message || 'Something went wrong');
        return { ok: false, message: res.message };
      }
    } catch (err) {
      setApiError('Technical error occurred');
      return { ok: false, message: err.message };
    } finally {
      setIsSaving(false);
    }
  }, [registration, customValidate, hydrateProfile, showToast, t, onSaveSuccess, navigation]);

  return {
    formState: registration,   // Current form values
    updateField,               // Update a field
    save,                      // Validate + save
    isSaving,                  // Loading state
    errors, setErrors,          // Field-level errors
    apiError, setApiError,     // API-level error
  };
};
```

## The Save Flow

```mermaid
flowchart TD
    User["User taps Save"] --> Validate{"Client validation\npasses?"}
    
    Validate -->|"No"| FieldErrors["Show field-level errors\nPrevent API call"]
    Validate -->|"Yes"| SetSaving["setIsSaving(true)\nShow spinner on button"]
    
    SetSaving --> ApiCall["Call saveFn(registration)\ne.g. userService.updatePersonalDetails(data)"]
    
    ApiCall --> Success{"API returns\nsuccess?"}
    
    Success -->|"Yes"| Refresh["hydrateProfile()\n(refresh user data)"]
    Refresh --> Toast["showToast('Saved!', 'success')"]
    Toast --> Navigate["navigation.goBack()\nor onSaveSuccess()"]
    
    Success -->|"No"| ApiError["setApiError(apiMessage)\nShow error in UI"]
    ApiError --> EnableButton["setIsSaving(false)"]
    
    ApiCall -->|"Network error"| CatchError["setApiError('Technical error')\nShow error toast"]
    CatchError --> EnableButton
```

## Validation Strategy

### Client-Side Validation

Runs before the API call to prevent unnecessary requests:

```javascript
// Per-screen validation configuration
const validatePersonalDetails = (form) => {
  const errors = {};
  if (!form.first_name?.trim()) errors.first_name = 'First name is required';
  if (!form.last_name?.trim()) errors.last_name = 'Last name is required';
  if (form.age < 18) errors.age = 'Must be 18 or older';
  return Object.keys(errors).length === 0; // true = valid
};

// Usage in screen
const { save, errors } = useProfileForm({
  validate: validatePersonalDetails,
});
```

### API Error Handling

Server-side validation errors are displayed alongside field errors:

```javascript
// API returns field-level errors like:
{
  "first_name": ["This field is required."],
  "email": ["Enter a valid email address."]
}

// The hook maps them to the errors state:
setErrors({ first_name: 'This field is required.' });
```

## Usage in a Screen

```javascript
const EditPersonalDetails = () => {
  const { formState, updateField, save, isSaving, apiError } = useProfileForm({
    validate: (form) => form.first_name?.length > 0 && form.age >= 18,
  });

  const handleSave = () => {
    save(
      (data) => userService.updatePersonalDetails(data),
      'Personal details updated!'
    );
  };

  return (
    <ScreenContainer scroll>
      <Input
        label="First Name"
        value={formState.first_name}
        onChangeText={(v) => updateField('first_name', v)}
        error={errors.first_name}
      />
      {/* More fields... */}
      
      {apiError ? <ErrorText>{apiError}</ErrorText> : null}
      
      <StickyFooter>
        <GradientButton
          title="Save"
          onPress={handleSave}
          loading={isSaving}
        />
      </StickyFooter>
    </ScreenContainer>
  );
};
```

## Form Hook Variations

| Form Type | Validation | API Method | Success Behavior |
|-----------|-----------|------------|-----------------|
| Edit Personal Details | Required fields, age | PATCH /profile/ | Go back + toast |
| Edit Preferences | No validation needed | POST 4 endpoints | Invalidate + toast |
| Registration Step | Multi-step, each step validates | POST /register/step/ | Go to next step |
| Report Profile | Reason required | POST /report/ | Go to success screen |
| Filter Apply | No validation needed | Local state only | Dismiss + refetch |

## Common Mistakes

1. **Form state stored in the wrong place** -- If form state is in React Context, changes reflect globally before the user confirms. Keep form editing in local state until save.

2. **Not clearing API error on field change** -- If the user changes a field after an API error, the error should clear. Otherwise the user fixes one thing but still sees the old error.

3. **No debounce on save** -- If the user taps Save multiple times before the first request completes, multiple API calls fire. Disable the button during saving.

4. **Forgetting to refresh profile after save** -- After saving profile changes, the app should refresh the user profile from the API. Otherwise the edit screen shows stale data.

## Where To Go Next

- [Custom Hooks Overview](./01-custom-hooks-overview.md) -- General hook philosophy
- [Profile Interaction Engine](./04-profile-interaction-engine.md) -- Mutation patterns for interactions
- [Registration Onboarding Flow](../05-authentication/05-registration-onboarding-flow.md) -- Multi-step form orchestration
