# Skeleton Loading System -- Making Waiting Feel Instant

## Why Skeleton Loading Matters

Users perceive a 300ms delay as "instant." At 1000ms, they notice. At 3000ms, they leave. Network requests for profile data, matches feeds, and chat history regularly take 1000-3000ms depending on connection speed.

Skeleton loading solves this by showing something immediately -- a gray placeholder that mirrors the final layout. This is called **perceived performance**: the user sees progress, so they wait longer before giving up.

The science is clear:
- Skeletons reduce perceived wait time by 20-30% compared to spinners
- Users are 2x more likely to wait for content with skeleton placeholders
- Skeletons build trust -- the user sees the app is working, not stuck

## Architecture Overview

```mermaid
flowchart TD
    subgraph Core["Core Skeleton Components"]
        Shimmer["ShimmerEffect\nBase animated placeholder\nOpacity pulse animation"]
        SkeletonLine["SkeletonLine\nSingle line placeholder\nConfigurable width/height"]
        SkeletonCircle["SkeletonCircle\nCircular placeholder\nFor avatars/images"]
    end

    subgraph Screen["Screen Skeletons\n(Mirror screen layout)"]
        MatchCard_Skel["MatchCardSkeleton\nMatches feed card"]
        Profile_Skel["ProfileDetailSkeleton\nFull profile layout"]
        Chat_Skel["MessagesSkeleton\nChat list items"]
        Notif_Skel["NotificationSkeleton\nNotification rows"]
        Pref_Skel["PartnerPreferenceSkeleton\nPreferences form"]
    end

    subgraph Usage["Usage Pattern"]
        Loading["Screen mounts\nisLoading = true"]
        ShowSkel["Show skeleton\nReplace content"]
        Done["Data arrives\nSkeleton fades out\nContent fades in"]
    end

    Core --> Screen
    Screen --> Usage
```

## The Shimmer Effect

The core animation that gives skeletons their characteristic "scanning" appearance:

```javascript
const ShimmerEffect = ({ width, height, borderRadius, style }) => {
  const animatedValue = useRef(new Animated.Value(0)).current;

  useEffect(() => {
    const animation = Animated.loop(
      Animated.sequence([
        Animated.timing(animatedValue, {
          toValue: 1,
          duration: 1000,
          useNativeDriver: true,
        }),
        Animated.timing(animatedValue, {
          toValue: 0,
          duration: 1000,
          useNativeDriver: true,
        }),
      ])
    );
    animation.start();
    return () => animation.stop();
  }, []);

  const opacity = animatedValue.interpolate({
    inputRange: [0, 1],
    outputRange: [0.3, 0.7],  // Pulsing opacity
  });

  return (
    <Animated.View
      style={[
        { width, height, borderRadius, backgroundColor: '#E1E9EE', opacity },
        style,
      ]}
    />
  );
};
```

**Why this animation works:**

| Parameter | Value | Purpose |
|-----------|-------|---------|
| Duration | 1000ms up, 1000ms down | Slow enough to not be jarring, fast enough to feel alive |
| Opacity range | 0.3 to 0.7 | Subtle enough to not distract, visible enough to show activity |
| useNativeDriver | true | Runs on UI thread, zero JavaScript thread impact |
| borderRadius | Configurable | Mirrors the actual component's rounded corners |

## Screen-Specific Skeletons

Each major screen has a dedicated skeleton that mirrors its layout exactly. This is important -- a generic skeleton that does not match the actual layout confuses users more than a spinner.

### MatchCardSkeleton

For the matches feed -- the most performance-critical skeleton:

```javascript
const MatchCardSkeleton = () => (
  <View style={styles.card}>
    {/* Image area -- the main visual */}
    <ShimmerEffect width="100%" height={200} borderRadius={8} />
    
    {/* Text lines -- match the actual card layout */}
    <View style={styles.info}>
      <SkeletonLine width="60%" height={16} />
      <SkeletonLine width="40%" height={14} />
      <SkeletonLine width="80%" height={12} />
    </View>
  </View>
);
```

The skeleton must match the real card exactly -- same padding, same proportions, same layout structure. If the real card has an image at the top with a gradient overlay, the skeleton should too.

