# Action Notification Pattern -- Standardized User Feedback

## Why Action Feedback Needs a Pattern

Every time a user performs an action in the app -- send interest, save profile, block user, upload photo -- they need feedback. The feedback loop is always the same:

1. User taps the button
2. Show loading state (button spinner)
3. API call executes
4. Show success or error
5. Navigate or update UI

Without a standardized pattern, each developer handles this differently:
- Some show toasts, some show modals, some do nothing
- Some handle errors, some let them silently fail
- Some disable the button, some let double-tap happen
- Some navigate on success, some expect the screen to handle it

The action notification hook standardizes this entire flow.

## The Pattern

```mermaid
flowchart TD
    subgraph UserFlow["User Action Flow"]
        Start["User taps action"]
        Start --> Loading["Show loading state\nButton spinner, disable"]
        Loading --> Api["API call executes\n(fetch, mutation, etc.)"]
        Api --> Result{"API response"}
        Result -->|"Success"| Success["showToast('Success!', 'success')\n+ onSuccess callback"]
        Result -->|"Error"| Error["showToast(errorMessage, 'error')\n+ onError callback"]
        Success --> Finally["Hide loading state\nEnable button"]
        Error --> Finally
    end

    subgraph Hook["useActionNotify Hook"]
        Execute["execute(promise, options)"]
        SetLoading["setIsLoading(true)"]
        ClearLoading["setIsLoading(false)"]
    end

    UserFlow --> Hook
```

## The Hook

```javascript
const useActionNotify = () => {
  const { t } = useTranslation(['common']);
  const { showToast } = useToast();
  const [isLoading, setIsLoading] = useState(false);

  const execute = useCallback(async (actionPromise, options = {}) => {
    const {
      successMessage = 'Action completed successfully',
      successTitle = null,
      errorMessage = 'Something went wrong',
      onSuccess = null,
      onError = null,
    } = options;

    setIsLoading(true);

    try {
      const response = await actionPromise;

      if (response?.ok) {
        // Success path
        showToast(successMessage, 'success', { title: successTitle });
        if (onSuccess) onSuccess(response);
        return response;
      }

      // API returned error (non-ok response)
      showToast(response?.message || errorMessage, 'error');
      if (onError) onError(response);
      return response;

    } catch (err) {
      // Network or unexpected error
      showToast(err?.message || errorMessage, 'error');
      if (onError) onError(err);
      return { ok: false, message: err.message };
    } finally {
      setIsLoading(false);
    }
  }, [showToast, t]);

  return { execute, isLoading };
};
```

## Usage Patterns

### Basic Action

```javascript
const MyScreen = () => {
  const { execute, isLoading } = useActionNotify();

  const handleSave = useCallback(async () => {
    await execute(
      userService.updateProfile(data),
      {
        successMessage: 'Profile updated!',
        errorMessage: 'Failed to update profile',
      }
    );
  }, [data]);
};
```

### Action with Navigation on Success

```javascript
const handleSendInterest = useCallback(async (profileId) => {
  await execute(
    matchesService.sendInterest(profileId),
    {
      successMessage: 'Interest sent!',
      successTitle: 'Success',
      errorMessage: 'Could not send interest',
      onSuccess: () => navigation.navigate('ActionSuccess'),
    }
  );
}, []);
```

### Action with Retry Logic

```javascript
const handleUploadPhoto = useCallback(async (photo) => {
  const result = await execute(
    uploadService.uploadPhoto(photo),
    {
      successMessage: 'Photo uploaded!',
      errorMessage: 'Upload failed. Please try again.',
      onSuccess: () => queryClient.invalidateQueries({ queryKey: ['photos'] }),
    }
  );

  if (!result.ok) {
    // The error toast was already shown by the hook
    // Additional recovery logic here
  }
}, []);
```

## Error Handling Strategy

| Error Type | What Happens | User Sees |
|-----------|-------------|-----------|
| API returns `ok: false` | Show error message from API | "Your session expired" |
| Network error (offline) | Show generic error | "Check your internet connection" |
| Server error (500) | Show generic error | "Something went wrong" |
| Timeout (>30s) | Show timeout error | "Request timed out" |

## Why Use ActionNotify vs Direct Toast Calls

```javascript
// BAD -- inline toast calls, duplicated logic everywhere
const handleSave = async () => {
  setIsLoading(true);
  try {
    const res = await api.save(data);
    if (res.ok) {
      showToast('Saved!', 'success');
      navigation.goBack();
    } else {
      showToast(res.message, 'error');
    }
  } catch (err) {
    showToast('Error!', 'error');
  } finally {
    setIsLoading(false);
  }
};

// GOOD -- standardized through hook
const { execute, isLoading } = useActionNotify();
const handleSave = () => execute(api.save(data), {
  successMessage: 'Saved!',
  onSuccess: () => navigation.goBack(),
});
```

## Common Mistakes

1. **Not showing loading state** -- Without `isLoading`, the user taps the button multiple times, sending duplicate API calls.

2. **Inconsistent error messages** -- Some actions show "Error occurred", others show "Network request failed", others show the raw server error text. Standardize through the hook.

3. **Forgetting to handle the error path** -- If the API call fails and there is no error handler, the user gets no feedback and the app appears broken.

4. **Toast over toast stacking** -- If the user performs multiple actions quickly, multiple toasts stack. The Toast provider should handle this with a queue.

## Where To Go Next

- [Custom Hooks Overview](./01-custom-hooks-overview.md) -- Hook philosophy
- [Profile Interaction Engine](./04-profile-interaction-engine.md) -- Mutation factory with built-in notifications
- [Toast Component](../07-ui-design-system/02-component-library.md) -- The toast UI component
