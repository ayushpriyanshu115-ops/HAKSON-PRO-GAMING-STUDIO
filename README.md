# HAKSON PRO GAMING STUDIO

A separate Android app and public website for the public-facing Hakson Pro Gaming YouTube channel.

- Channel: https://www.youtube.com/@haksonprogaming
- Channel ID: `UCRHbYSZHfDQvxZsJM3vbd4A`
- Public uploads playlist: `UURHbYSZHfDQvxZsJM3vbd4A`
- Android project: `android/`
- Static website: `website/`

## Current scope

This first version is a public channel hub. It displays public channel links and embeds the public uploads playlist using YouTube's official player. It does not request Google passwords, access private analytics, upload videos, or manage comments.

The channel Manager can open official YouTube Studio and use the tools available to their assigned role. Private YouTube Data API features require the appropriate Google OAuth/API authorization and may not be available to a channel Manager.

## Build Android APK

GitHub Actions builds a debug APK and uploads it as an Actions artifact. Open **Actions → Build HAKSON PRO GAMING STUDIO → latest run → Artifacts** to download it.

The workflow uses Java 17 and Gradle 8.9. To build locally, open the `android/` folder in Android Studio and run the `assembleDebug` Gradle task.

## Deploy website

The workflow deploys the `website/` folder to GitHub Pages. In the repository, enable Pages with **Settings → Pages → Build and deployment → Source: GitHub Actions** if required.

## YouTube playback

The app uses YouTube's official embedded player for the channel's public uploads playlist. Some videos may disallow embedding or have regional restrictions; use the channel link to watch those on YouTube.

## Branding and affiliation

This is an independent third-party channel hub and is not affiliated with or endorsed by YouTube or Google. The current HP monogram and banner are placeholders. Replace them with channel artwork only when you have permission to use it.
