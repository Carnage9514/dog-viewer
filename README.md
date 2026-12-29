# D.O.G. viewer

The game window of a running D.O.G. bot, on your own computer: the game as its own client draws it, fed by the bot over
its own UI connection. The viewer never logs in and never talks to a game server.

## Install

1. Download **dog-viewer-setup.exe** from [the latest release](../../releases/latest) (Windows 10 or later, 64-bit).
2. Run it once. It installs for your Windows user into `%LOCALAPPDATA%\Programs\dog-viewer` — no administrator
   rights — and registers the `dogviewer://` links the bot's Eye button opens.
   The setup is not signed: if Windows says it protected your PC, choose **More info → Run anyway**.
3. Press **Eye** on a bot's Live tab. The browser asks once per bot whether to open the D.O.G. viewer.

From 1.2.0 on the viewer updates itself: when it starts for an Eye press, it asks GitHub for the latest release
and, if that is newer, downloads it, checks its signature and installs it, then opens the same window. If GitHub
does not answer, it opens as it is. An older viewer is updated by running a newer setup the same way (close the
viewer's windows first). To remove the viewer, delete `%LOCALAPPDATA%\Programs\dog-viewer` and `%LOCALAPPDATA%\DOG\viewer`;
the game's pictures it keeps are in `%LOCALAPPDATA%\DOG\game`.

## In the window

- The strip at the top is the window's title: drag it, double-click it to fill the screen. **Play** and **Pause** on it start and
  stop the bot; while the bot is paused, the ship is yours to fly from the window. Flying it, and whatever else the window asks
  of the game, takes the bot's Premium, Extra or trial license; without one the window shows the game, and the strip says why it only watches.
- **Mouse wheel** over the map zooms out. The interface stays its size.
- The gear in the bar at the top right opens the settings. Its first two tabs are the viewer's own. **Window**: cloaked ships, the
  stars, enemy players marked on the minimap, the zoom, the frame rate's counter and limit, and the style: the game with the
  pictures of its clients of 2009 or 2013, your own ship in any look you like. **Combat**, for a paused bot: a key for
  Play and Pause, the bot's protection — it presses your abilities by the rules of its own Combat page while you fly —, the mixer of
  two laser rounds, a key that buys a cloak or a serum for uridium, keys that lock a player or an NPC and fire. No key is set, the
  protection and the mixer are off until you choose.
- **The game's chat** opens from its icon in the bar at the top left: the rooms, the whispers, the commands. Everybody reads it;
  writing takes the license that flying does. It is there while **Show chat**, on the settings' Interface tab, is on.
- **The game's windows** open from their icons, as in the game, and their buttons act: crafting, the rankings, the Armory, the
  Galaxy Trek, Ship Warp, Dispatch, the Galaxy Gates, the events' own. What a button there costs is spent on the account, as in the
  game. Acting takes the license that flying does. A grey icon has no window here, or the bot is too old for it.
- **Open config mode**, on the settings' Interface tab, moves and turns the bars, as in the game; a window is moved by its title.
- Beside a bot at work a click on the map sends the ship there between its tasks, and the item bar, the configuration, the laser,
  the rocket and the P.E.T. answer you too; the bot goes back to its own round, formation and configuration within seconds. The
  rest is the bot's. A bot too old for all this shows neither Play nor Pause: the window then only watches.

These stay as you leave them, on this computer. Nothing of them reaches the game account but **Show chat**: that is the account's
own setting, and it changes for the game's own client too.

## If something goes wrong

- The first start fetches the game's pictures from the game's own servers, about 40 MB: the window stays black for some seconds,
  then the game's connection window stands in it until the picture is there. Later starts take a second or two. The
  pictures of 2009 and 2013 come from GitHub, once such a style is chosen; where it cannot be reached, today's stay.
- The viewer writes what it does to `%LOCALAPPDATA%\DOG\viewer\viewer.log`.
- Without a video card (a server over the remote desktop, a virtual machine) the window draws on the processor, 20 frames a
  second; the limit can be changed in the settings.

## Inside

The viewer's own program and, beside it, ffmpeg, which decodes the game's video clips; ffmpeg is free software under the LGPL,
its source is attached to every release. The licences of all parts are in the `licenses` folder of the install.
