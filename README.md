# photo-framer-builds

![Downloads](https://img.shields.io/github/downloads/PedroOsnaghi/photo-framer-builds/total)
![Latest release downloads](https://img.shields.io/github/downloads/PedroOsnaghi/photo-framer-builds/latest/total)

Release APKs for [Photo Framer](https://github.com/PedroOsnaghi), served to the
app's own in-app updater.

This repository holds no source. It exists because the updater needs a public,
unauthenticated URL to download an APK from, and GitHub Releases provides that
with no bandwidth limit — Supabase Storage's free tier would run out during
exactly the spike a mandatory update causes.

## How a release is published

1. Bump `versionCode` and `versionName` in `app/build.gradle.kts`.
   `versionCode` is the ONLY thing that decides whether an update exists, and
   it must increase on every release, without exception.
2. `./gradlew assembleRelease` — signing is already wired through Gradle
   properties, so the artifact comes out signed with the production keystore.
3. Upload the APK to a GitHub Release here, tagged with the version name.
4. **Last**, insert the row in the `pf_releases` table.

The order of steps 3 and 4 matters: inserting the row first opens a window
where a user accepts an update and gets a 404. `apk_size` must be the exact
byte count, or the in-app progress bar lies.

Rolling back is flipping `is_published` to false on the row, which hides the
release from everyone who has not updated yet.
