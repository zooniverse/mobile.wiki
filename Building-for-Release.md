Manual instructions for [Android](https://docs.google.com/document/d/14yNuwpYofV2m5hYle3zg19fJKUk3ymYU2RkkN75DlF8/) and [iOS](https://docs.google.com/document/d/1kMbryj3tvJhnXkdIgHcnmOJQqwh_VMLspuCFYJfn_0s/edit) can be found in our google drive.

For provisioning profile, keystore, certificate, upload key, etc. guidance see Chelsea Troy's blog post [How to Authenticate for a Dual Platform Mobile Deployment on an Existing App](https://chelseatroy.com/2022/01/31/deployment-security-for-android-and-ios/).

Release 2.9.2 OS and application information:
- macOS Monterey 12.5.1
- node v10.23.3 (npm v6.14.11)
- java v11
- XCode 13.4.1
- Android Studio Chipmunk 2021.2.1 Patch 2 (worked for local dev work, but did not work for APK build, used [react-native CLI for APK build](https://reactnative.dev/docs/0.62/signed-apk-android#generating-the-release-apk))