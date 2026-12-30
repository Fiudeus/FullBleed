![FullBleed — Edge to edge.](.github/header.svg)

**FullBleed** is a borderless fullscreen utility for Windows 10 and 11, in development with [Blood](https://github.com/anomalyco/blood).

Some games open on the wrong screen every time. Others leave a title bar across the top of the action. The goal is to place the game where you want it once and have FullBleed remember that choice next time.

> [!NOTE]
> **Planning stage.** This repository outlines the first release. There is no executable to download yet.

## Planned for the first release

- **One-key toggle.** Switch the active game between its original window and borderless fullscreen.
- **Monitor selection.** Fill a chosen display while keeping the other screens available for chat, a stream, or a guide.
- **Per-game profiles.** Remember the display and window placement for each game and reapply them on launch.
- **Restore.** Bring back the original frame, position, and size. If a monitor has been unplugged, keep the window on a connected display.

## Compatibility

The plan is to ship one portable Windows x64 executable that changes the frame and placement of an existing game window. The game controls its own rendering resolution. Games that enforce a fixed window size or exclusive fullscreen may need individual workarounds.

[Suggest a game to test](https://github.com/Fiudeus/FullBleed/issues/new?title=Game%20request%20%E2%80%94%20) with its name, available display modes, and the window behavior you want to change.

---

**[CrossBlood](https://github.com/Fiudeus/CrossBlood)** · The companion project for a customizable crosshair at the center of your screen.
