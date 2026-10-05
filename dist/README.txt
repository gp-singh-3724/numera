Nothing in this directory is uploadable.

These are hand-run build outputs, gitignored, and they are not rebuilt when the source
changes. STALE-DO-NOT-UPLOAD-Numera-1.0.aab was built on 31 August from commit 1696d85 and
predates the ship review entirely: uploading it would publish versionCode 1 without any of
the accessibility, history-mode, app_name or privacy-wording fixes, and versionCode 1 cannot
be reused.

The artifact that goes to Play is produced by

    ./gradlew :app:bundleRelease

and written to app/build/outputs/bundle/release/app-release.aab. Upload that path, from the
commit you are shipping. See docs/play-listing.md.
