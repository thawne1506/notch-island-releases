# Notch Island releases

Builds of Notch Island, a customised version of Atoll for the MacBook notch.

**Download:** the latest `NotchIsland-x.y.z.zip` from [Releases](https://github.com/thawne1506/notch-island-releases/releases/latest).

## Install

1. Unzip and move **NotchIsland.app** to **Applications**.
2. The app is not signed with an Apple Developer ID, so macOS blocks the first launch. Right-click the app, choose **Open**, then **Open** again; or run `xattr -dr com.apple.quarantine /Applications/NotchIsland.app`.
3. Allow the permissions it asks for.

Requires macOS 14.6 or later.

## Updates

From 3.1.1 the app updates itself: it checks for new versions automatically, or use **Settings › About › Check for Updates…**. Updates are signed; the app only installs ones signed with the release key.

This repository holds only the update feed (`appcast.xml`) and the release files; the source is kept elsewhere.
