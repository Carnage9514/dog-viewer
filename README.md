# D.O.G. viewer

The game window of a running D.O.G. bot, on your own computer: the game's official Flash client, fed by the bot
over its own UI connection. View only — the viewer never logs in, never talks to a game server, and the bot
drops everything the client tries to send.

## Install

1. Download **dog-viewer-setup.exe** from [the latest release](../../releases/latest).
2. Run it once. It installs for your Windows user into `%LOCALAPPDATA%\Programs\dog-viewer` — no administrator
   rights — and registers the `dogviewer://` links the bot's Eye button opens.
   The setup is not signed: if Windows says it protected your PC, choose **More info → Run anyway**.
3. Press **Eye** on a bot's Live tab. The browser asks once per bot whether to open the D.O.G. viewer.

From 1.2.0 on the viewer updates itself: when it starts for an Eye press, it asks GitHub for the latest release
and, if that is newer, downloads it, checks its signature and installs it, then opens the same window. If GitHub
does not answer, it opens as it is. An older viewer is updated by running a newer setup the same way (close the
viewer's windows first). To remove the viewer, delete `%LOCALAPPDATA%\Programs\dog-viewer`.

## In the window

- **Mouse wheel** over the map zooms out, up to about ×5 — as far as the server sends ships. The interface stays
  its size. Alt+wheel stays the game's own drone scale.
- **View → Hide background** drops the stars, the background and the planets.
- **View → Show cloaked ships** draws cloaked ships the way the game draws your own cloaked ship.
- **View → Reset zoom**.

These stay as you leave them, for every window. Only the picture changes: nothing here reaches the game.

## Inside

Electron 11 with the PPAPI Flash Player 34 — the last pair that still plays Flash — and the viewer's own small
app. The game client is not in the package: it loads from the game's CDN, as on the official site.
