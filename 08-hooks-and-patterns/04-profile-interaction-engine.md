# Profile Interaction Engine -- The Mutation Factory Pattern

## Why an Interaction Engine

In a social discovery app, the core user loop is: see a profile, take an action on it. The app supports 10 different interaction types -- send interest, shortlist, block, accept, decline, remind, and others.

Without a unified engine, each screen that handles interactions would need to:
- Set up its own mutation hooks
- Write its own optimistic update logic
- Handle its own cache synchronization
- Show its own toast messages
- Manage its own loading states

The interaction engine solves this by providing a **mutation factory** -- a single function that creates any interaction mutation with consistent behavior.

## Architecture

```mermaid
flowchart TD
    subgraph Factory["createProfileMutation Factory"]
        Config["Mutation Configuration\n{ mutationFn, toastKey, update, \nshouldRemove, invalidateKeys }"]
        onMutate["onMutate\n1. Cancel in-flight queries\n2. Show optimistic toast\n3. Update cache globally\n4. Return previous data"]
        onSuccess["onSuccess\n1. Replace optimistic IDs\n2. Handle removals\n3. Invalidate related queries"]
        onError["onError\n1. Rollback cache\n2. Show error toast"]
    end

    subgraph Mutations["Created Mutations"]
        Interest["Interest\nSend, Cancel, Remind"]
        Shortlist["Shortlist\nAdd, Remove"]
        Block["Block, Unblock"]
        Connection["Connection\nAccept, Decline"]
    end

    subgraph Screens["Using Mutations"]
        MatchCard["MatchCard\nMatches Feed"]
        ActivityItem["ActivityItem\nActivity Tab"]
        ProfileDetail["ProfileDetail Screen"]
        ChatRoom["ChatRoom Actions"]
    end

    Factory --> Mutations
    Mutations --> Screens
```

## The Mutation Factory

The core function that creates each mutation:

```javascript
const createProfileMutation = (
  mutationFn,          // The API call function
  config = {}          // Configuration: toastKey, update, invalidate, etc.
) => {
  return useMutation({
    mutationFn: (variables) => {
      const id = resolveProfileId(variables, config.actionType);
      return mutationFn(id);
    },

    onMutate: async (variables) => {
      // 1. Cancel in-flight queries to prevent race conditions
      await queryClient.cancelQueries({ queryKey: targetQueryKey });

      // 2. Save current state for rollback
      const previousData = queryClient.getQueryData(targetQueryKey);

      // 3. Show optimistic toast
      showToast(getOptimisticMessage(config.toastKey), 'loading', {
        title: getOptimisticTitle(config.toastKey),
      });

      // 4. Update global cache with optimistic state
      updateGlobalProfileState(variables.id, config.update);

      // 5. Return context for rollback
      return { previousData };
    },

    onSuccess: (response, variables, context) => {
      // 1. Replace optimistic IDs with real ones from server
      if (config.shouldRemoveOnSuccess) {
        removeFromCache(variables.id);
      }

      // 2. Invalidate related queries
      invalidateRelatedQueries(config.invalidateKeys);

      // 3. Update toast to success
      showToast(getSuccessMessage(config.toastKey), 'success');
    },

    onError: (error, variables, context) => {
      // 1. Rollback cache to previous state
      if (context?.previousData) {
        queryClient.setQueryData(targetQueryKey, context.previousData);
      }

      // 2. Show error toast
      showToast(error?.message || 'Action failed', 'error');
    },
  });
};
```

## Interaction Configurations

Each interaction type is configured with a consistent object:

```javascript
const interactionConfigs = {
  interest: {
    fn: matchesService.sendInterest,
    config: {
      toastKey: 'interest',
      update: { interest_sent: true, interest_id: 'pending' },
      shouldRemoveOptimistically: true,
      invalidateKeys: ['engagementStats'],
    },
  },
  shortlist: {
    fn: matchesService.shortlistProfile,
    config: {
      toastKey: 'shortlist',
      update: { is_shortlisted: true, shortlist_id: 'pending' },
      invalidateKeys: [],
    },
  },
  block: {
    fn: matchesService.blockProfile,
    config: {
      toastKey: 'block',
      update: { is_blocked: true, blocked_id: 'pending' },
      shouldRemoveOptimistically: true,
      actionType: 'block',
    },
  },
  accept: {
    fn: (id) => matchesService.handleInterestAction(id, 'accept'),
    config: {
      toastKey: 'accept',
      update: { is_connected: true },
      shouldRemoveOnSuccess: true,
      actionType: 'accept',
    },
  },
  decline: {
    fn: (id) => matchesService.handleInterestAction(id, 'decline'),
    config: {
      toastKey: 'decline',
      update: null,  // No optimistic update needed
      shouldRemoveOnSuccess: true,
      actionType: 'decline',
    },
  },
  cancelInterest: {
    fn: matchesService.deleteInterest,
    config: {
      toastKey: 'cancel_interest',
      update: { interest_sent: false, interest_id: null },
      actionType: 'cancel_interest',
    },
  },
  unblock: {
    fn: matchesService.unblockProfile,
    config: {
      toastKey: 'unblock',
      update: { is_blocked: false, blocked_id: null },
      actionType: 'unblock',
    },
  },
};
```