### ProfileDetailSkeleton

For the profile detail screen with photo gallery, tabs, and info sections:

```javascript
const ProfileDetailSkeleton = () => (
  <ScrollView>
    {/* Photo gallery area -- 3 photos in a row */}
    <View style={styles.gallery}>
      <ShimmerEffect width="30%" height={120} borderRadius={8} />
      <ShimmerEffect width="30%" height={120} borderRadius={8} />
      <ShimmerEffect width="30%" height={120} borderRadius={8} />
    </View>
    
    {/* Name and basic info */}
    <SkeletonLine width="50%" height={24} />
    <SkeletonLine width="70%" height={16} />
    
    {/* About section */}
    <SkeletonLine width="30%" height={20} />
    <SkeletonLine width="100%" height={14} count={3} />
    
    {/* Tab bar */}
    <View style={styles.tabs}>
      <SkeletonLine width="23%" height={32} borderRadius={16} />
      <SkeletonLine width="23%" height={32} borderRadius={16} />
      <SkeletonLine width="23%" height={32} borderRadius={16} />
      <SkeletonLine width="23%" height={32} borderRadius={16} />
    </View>
  </ScrollView>
);
```

## When to Show Skeletons

```mermaid
flowchart TD
    Mount["Screen mounts"] --> CheckCache{"Data in\nTanStack Cache?"}
    CheckCache -->|"Yes (Fresh)"| ShowContent["Show full content\nNo skeleton needed"]
    CheckCache -->|"Yes (Stale)"| ShowSkeleton["Show skeleton\nRefetch in background"]
    CheckCache -->|"No"| ShowSkeleton
    
    ShowSkeleton --> DataArrives{"Data arrived?"}
    DataArrives -->|"Yes"| Fade["Fade out skeleton\nFade in content"]
    DataArrives -->|"No (5s+)"| Error["Show error state\nor retry option"]
    
    ShowSkeleton --> Wait["Wait for data\n(typical: 1-3s)"]
    Wait -->|"Fast network"| Quick["Quick transition\n< 500ms skeleton"]
    Wait -->|"Slow network"| Slow["User sees skeleton\nfor 3-5 seconds"]
```

**The rule:** Show skeleton immediately on screen mount if there is no fresh cached data. If data arrives within 200ms (instant), the skeleton never appears because React has not flushed the render yet. This is called "skeleton with grace period."

## Transition from Skeleton to Content

The transition should be smooth, not jarring:

```javascript
// In the screen component
if (isLoading) {
  return <ProfileDetailSkeleton />;  // No animation needed -- data replaces skeleton
}

return <ProfileDetailView candidate={candidate} />;
```

React handles this as a single render cycle, so the skeleton is replaced instantly when data arrives. No fade animation is needed because:
- The skeleton and content have the same layout structure
- The change happens in a single frame
- The user sees "image appeared" not "layout shifted"

## Performance Considerations

| Concern | Solution |
|---------|----------|
| Skeleton animation on JS thread | Use `useNativeDriver: true` -- animation runs on UI thread |
| Too many skeletons rendering | Only render skeletons for visible items (FlashList handles this) |
| Memory from recycled animations | Clean up animation on unmount with `return () => animation.stop()` |
| Layout shift when content arrives | Skeleton dimensions match content dimensions exactly |

## Common Mistakes

1. **Generic skeletons** -- A generic skeleton that does not match the actual layout confuses users. Each screen needs its own skeleton.

2. **Animating opacity on the JS thread** -- Without `useNativeDriver: true`, the animation runs on the JavaScript thread, competing with network code and making everything slower.

3. **Forgetting to stop animations** -- If the skeleton unmounts but the animation continues, you get a memory leak. Always clean up in `useEffect` return.

4. **Skeleton on cached data** -- If data is in TanStack Cache and fresh (<5 minutes old), skip the skeleton entirely. Only show skeletons for actual loading states.

## Where To Go Next

- [Component Library](./02-component-library.md) -- How skeletons integrate with components
- [FlashList Optimization](../11-performance-optimization/02-flash-list-optimization.md) -- List rendering with skeleton items
- [Caching Strategy](../11-performance-optimization/01-caching-strategy.md) -- How caching reduces skeleton display time
