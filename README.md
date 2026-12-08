# Minecraft Language-Learning Environment

**English** | [Русский](README.ru.md)

An evolving Minecraft prototype for additional, teacher-guided English practice.
The live game world is currently private; this repository is its public overview.
Story-led locations and interactive activities give learners more ways to
encounter and practise English.

Live teaching remains the foundation of the learning process. The game extends
that experience but is not intended to replace the teacher.

[![Learning activities in the cafe area](media/screenshots/2026-12-08_21.55.44.png)](media/screenshots/2026-12-08_21.55.44.png)

[Browse the full gallery: 23 screenshots](docs/gallery.md) · [Галерея на русском](docs/gallery.ru.md)

## Zone Design

Each region is designed around a shared story or theme, a clear progression from
simpler to more complex activities, and a coherent motivation/progress system.

- **BEACH:** the first prototype region, combining a Muzzy-inspired story with
  supporting everyday-English sub-locations.
- **MANSION:** a planned region for home life, daily routines and a sequence of
  course-based cards.
- **EGYPT:** a topic-based region in development, with activities connected to
  locations and short stories; its full story route is still taking shape.

## In-Game Activities

The prototype includes character dialogues, voice communication, images and
slides, short audio/video with subtitles, interactive cards and vocabulary
chests. The project-created `iamtype` Paper plugin and Fabric client mod provide
answer entry and server-side checking with visual feedback.

WebDisplays virtual screens are experimental. A test of the open/close channel
passed, but the full zone-entry and exit workflow has not yet been verified on
the live server.

## Technology and Status

Minecraft Paper 1.21.1, a Fabric client, server plugins, datapack functions
(`mcfunction`) and separate content-authoring tools. This repository is a public
showcase, not a copy of the live server, world data or complete source tree.
Technical components are maintained separately and may be published after
review.

This is an evolving prototype. Formal language-progress measurements have not
been made, so the project does not claim proven learning effectiveness.

## Clients and Community

- **Windows 10/11:** the current bundle is distributed through Yandex Disk; its
  public download link will be added after the release page is reviewed.
- **Linux and Windows 7:** IAMType-enabled ZIP packages have been prepared
  locally, but clean-install testing on those platforms is still pending.
- **YouTube:** [@englegamemc](https://www.youtube.com/@englegamemc).
- **Telegram:** [t.me/mine_engle](https://t.me/mine_engle).

The full video currently in `media/video/` is kept locally and is not committed
to Git. If selected for public release, it will be hosted on YouTube and linked
from the showcase.

## Media and Publication Scope

The gallery includes the current 23 screenshots. Before the first public push,
confirm rights for any third-party images, text or learning materials visible in
them. Full worlds, saves, personal profiles, server configuration and complete
client bundles are intentionally excluded from this repository. Screenshots and
clips should distinguish working prototype features from planned or unverified
ones.
