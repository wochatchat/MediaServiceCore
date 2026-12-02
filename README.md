# MediaServiceCore

Unofficial Java API for YouTube.

## NewTube dependency

This repository is a required Git submodule of [`wochatchat/newtube`](https://github.com/wochatchat/newtube). NewTube builds against the `youtubeapi` and `mediaserviceinterfaces` modules here; its `.gitmodules` entry points to this repository, and the main repository pins a specific commit.

The NewTube-pinned revision includes an app-language fix in `youtubeapi/src/main/java/com/liskovsoft/youtubeapi/innertube/core/Session.kt`: InnerTube sessions use the app locale. Replacing this fork with upstream or deleting this repository without first migrating that change and updating NewTube's submodule pointer can break clean CI builds and cause playback-page server text to use the wrong language.

**Do not delete this repository while NewTube references it as a submodule.** Before removal, migrate the required change to an accessible dependency, update `.gitmodules` and the pinned submodule commit in NewTube, and verify a clean recursive clone builds successfully.
