# GITJUTSU

It's Friday, 4:52 PM: race the clock, parry a fist bigger than your head, and ship one last patch. A free action game for Mac.

**Early version. The fights change every day this week.** This repository has the download and the guide. **The source follows.**

![Patch sends his clones at THE RATE LIMITER with the clock at 4:59:15 PM](fight.jpg)

## Get it

You need a Mac with **Apple silicon** and **macOS 14 or newer**. 16 GB of memory is better. Nobody has tried it on an M1 or on macOS 14 yet. If you do, [tell me](../../issues) how it went.

It's about 2 GB to download. Paste this into Terminal:

```sh
curl -fsSL https://github.com/shawnla90/gitjutsu-game/releases/download/v0.10/get | sh
```

[Read the script first](https://github.com/shawnla90/gitjutsu-game/releases/download/v0.10/get), it takes a minute. It gets the game from the [releases](../../releases) of this repository, checks it, puts it into Applications and opens it. No password, nothing in the background. If your Mac warns you about pasting, that's a good habit of your Mac.

Rather click? Take `GITJUTSU.tar.xz` from the [releases](../../releases), double-click it, drag the game to Applications and open it. Apple hasn't checked it, so your Mac says **"GITJUTSU" Not Opened**. Press **Done**, not Move to Trash. Then open **System Settings → Privacy & Security**, scroll down, press **Open Anyway** and type your password. On macOS 14, Control-click the game, choose **Open** and press **Open** again.

The first start takes longer than the others, your Mac prepares the graphics. If it stutters, close what you don't need and take **FAST** under **SETTINGS → PICTURE**.

## Play it

A keyboard and a mouse are enough. **SETTINGS → KEYS AND MOUSE** changes every key and has a layout without a mouse. PlayStation and Xbox controllers work too.

Start in **FIGHT** with THE RATE LIMITER and parry first. **RUN** is the whole road against the clock, and **BUILD** lets you walk the ruins. [PLAY.md](PLAY.md) has every key, every form and all 12 opponents.

## What it does on your Mac

The game writes your save, settings and log to `~/Library/Application Support/Epic/FridayDeploy`. It works offline, has no accounts and no tracking, and keeps your save as a local Git repository. You don't need Git to play.

To remove it, drag `GITJUTSU.app` to the Trash. Remove the folder above only if you want your save gone too. Photos are in `~/Pictures/GITJUTSU`.

## Something broke

[Open an issue](../../issues) and say which Mac, which macOS, and what you did just before. F2 in the game writes a report under `reports` beside your career folder. It stays there until you attach it yourself.

## Whose it is

I'm Shawn. I directed it and coding agents wrote it with me. [The skills and repos we used](https://gitjutsu.com/credits/), with links. Go star these.

[LICENSE](LICENSE) is MIT. It covers what's ours in this repository, and it will cover the source. It doesn't cover the download: that one is free to play, stream and pass on, and [NOTICES.md](NOTICES.md) says whose parts are in it. Parts of the art came out of image and 3D generators.

GITJUTSU uses Unreal® Engine. Unreal® is a trademark or registered trademark of Epic Games, Inc. in the United States of America and elsewhere. Unreal® Engine, Copyright 1998 – 2026, Epic Games, Inc. All rights reserved.
Git is a trademark of Software Freedom Conservancy, and this game has no connection to the Git Project.
