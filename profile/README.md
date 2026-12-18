<img src="../res/Mog-mascotte.png" height="350px">

# MOG - My Own Games

**[Official website: mog-my-own-games.github.io](https://mog-my-own-games.github.io/)**

**DISCLAIMER:** this project is AI coded with a solid and continuous human testing, full human projecting and supervision.

**Status: beta.** MOG-Server and MOG-Client are in beta and provided as is. Back up your saves yourself too.

<img src="../res/screenshots/Jazz2-install.gif">

<div align="center">
  <table>
    <tr>
      <td align="center">
        <a href="https://github.com/MOG-My-Own-Games/MOG-Client/releases/latest">
          <img src="../res/MOG-client.png" alt="Download Client" height="80">
          <br>
          <h3>Download Client</h3>
        </a>
      </td>
      <td align="center" style="padding-left: 40px;">
        <a href="https://github.com/MOG-My-Own-Games/MOG-Server">
          <img src="../res/MOG-server.png" alt="Setup Server" height="80">
          <br>
          <h3>Setup Server</h3>
        </a>
      </td>
    </tr>
  </table>
</div>

**Keep and comfortably reinstall the PC game library you're entitled to.**

MOG is a self-hosted game installation system that turns your collection of game installers into a private, storefront-like experience.

Keep your installers on your own server, browse your game library, and click **Install**. MOG runs installers in isolated environments and streams the resulting game files directly to your device, without manually copying files or running installers yourself.

MOG supports different installer technologies and includes **save synchronization across devices**, so you can keep your game progress in sync between installations.

<b><p align="center">Browse, Install, Play, with your saves synced!</p></b>

<img src="../res/mog-question.png" height="350px">

## What MOG does

Imagine you have a personal server, NAS, or another PC where you keep all the game installers you own.

**Without MOG**, installing one of those games on another device usually means:

1. Find the installer on your server.
2. Copy it to the target device.
3. Make sure you have enough free space for **both the installer and the installed game**.
4. Run the installer manually and configure the game.
5. Wait for the installation to finish.
6. Delete the installer to recover the temporary space.
7. Repeat the process whenever you want to install the game on another device.
8. Find a way to keep your save files synchronized between devices.

For large games, this can be particularly inconvenient. A game that takes **100 GB installed** may have an installer that takes another 80–100 GB, meaning you might need **almost twice the final game size** available on the target device during installation.
And not counting the time to transferring it to your local disk.

The target device also has to remain available while the installer is being copied and while the installation is running. You can't simply put it aside and let it sleep without potentially interrupting the process.

**MOG turns your installer collection into your own personal game storefront.**

Point MOG Server at your collection of installers and it will scan them, identify the games, retrieve their metadata, and make them available through MOG Client.

From there:

1. Open MOG Client.
2. Choose a game.
3. Click **Install**.

What MOG does then?
- MOG Server runs the original installer in an isolated environment.
- The resulting game files are streamed to your device.
- When it's finished, just **Play**.
- Your saves are uploaded to MOG Server!

MOG doesn't need to copy the entire installed game to the client only after the installer has finished. **Game files can be transferred to the client as they are produced during installation**, making the installation itself the data transfer process.

The server also keeps the resulting installation data in its **installer cache**. This means you choose how you want to use it: you can stream-install directly while the server is installing the game, or use the cached data later to install the same game on one or more other clients.

This also means **multiple clients can benefit from a single server-side installation** without requiring the original installer to be copied to every device. The server does the installer work once, keeps the resulting data available, and clients can consume it as needed.

The original installer stays on your server, so you don't need to copy it to every device or keep it alongside the installed game.

Mods, patches and DLC can be kept on your server as addons and sent to or taken from the client. They are never mistaken for saves. MOG offers basic modding and is not a mod manager: for load order and conflicts, use dedicated software.

Each installed game gets a desktop entry and a Steam shortcut, with the server's artwork. They start the game through Faugus Launcher, umu, Proton or Wine, and keep working without the client.

Installs are driven by an OCR-based auto mode that presses the installer's own buttons. It is on by default. If it gets stuck or an install fails, you get a notification.

The Client is also designed for **unattended installations**. Installs run in the background and can be resumed if interrupted.

On gaming handhelds such as the **Steam Deck**, you can start an installation, put the device aside, and come back when the game is ready.

No manual installer. No temporary installer copy. No babysitting the installation.

And with **save synchronization**, your saves can follow you between devices too.

**Your installers stay on your server. Your games are installed where you want them. MOG takes care of the work in between.**

### How it fits together

## MOG Server
**[MOG-Server](https://github.com/MOG-My-Own-Games/MOG-Server)** - the self-hosted piece. Scans your
  library folders, fetches metadata (IGDB, SteamGridDB), and runs installers server-side inside a sandboxed
  Wine/Proton environment with a VNC view, so you can install (or stream-install) a game without needing a
  Windows machine or doing it by hand on every client.

### Screenshots

<table>
  <tr>
    <td align="center">
      <img src="../res/screenshots/server-game-list.png" width="400">
      <br>
      <b>Game Library</b><br>
    </td>
    <td align="center">
      <img src="../res/screenshots/server-game-overview.png" width="400">
      <br>
      <b>Game Overview</b><br>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="../res/screenshots/server-install.png" width="400">
      <br>
      <b>Game Installation</b><br>
      A containerized installer engine uses OCR to automagically install your games
    </td>
    <td align="center">
      <img src="../res/screenshots/server-proton.png" width="400">
      <br>
      <b>Wine / Proton</b><br>
      Configure the environment used to run installers
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="../res/screenshots/server-scraper.png" width="400">
      <br>
      <b>Metadata Scraper</b><br>
      Automatically retrieve game metadata
      from metadata providers,
      allows user picked media
    </td>
    <td align="center">
      <img src="../res/screenshots/server-saves.png" width="400">
      <br>
      <b>Save Management</b><br>
      Manage and synchronize game saves
    </td>
  </tr>
</table>

## MOG Client
**[MOG-Client](https://github.com/MOG-My-Own-Games/MOG-Client)** - We provide a simple GUI and CLI client that talks to a MOG-Server. It is available for Linux (AppImage or pip) and Windows (exe), though the Windows build is still untested and testers are welcome. We also encourage developers to integrate MOG as a game provider in their related software.
The client is fully usable with a controller, comfortable for PC gaming handhelds such as Steam Deck.

The AppImage and exe builds check for a new release at startup and offer to update. The new file is downloaded, checked against the release's `SHA256SUMS.txt` (and its signature, where the build has the release key), and swapped in for the running one before the app restarts. You can turn the check off in Settings or with `MOG_NO_UPDATE_CHECK=1`. Flatpak and distro packages don't self-update.

### Screenshots

<table>
  <tr>
    <td align="center">
      <img src="../res/screenshots/client-game-list.png" width="400">
      <br>
      <b>Game Library</b><br>
    </td>
    <td align="center">
      <img src="../res/screenshots/client-game-details.png" width="400">
      <br>
      <b>Game Details</b><br>
    </td>
  </tr>
</table>

## Installation demo
[![Installation demo](https://img.youtube.com/vi/feH7Jq6ueLg/0.jpg)](https://www.youtube.com/watch?v=feH7Jq6ueLg)

NOTE: the video was made before the graphics revamp

## Where this came from

MOG began as a feature proposal for [RomM](https://github.com/rommapp/romm), a FOSS ROM manager, which
didn't take the feature into its own scope. MOG is a clean fork of that idea into its own project under its
own name - it shares no branding with RomM and isn't affiliated with it, though some server-side code is
adapted from RomM's AGPLv3-licensed source (credited in `NOTICE.md` in that repo, as the license requires).

## Getting started

Run your own server with Docker Compose (it pulls the `xargonwan/mog-server` image), then download the client from the releases page.
Check the related repositories for full information: the [MOG-Server README](https://github.com/MOG-My-Own-Games/MOG-Server#quick-start) has the quick start.

## Adding a game you already have

A game you already have outside MOG (from itch.io, or in a Wine prefix of its own) can be added to MOG so its saves are synced, without reinstalling it. In MOG Client, open the user menu and choose **Add local game**. MOG records the game's folder and prefix where they are, and never moves them. Once you pick the executable, the game gets its Play button and its saves are synced like any other MOG game. If MOG Server already has a game with the same name, you can pick it, so a second computer joins the first one's saves.

For a game installed by MOG that you also had outside it, use Options > Saves... > **Import external saves...** to bring the old progress in.

Alternatively, you can recreate the save structure and upload it. Check other games' structure by downloading a save bundle from the MOG Server.

## Support

MOG is free, and it will stay free. If you like it and want to chip in, you can buy me a coffee.

<a href="https://ko-fi.com/xargon"><img src="https://storage.ko-fi.com/cdn/kofi3.png?v=3" alt="Buy me a coffee on Ko-fi" height="46"></a>

## What MOG is not

* **Game downloader:** MOG does not download games from Steam, GOG, Epic, or other storefronts. You provide the installers you already own.
* **Game library manager:** MOG keeps track of your library and the games it installs: it offers a basic interface with scraping and metadata, but comprehensive game collection management is not its purpose. Use [RomM](https://github.com/rommapp/romm) for a full multi-platform game library.
* **Game launcher:** MOG Client can launch installed games, but you can use any launcher or frontend you prefer. MOG is launcher-agnostic.
* **Game streaming service:** MOG streams installation data, not gameplay. Games run locally on the client.
* **Game storefront:** MOG does not sell, distribute, or provide access to games. There is no marketplace or game catalogue.
* **DRM bypass:** MOG does not crack games or remove DRM. It works with software and installers you are legitimately entitled to use.
* **Compatibility layer:** MOG is not a replacement for Wine, Proton, or other compatibility technologies. It uses the environment available on the target system to run Windows games.
* **An exposable server:** MOG is developed through **Human-Directed Agentic Engineering**. While the software has undergone development and testing, it is not intended to be exposed directly to the internet. Developers strongly recommend **keeping it within a trusted LAN environment**.

The project does not officially support internet-exposed deployments, nor do developers assume responsibility for risks arising from such usage.

## Developer integrations

MOG is designed to work alongside other software, not replace it. We encourage developers of game managers, launchers, frontends, and other related tools to integrate **MOG as an installation provider**.
This allows your software to handle the library and user experience while delegating game installation and management to MOG. If your project could benefit from letting users install games from their own MOG Server, we'd love to see an integration.

The **[Integration guide](https://github.com/MOG-My-Own-Games/MOG-Server/blob/main/docs/INTEGRATION.md)** explains in detail how to use a MOG Server from another client: authentication, the install flow step by step, streaming and verifying the files, optional save sync and mods, what [MOG Client](https://github.com/MOG-My-Own-Games/MOG-Client) does around all of it, and a small working example.

## Meet Mog

This is **Mog**, the mascot of the software of the same name, **MOG**.
She's a **gamer cat-bat**: part cat, part creature of the night, and 100% obsessed with video games.
Feel free to draw and share **fan art of Mog**! So we'd love to see what you come up with.

<img src="../res/MOG-mascotte-character-study.png" height="400px">

## Licenses

MOG-Server is licensed under **AGPL-3.0-or-later**.

MOG-Client is licensed under **GPL-3.0-or-later**.

**Mog**, the MOG mascot, is released under a **Creative Commons license**. Fan art is welcome, provided it is not used to impersonate official MOG communications, promote hate or discrimination, or for political propaganda.

 See each repository for details.
