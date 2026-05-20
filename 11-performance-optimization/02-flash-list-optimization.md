# FlashList Optimization -- Smooth Scrolling at Scale

## Why List Optimization Matters

The matches feed is the most performance-critical screen in the app. It renders hundreds of profile cards in an infinite-scrolling list. Without list optimization, users experience:

- **Janky scrolling** -- The list stutters as new cards render
- **Long load times** -- Hundreds of API responses process at once
- **Memory issues** -- All card images load simultaneously
- **Battery drain** -- The app works harder than it should

React Native's FlatList works for small lists, but for social feeds with hundreds of items, you need a specialized solution. Shopify's FlashList was built for exactly this use case.

## FlatList vs FlashList

```mermaid
flowchart TD
    subgraph FlatList["React Native FlatList"]
        F1["Renders all items in viewport"]
        F2["Recycles views as user scrolls"]
        F3["No estimated item size\nMeasures each item"]
        F4["Layout calculation\nOn JavaScript thread"]
    end

    subgraph FlashList["@shopify/flash-list"]
        L1["Renders items + pre-render zone"]
        L2["Estimated item size\nNo measurement needed"]
        L3["Layout calculation\nOn UI thread"]
        L4["Automatic viewport recycling\nwith overrideItemId"]
    end

    FlatList -->|"Janky at 100+ items"| Jank
    FlashList -->|"Smooth at 1000+ items"| Smooth
```

**Performance comparison:**

| Metric | FlatList | FlashList |
|--------|----------|-----------|
| Max smooth items | ~100 | ~10,000+ |
| Scroll FPS | 30-45 (jank at high speed) | 55-60 (consistently smooth) |
| Memory usage | Proportional to items rendered | Fixed (only what fits on screen) |
| Initial render time | Slower (measures each item) | Faster (uses estimated size) |
| Layout thread | JavaScript (blocked by other work) | UI thread (independent) |

## The PaginatedFlashList Component

```javascript
const PaginatedFlashList = ({
  data = [],
  renderItem,
  keyExtractor,
  onLoadMore,
  onRefresh,
  isRefreshing = false,
  isLoading = false,
  isFetchingNextPage = false,
  hasNextPage = false,
  isError = false,
  estimatedItemSize = 300,
  numColumns = 1,
  ...props
}) => {
  return (
    <FlashList
      data={data}
      renderItem={renderItem}
      keyExtractor={keyExtractor}
      onEndReached={onLoadMore}
      onEndReachedThreshold={0.7}
      numColumns={numColumns}
      estimatedItemSize={estimatedItemSize}
      drawDistance={3000}
      removeClippedSubviews={true}
      overrideItemId={item => keyExtractor?.(item) || item?.id}
      ListFooterComponent={renderFooter}
      ListEmptyComponent={renderEmpty}
      refreshControl={onRefresh ? <RefreshControl refreshing={isRefreshing} onRefresh={onRefresh} /> : undefined}
      {...props}
    />
  );
};
```

## Configuration Options Explained

| Prop | Value | Why This Value |
|------|-------|---------------|
| estimatedItemSize | 300 | Average card height in pixels. FlashList uses this to calculate total scroll height without measuring each item |
| drawDistance | 3000 | Render items 3000px ahead of the viewport. Enough for smooth scrolling, not too much memory |
| onEndReachedThreshold | 0.7 | Trigger load more at 70% scroll. Early enough to feel continuous, not so early it preloads too much |
| removeClippedSubviews | true | Remove off-screen views from the render tree. Reduces GPU load |
| overrideItemId | item.id | Stable identity prevents FlashList from re-rendering items that haven't changed |

## Memory Management

### React.memo for Items

Each card in the list is wrapped in React.memo to prevent re-rendering when the parent list updates:

```javascript
const MatchCard = React.memo(({ profile, onInterest, onShortlist }) => {
  // Component only re-renders when profile, onInterest, or onShortlist change
  return (
    <Card>
      <ProfilePhoto source={profile.avatar} />
      <Name>{profile.first_name}, {profile.age}</Name>
      <Actions onInterest={onInterest} onShortlist={onShortlist} />
    </Card>
  );
});
```

