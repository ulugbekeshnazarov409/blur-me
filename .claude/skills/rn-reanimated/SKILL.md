---
name: rn-reanimated
description: Write, review, and debug react-native-reanimated (v3/v4) animations and gestures. Use when working with useSharedValue, useAnimatedStyle, withTiming/withSpring, worklets, the "runOnJS"/"runOnUI" boundary, react-native-gesture-handler, layout animations, or when an animation is janky, stale, throws a worklet/threading error, or won't update.
---

# React Native Reanimated

Guidance for building correct, performant animations with `react-native-reanimated`
(by Software Mansion) and its companion `react-native-gesture-handler`.

## When to use this skill

Reach for this when the task involves any of:

- Shared values, `useAnimatedStyle`, `useDerivedValue`, `useAnimatedProps`.
- Animation drivers: `withTiming`, `withSpring`, `withDecay`, `withSequence`,
  `withRepeat`, `withDelay`, `cancelAnimation`.
- Worklets and the UI/JS thread boundary (`runOnJS`, `runOnUI`, `'worklet'`).
- Gestures via `react-native-gesture-handler` (`Gesture.Pan()`, `Tap`, `Pinch`, …).
- Layout/entering/exiting animations (`FadeIn`, `Layout`, `LinearTransition`).
- Bugs: "stale" values, animations that don't run, jank/dropped frames, or
  errors like *"Tried to synchronously call a non-worklet function on the UI thread"*.

## Mental model (read this first)

Reanimated runs animations on the **UI thread**, separate from the JS thread.
Almost every bug comes from confusing the two threads.

- **Shared values** (`useSharedValue`) live on the UI thread. Read/write via
  `.value`. Mutating `.value` is the *only* way to drive an animation — never
  reassign the variable itself.
- **Worklets** are functions that run on the UI thread. `useAnimatedStyle`,
  `useDerivedValue`, gesture callbacks, and `withTiming` callbacks are worklets.
  They may capture variables but only see a *snapshot* of JS-thread values at
  worklet-creation time unless those values are shared values.
- Crossing threads: call JS-thread code from a worklet with
  `runOnJS(fn)(args)`; call a worklet from JS with `runOnUI(fn)(args)`.

## Core rules

1. **Mutate `.value`, never reassign.**
   ```ts
   const x = useSharedValue(0);
   x.value = withTiming(100);        // ✅ drives an animation
   x.value = 100;                    // ✅ instant jump
   // x = 100;                        // ❌ breaks reactivity
   ```

2. **All visual work goes through `useAnimatedStyle`** — return a plain style
   object; read shared values inside so the UI thread re-evaluates on change.
   ```ts
   const style = useAnimatedStyle(() => ({
     transform: [{ translateX: x.value }],
     opacity: x.value / 100,
   }));
   return <Animated.View style={style} />;
   ```
   Apply it to `Animated.View` / `Animated.Text` / `Animated.ScrollView`, not a
   plain `View`.

3. **`useDerivedValue` for computed shared values**, not inline math repeated
   across styles. It memoizes on the UI thread and is itself a worklet.

4. **Cross the thread boundary explicitly.** To call `setState`, navigation,
   or any JS function from inside a worklet (e.g. a gesture or animation
   callback), wrap it:
   ```ts
   withTiming(100, {}, (finished) => {
     'worklet';
     if (finished) runOnJS(setDone)(true);
   });
   ```

5. **Don't read `.value` during render** to drive layout — it won't be
   reactive and triggers a console warning. Keep `.value` reads inside worklets
   (`useAnimatedStyle`/`useDerivedValue`).

6. **Clean up.** Cancel running animations on unmount or before restarting:
   `cancelAnimation(x)`. For `withRepeat(..., -1)` (infinite), always cancel.

## Gestures (react-native-gesture-handler v2)

Use the modern `Gesture` API with `GestureDetector`. Gesture callbacks are
worklets by default.

```ts
const offset = useSharedValue(0);
const start = useSharedValue(0);

const pan = Gesture.Pan()
  .onStart(() => { start.value = offset.value; })
  .onUpdate((e) => { offset.value = start.value + e.translationX; })
  .onEnd((e) => { offset.value = withDecay({ velocity: e.velocityX }); });

const style = useAnimatedStyle(() => ({
  transform: [{ translateX: offset.value }],
}));

return (
  <GestureDetector gesture={pan}>
    <Animated.View style={style} />
  </GestureDetector>
);
```

- Wrap the app (or root) in `<GestureHandlerRootView style={{ flex: 1 }}>`.
- Compose gestures with `Gesture.Simultaneous(...)`, `Gesture.Race(...)`,
  `Gesture.Exclusive(...)` — don't nest multiple `GestureDetector`s by hand.

## Common bugs → fixes

| Symptom | Cause | Fix |
| --- | --- | --- |
| Animation never runs | Mutated the variable, not `.value` | Assign to `x.value` |
| Style not applied | Used plain `<View>` | Use `<Animated.View>` |
| "non-worklet function on UI thread" | Called JS fn directly in a worklet | Wrap with `runOnJS(fn)(...)` |
| Stale captured value | Worklet closed over a JS variable | Make it a shared value or pass via deps |
| Warning: reading `.value` during render | `.value` read in render body | Move read into `useAnimatedStyle` |
| Jank only in dev | JS-thread logging / remote debugger | Test in release or with Hermes |
| Infinite animation leaks | `withRepeat(-1)` not cancelled | `cancelAnimation` on unmount |
| Layout animation no-op | Missing `Animated.*` or on Android w/o config | Use `Animated.View` + `entering`/`exiting` |

## Performance checklist

- Keep heavy logic in `useDerivedValue` (UI thread) instead of recomputing in
  every `useAnimatedStyle`.
- Minimize `runOnJS` calls inside high-frequency callbacks (`onUpdate` fires
  every frame) — they hop threads and can cause jank.
- Prefer `transform`/`opacity` (composited) over animating `width`/`height`/
  `top`/`left` (trigger layout).
- Enable Hermes; verify on a release build before judging performance.

## Setup notes

- Add `'react-native-reanimated/plugin'` as the **last** entry in
  `babel.config.js` plugins. Most "worklet is undefined" / weird build errors
  come from a missing or mis-ordered plugin. Restart Metro with `--reset-cache`
  after changing it.
- Reanimated v4 requires the New Architecture (Fabric). On the Old Architecture
  stay on v3. Check `package.json` before suggesting an upgrade.
- Pair version with a compatible `react-native-gesture-handler` (v2+).

## Before finishing

- Confirm every animated component is `Animated.*`.
- Confirm no JS function is called directly inside a worklet without `runOnJS`.
- Confirm the babel plugin is present and last.
- If you changed `babel.config.js`, tell the user to restart Metro with
  `--reset-cache`.