## The ID Resolution Problem

Different API endpoints expect different ID formats. The interest endpoint needs `interest_id`, the block endpoint needs `blocked_id`, and the profile endpoint needs `profile_id`. The engine handles this automatically:

```javascript
const resolveProfileId = (variables, actionType) => {
  if (!variables) return null;
  if (typeof variables !== 'object') return variables; // Already a plain ID

  switch (actionType) {
    case 'accept':
    case 'decline':
    case 'remind':
    case 'cancel_interest':
      return variables.interest_id || variables.interestId || variables.interaction_id || variables.id;

    case 'unshortlist':
      return variables.shortlist_id || variables.shortlistId || variables.id;

    case 'unblock':
      return variables.blocked_id || variables.block_id || variables.blockId || variables.id;

    default:
      return variables.id || variables.candidate_id || variables.profile_id || variables.profile?.id;
  }
};
```

## Global Cache Synchronization

When an interaction happens, the state change must reflect across ALL screens that show that profile:

```javascript
const updateGlobalProfileState = (profileId, updates) => {
  // Search ALL caches for this profile
  const allQueries = queryClient.getQueriesData();

  allQueries.forEach(([queryKey, queryData]) => {
    // Check paginated lists (matches, activity, etc.)
    if (queryData?.pages) {
      queryData.pages.forEach(page => {
        const items = page?.items || page?.data?.data?.results || [];
        items.forEach(item => {
          const id = item?.id || item?.profile?.id || item?.candidate?.id;
          if (String(id) === String(profileId)) {
            Object.assign(item, updates); // Mutate in place
          }
        });
      });
    }

    // Check single entity caches (profile detail)
    if (queryData?.id === profileId || queryData?.profile?.id === profileId) {
      Object.assign(queryData, updates);
    }
  });
};
```

## Optimistic Update Flow

```mermaid
flowchart TD
    User["User taps\n'Send Interest'"] --> Optimistic["Optimistic Update\n1. Set interest_sent: true\n2. Set interest_id: 'pending'\n3. Show 'Sending...' toast"]
    
    Optimistic --> API["API Call\nPOST /matches/interests/"]
    
    API -->|"Success"| Confirm["Confirm Update\n1. Replace 'pending' with real ID\n2. Show 'Sent!' toast\n3. (If needed) Remove from feed"]
    API -->|"Error"| Rollback["Rollback\n1. Restore previous cache state\n2. Show error toast\n3. Profile returns to original state"]
    
    API -->|"Network Error"| Retry["Retry with backoff\nAfter 3 retries --> Rollback"]
```

## How Screens Use the Engine

```javascript
// In the matches feed orchestrator
const useMatchesActions = ({ activeTab }) => {
  const interactions = useProfileInteractions({
    targetQueryKey: ['matches', activeTab],
  });

  return {
    sendInterest: () => interactions.interestMutation.mutate(profileId),
    shortlistProfile: () => interactions.shortlistMutation.mutate(profileId),
    blockProfile: () => interactions.blockMutation.mutate(profileId),
    // ... 10+ interactions available
  };
};
```

## Common Mistakes

1. **Not cancelling in-flight queries before optimistic update** -- Without `cancelQueries`, an in-flight response can overwrite your optimistic update with stale data.

2. **Optimistic update for irreversible actions** -- Block and report are irreversible (the user can unblock, but reported data is reviewed by admins). Show a confirmation modal before the mutation, not optimistically.

3. **Toast stacking** -- If the user rapidly performs 5 actions, 5 toasts appear. Queue or debounce toasts to avoid overwhelming the user.

4. **Not rolling back on error** -- If the API call fails and you don't roll back, the UI shows the action as successful when it actually failed. This is the most common bug with optimistic updates.

## Where To Go Next

- [Profile Interactions](../06-features/01-matches-feed/03-profile-interactions.md) -- All 10 interaction types
- [Cache Synchronization](../06-features/01-matches-feed/04-cache-synchronization.md) -- Cross-screen state sync
- [Custom Hooks Overview](./01-custom-hooks-overview.md) -- Hook architecture
