# ThaiSpaPro fork of react-native-calendar-kit

ThaiSpaPro owns and maintains this fork for its salon app (`thaispapro-app`). Upstream:
https://github.com/howljs/react-native-calendar-kit (MIT; `LICENSE` is kept unchanged).

## Branches

- **`tsp/2.5.6`**: upstream `v2.5.6` plus our fixes as ordinary commits (the monorepo layout). Make changes here first.
- **`tsp-dist`**: what the app installs (`npm` can't install a package from inside a monorepo). It starts from the
  `@howljs/calendar-kit@2.5.6` npm tarball exactly as published, then carries the same fixes in `src` and in both
  prebuilt `lib` builds. The app pins a commit of this branch.

## Our fixes (1 and 2 reported upstream)

1. **Gesture Handler 3.2+** ([#260](https://github.com/howljs/react-native-calendar-kit/issues/260)): its
   `ScrollView` wraps itself in an intercepting view, so drag to create / drag to edit never started on iOS and pinch
   lost its wiring. The timeline and the day pager use `LegacyScrollView`.
2. **Reanimated 4.7** ([#258](https://github.com/howljs/react-native-calendar-kit/issues/258)): `DraggableEventWrapper`
   re-rendered forever while idle. It now keeps the same array when the dates haven't changed.
3. **`scrollByPage`** (our own option, opt-in, default `false`): one swipe turns exactly one page (`numberOfDays`
   days), never more. No per-day snapping even with `scrollByDay`, and `disableIntervalMomentum` on the day bar and
   grid lists. The salon app uses it for 3 days and Week; without the prop the calendar behaves as before.

## Changing the fork

1. Commit the change on `tsp/2.5.6` (source only).
2. Apply it to `tsp-dist` in `src` and by hand in `lib/module` and `lib/commonjs` (or rebuild `lib` with
   `bob build` in the monorepo and copy it over), then commit.
3. In the app, update the pinned commit in `package.json` (`github:andrewbramwell/react-native-calendar-kit#<sha>`)
   and run `npm install`.

Drop the fork for a release of `@howljs/calendar-kit` that fixes both issues.
