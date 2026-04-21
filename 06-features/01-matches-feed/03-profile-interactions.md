# Profile Interactions -- The Engagement System

## The Design Challenge

A social discovery app has one core loop: user sees a profile, user takes an action on that profile. The app supports 10 distinct interaction types, each with its own API endpoint, optimistic update logic, cache invalidation pattern, and toast message.

The challenge is that these interactions must work identically across 8+ different screens (matches feed, profile detail, activity tabs, chat, etc). Without a unified system, each screen would need to re-implement the same 10 interactions with subtle inconsistencies.

The solution is a **profile state system** where every profile in every screen has a standardized set of boolean flags, and pure utility functions compute these flags from raw API data.

## All 10 Interaction Types

| # | Action | API Method | Visual Effect | Optimistic State Change | Cache Action |
|---|--------|-----------|---------------|------------------------|--------------|
| 1 | Send Interest | `matchesService.sendInterest(id)` | Toast "Interest sent!" | `{ interest_sent: true, interest_id: 'pending' }` | Remove from feed |
| 2 | Cancel Interest | `matchesService.deleteInterest(id)` | Toast "Interest cancelled" | `{ interest_sent: false, interest_id: null }` | Restore to feed |
| 3 | Accept Interest | `matchesService.handleInterestAction(id, 'accept')` | Navigate to chat | `{ is_connected: true }` | Remove, add to connections |
| 4 | Decline Interest | `matchesService.handleInterestAction(id, 'decline')` | Toast "Declined" | `{ status: 'declined' }` | Remove from list |
| 5 | Remind Interest | `matchesService.remindInterest(id)` | Toast "Reminder sent" | `{ is_reminder_sent: true }` | Invalidate query |
| 6 | Shortlist | `matchesService.shortlistProfile(id)` | Bookmark icon toggle | `{ is_shortlisted: true }` | Update UI |
| 7 | Unshortlist | `matchesService.removeShortlist(id)` | Bookmark icon toggle | `{ is_shortlisted: false }` | Update UI |
| 8 | Block | `matchesService.blockProfile(id)` | Toast "Blocked" | `{ is_blocked: true }` | Remove from feed |
| 9 | Unblock | `matchesService.unblockProfile(id)` | Toast "Unblocked" | `{ is_blocked: false }` | Restore to feed |
| 10 | Report | `matchesService.reportProfile(id, reason)` | Success screen | None (no optimistic update) | No cache change |

## Profile State Interface

Every profile object carries these flags:

```typescript
interface ProfileInteractionState {
  is_connected: boolean;
  is_blocked: boolean;
  is_reported: boolean;
  interest_sent: boolean;
  is_interest_received: boolean;
  is_shortlisted: boolean;
  interaction_status: string | null;
  interest_id: string | null;
  shortlist_id: string | null;
  blocked_id: string | null;
}
```

## State Computation Utilities

These pure functions from `src/utils/profileStateUtils.js` are the single source of truth. They check the `state` array field returned by the API:

```typescript
const isProfileConnected = (raw, item) => {
  const state = raw?.state || item?.state || raw || [];
  return Array.isArray(state) ? state.includes('connected') : false;
};

const isProfileBlocked = (raw, item) => {
  const state = raw?.state || item?.state || raw || [];
  return Array.isArray(state) ? state.includes('blocked') : false;
};

const isProfileInterestSent = (raw, item) => {
  const state = raw?.state || item?.state || raw || [];
  return Array.isArray(state) ? state.includes('interest_sent') : false;
};

const isProfileInterestReceived = (raw, item) => {
  const state = raw?.state || item?.state || raw || [];
  return Array.isArray(state) ? state.includes('interest_received') : false;
};

const isProfileShortlisted = (raw, item) => {
  const state = raw?.state || item?.state || raw || [];
  return Array.isArray(state) ? state.includes('shortlisted') : false;
};
```

**Why arrays?** Multiple states can coexist on one profile. A profile can be both `connected` and `shortlisted` simultaneously. An array supports this; a single string would not.

## The normalizeProfile Pipeline

Every profile flowing through the system gets normalized:

