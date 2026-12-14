# Troubleshooting

## Install And Runtime

- Run `yarn install --immutable` from the app root after changing dependencies.
- If Metro serves stale files, stop Metro and run `yarn start --reset-cache`.
- If TypeScript aliases fail, check both `tsconfig.json` and `babel.config.js`.

## iOS

- Run `bundle check || bundle install` before installing pods on a fresh
  machine.
- Use `yarn pod-install` after native dependency changes.
- If Xcode opens the wrong project, open the `.xcworkspace`, not `.xcodeproj`.
- After a React Native upgrade, `pod install` keeps the old prebuilt core,
  because `Podfile.lock` pins `React-Core-prebuilt` and
  `ReactNativeDependencies`. The Swift build then fails on APIs from the new
  version. Run
  `bundle exec pod update React-Core-prebuilt ReactNativeDependencies --no-repo-update`
  in `ios/`.
- The app uses CocoaPods. Do not run `npx react-native spm add`: Unistyles,
  Nitro Modules, MMKV, Device Info and Haptic Feedback do not support Swift
  Package Manager yet. If the app was created without `--skip-spm` and `init`
  printed `Setting up Swift Package Manager failed`, run `yarn` and then
  `yarn pod-install`.
- `RCTUseAssetCatalog` in `Info.plist` compiles the JavaScript image assets into
  `RNAssets.bundle`. Do a clean build after you change it.
- On Ruby 3.2 or later, Bundler resolves `CFPropertyList` 3.0.8, because
  3.0.9 declares `required_ruby_version < 3.2`. Keep 3.0.8 in `Gemfile.lock`.

## Android

- Clean the app build from Android Studio or run the Gradle clean task when
  generated native files are stale.
- Check `android/app/src/main/res/values/strings.xml` when app naming looks
  wrong after template replacement.
- If Gradle reports `NDK at .../ndk/<version> did not have a source.properties
  file`, an NDK install stopped before it finished. Delete that directory and
  build again, so Gradle installs the NDK again.

## Validation

- `yarn lint` catches import boundaries, React Native style rules, and import
  order.
- `yarn tsc` catches strict TypeScript issues.
- `yarn test:unit` runs pure unit tests without a native app runtime.
- `yarn madge` detects circular dependencies.