### useCallback for Handlers

Action handlers passed to cards must be stable references:

```javascript
const handleInterest = useCallback((id) => {
  mutation.mutate(id);
}, [mutation]);  // Only changes when mutation changes
```

Without useCallback, every re-render of the list creates new function references, causing all 100 cards to re-render.

### Image Optimization

Images are the biggest performance bottleneck in list rendering:

```javascript
// Strategy: thumbnail first, full image later
<OptimizedImage
  source={{ uri: photo.image }}
  thumbnail={{ uri: photo.thumbnail }}
  style={styles.image}
  resizeMode="cover"
/>
```

| Technique | Benefit |
|-----------|---------|
| Thumbnail placeholder | Shows low-res image instantly while full image loads |
| ResizeMode cover | Prevents layout shift when image loads |
| Cache full image | Subsequent scrolls load from disk, not network |
| Progressive loading | Blurred thumbnail -> crossfade -> full image |

## Footer Rendering

The list footer handles loading more, no more results, and error states:

```javascript
const renderFooter = useCallback(() => {
  if (isFetchingNextPage) {
    return <SkeletonRow count={numColumns || 2} />;
  }
  if (!hasNextPage && data.length > 0) {
    return <NoMoreResults />;
  }
  // Empty spacer at the bottom
  return <View style={{ height: 20 }} />;
}, [isFetchingNextPage, hasNextPage, data.length]);
```

## Empty State

When there is no data (first launch, no matches), show an empty state instead of a blank screen:

```javascript
const renderEmpty = useCallback(() => {
  if (isLoading) return null;  // Let skeleton handle this
  return <EmptyState
    title="No Matches Found"
    subtitle="Try adjusting your preferences"
    actionLabel="Edit Preferences"
    onAction={handleEditPreferences}
  />;
}, [isLoading]);
```

## Data Flow in the List

```mermaid
flowchart LR
    subgraph Data["Data Provider"]
        Query["useInfiniteQuery\nPaginated data"]
        Normalize["useMatchesData\nNormalize profiles"]
    end

    subgraph List["List Layer"]
        FlashList["PaginatedFlashList\nRecycled viewport"]
        Footer["Footer\nLoad more / End"]
    end

    subgraph Items["Item Layer"]
        Card["MatchCard\nReact.memo"]
        Image["OptimizedImage\nLazy loading"]
        Actions["Action buttons\nuseCallback handlers"]
    end

    Data --> List
    List --> Items
```

## Performance Checklist

| Item | What to Check | How to Verify |
|------|--------------|---------------|
| estimatedItemSize | Is it close to actual item height? | Measure with console.log |
| drawDistance | Is it between 1000-5000px? | Profile with FPS monitor |
| React.memo | Are all list items memoized? | Check component tree |
| useCallback | Are all handlers stable? | Check re-renders with why-did-you-render |
| Images | Are they lazy-loaded with thumbnails? | Check network tab for concurrent image requests |
| Skeleton | Is loading state shown? | Check with throttled network |

## Common Mistakes

1. **No estimatedItemSize** -- Without it, FlashList falls back to measuring each item, losing the performance advantage.

2. **Not memoizing list items** -- Without React.memo, every parent re-render triggers re-renders of ALL visible list items.

3. **Inline functions in render** -- `onPress={() => handler(id)}` creates a new function every render. Use useCallback with the ID as parameter.

4. **Loading all images at once** -- Using `source={{ uri: image }}` without thumbnail support loads every visible image simultaneously, causing network congestion.

## Where To Go Next

- [Caching Strategy](./01-caching-strategy.md) -- Data caching that feeds the list
- [Network Optimization](./04-network-optimization.md) -- Network-level performance
- [Skeleton Loading](../07-ui-design-system/04-skeleton-loading.md) -- Loading states for list items