```typescript
const normalizeProfile = (item, context = {}) => {
  const raw = item.profile || item.candidate || item.visitor || item.viewer || item;
  const { activeTab, title, tabLabel } = context;

  const isReported = (
    raw.is_reported || raw.has_reported ||
    (Array.isArray(raw.state) && raw.state.includes('reported'))
  );

  return {
    id: raw.id || raw.candidate_id || raw.profile_id,
    first_name: raw.first_name || '',
    last_name: raw.last_name || '',
    age: raw.age,
    is_connected: isProfileConnected(raw, item) || title === 'Connections',
    is_blocked: isProfileBlocked(raw, item) || activeTab === 'blockedProfiles' || isReported,
    interest_sent: isProfileInterestSent(raw, item) || activeTab === 'interest',
    is_interest_received: isProfileInterestReceived(raw, item) || tabLabel === 'Interest Received',
    is_shortlisted: isProfileShortlisted(raw, item) || activeTab === 'shortlisted',
    is_reported: isReported,
    interaction_status: item.status || raw.interaction_status,
    interest_id: raw.interest_id || item.interest_id,
    shortlist_id: raw.shortlist_id || item.shortlist_id,
    blocked_id: raw.blocked_id || item.blocked_id || raw.block_id,
  };
};
```

Note: `is_blocked` includes `isReported` because reported profiles are treated as blocked in the UI. See [Cache Synchronization](./04-cache-synchronization.md) for how these state changes propagate.

## The ID Resolution Problem

Different API responses place interaction IDs in different fields:

| API Response | Interest ID | Shortlist ID | Block ID |
|-------------|-------------|--------------|----------|
| Matches Feed | `interest_id` | `shortlist_id` | `blocked_id` |
| Profile Detail | `interest.id` | `shortlist.id` | `block.id` |
| Activity Item | `profile.interest_id` | `profile.shortlist_id` | `profile.blocked_id` |

The [Interaction Engine](../../08-hooks-and-patterns/04-profile-interaction-engine.md) handles this via `resolveProfileId`:

```typescript
const resolveProfileId = (variables, actionType) => {
  if (!variables) return null;
  if (typeof variables !== 'object') return variables;

  if (['accept', 'decline', 'remind', 'cancel_interest'].includes(actionType)) {
    return variables.interest_id || variables.interestId || variables.interaction_id || variables.id;
  }
  if (actionType === 'unshortlist') {
    return variables.shortlist_id || variables.shortlistId || variables.id;
  }
  if (actionType === 'unblock') {
    return variables.blocked_id || variables.block_id || variables.blockId || variables.id;
  }
  return variables.id || variables.candidate_id || variables.profile_id || variables.profile?.id;
};
```

## The Unblock Algorithm

Unblock is the most complex interaction because the API needs the block record ID, not the profile ID:

```typescript
unblockProfile: (id) => {
  // If we already have a numeric block ID, use it directly
  if (typeof id === 'number' || /^\d+$/.test(id)) {
    return apiClient.delete(MATCHES_ROUTES.blockById(id));
  }

  // Otherwise, fetch the blocks list to find the record
  return apiClient.get(MATCHES_ROUTES.blocks)
    .then(res => {
      if (res.ok) {
        const items = res.data?.data?.results || [];
        const blockRecord = items.find(item => {
          const blockedId = item.profile?.id || item.candidate?.id || item.blocked_id || item.id;
          return String(blockedId) === String(id);
        });
        if (blockRecord?.id) {
          return apiClient.delete(MATCHES_ROUTES.blockById(blockRecord.id));
        }
      }
      throw new Error('Block record not found');
    });
}
```

The same algorithm applies to `cancelInterest` and `removeShortlist` -- each needs to resolve the record ID from the profile ID.

## Lessons Learned

1.  **State arrays vs single strings**: The API originally returned state as a comma-separated string. Parsing was error-prone. Switching to arrays eliminated parsing bugs.
2.  **Context-derived state prevents duplicate API calls**: `activeTab` in normalization means profiles in the "Blocked" tab don't need a separate API call to check blocked status.
3.  **Pending IDs prevent duplicate actions**: Setting `interest_id: 'pending'` optimistically prevents double-tap from sending two interest requests.
4.  **Report has no optimistic update**: If the API call fails, the profile would be incorrectly removed. Report is intentionally fire-and-forget.

## Where To Go Next

-   [Cache Synchronization](./04-cache-synchronization.md) -- How interaction changes propagate across screens
-   [Interaction Engine](../../08-hooks-and-patterns/04-profile-interaction-engine.md) -- The reusable mutation factory
-   [Matches Feed Overview](./01-overview.md) -- The discovery engine
-   [Matching Modes](./05-matching-modes.md) -- Mode A/B logic
