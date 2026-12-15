<p align="center">
  <img src="pictures/00_Title.jpg" alt="DotEnforcer" width="720">
</p>

<h1 align="center">DotEnforcer 2.0</h1>
<p align="center"><b>Created by SodaDaPimp</b></p>

A helper bot for your Paltalk room. Your admins type commands in the room, and DotEnforcer dots, undots and bounces people for them.

<p align="center">
  <img src="pictures/01_The_window.png" alt="The DotEnforcer window" width="720">
</p>

## ⬇️ Download

**[Download DotEnforcer 2.0 - Public Release.zip](https://github.com/SodaDaPimp/DotEnforcer/raw/main/DotEnforcer%202.0%20-%20Public%20Release.zip)**

Unzip it anywhere (the Desktop is fine) and double-click **DotEnforcer Created by SodaDaPimp.exe**. There's nothing to install.

If Windows says *"Windows protected your PC"*, click **More info**, then **Run anyway**. The program isn't signed with a paid certificate, so Windows doesn't know it yet.

## ✨ New in 2.0

- **A new square window.** Two columns instead of one long strip, so everything fits on the screen and stays easy to read. **Size** makes it bigger or smaller.
- **Faster dots and undots.** The bot finds people by reading the names in the room's people list, the way you do, without using Paltalk's search box. A dot usually comes off in about a second.
- **Reads names carefully.** If a name on the screen reads only *nearly* like the person, the bot looks again more closely before it clicks. It never clicks on a guess.
- **Faster right-click menu.** The bot reads Paltalk's menu the moment it opens.
- **Never dotted (the No-dot list).** A dot on anybody on this list comes straight off, even if an admin put it there.
- **`!commands` (or `!help`).** Anybody can type it to see all the commands in the room.
- **Post NOTHING in the room.** One tick and the bot works silently: it still dots, undots and runs cooldowns, but never writes in the room.
- **No more spam.** "Dotted again" messages are limited (you pick how often, or turn them off), and repeated commands don't flood the room.
- **Many bug fixes.** Settings that can't be read are kept safe, and the bot no longer gets stuck when Paltalk is slow.

## What you need

- Windows 10 or 11
- The Paltalk app for Windows, signed in with an account that is an admin (or the owner) of the room. The bot uses your account to dot, undot and bounce.

> 💡 **Tip: run it on a second PC.** DotEnforcer works your Paltalk with the mouse, the way you would: it right-clicks people in the room and clicks Restrict or Remove Restrictions. If you're using the same PC at that moment, the mouse jumps for about a second, and a click or some typing of yours can land in the wrong place. On a second PC (or an old laptop) that only runs Paltalk and DotEnforcer, it can work all day without getting in your way.

## Commands typed in the room

| Command | What it does |
|---|---|
| `!cooldown @name 5` | Dots them for 5 minutes, then takes the dot off by itself (1 to 1440 minutes) |
| `!cooldown @name` | The same, for the "Minutes when none are typed" |
| `!cooldown remove @name` | Ends a cooldown early and takes the dot off |
| `!cooldown list` | Shows who is on a cooldown and the time left |
| `!dot @name` | Dots somebody by hand |
| `!undot @name` | Takes somebody's dot off |
| `!slap @name` | Bounces them out of the room |
| `!commands` or `!help` | Lists all the commands in the room. **Anybody** can type this one |

Only people on the Admins list can use the other commands. Part of a name is enough: `!dot @cod` finds *C0D FATHER*. Capitals and look-alikes (0 for O) don't matter.

## Getting started

1. Open your room in Paltalk first.
2. Open DotEnforcer. The first time, a short guide opens: read it, then click **Close**.
3. **Room:** pick your room (click **Refresh** if it isn't in the list), then click **Connect**. The line under it turns green and says Connected.
4. **Admins:** click **Get admins from Paltalk** to copy your room's admins in, or type a name and click **Add admin**. Only people on this list can use the commands.
5. Click **Save**.

Leave DotEnforcer open. It only works while it's connected.

Stuck? Click **? How to use** at the top of the program, or rest the mouse on any button, tick or box to see what it does. [HOW TO USE.txt](HOW%20TO%20USE.txt) explains everything in more detail.

## Every part of the window

| | |
|---|---|
| **Room and Connect**<br>Pick your room and click Connect. Click it again (Disconnect) to stop the bot. The commands are listed above it. | <img src="pictures/02_Room_and_Connect.png" width="480"> |
| **On a cooldown now**<br>Who is dotted and the time left. Click one, then **End the picked one's cooldown**.<br>**Minutes when none are typed:** how long `!cooldown @name` lasts.<br>**Size** makes the window bigger or smaller. **Save** saves everything. | <img src="pictures/03_On_a_cooldown_Size_Save.png" width="480"> |
| **Admins**<br>The only people who can use the commands. **Get admins from Paltalk** copies the room's admins in. | <img src="pictures/04_Admins.png" width="480"> |
| **Never dotted (the No-dot list)**<br>If anybody dots one of these people, even an admin, the bot takes the dot straight off. | <img src="pictures/05_Never_dotted.png" width="480"> |
| **Always dotted (the Dot list)**<br>If anybody takes the dot off one of these people, the bot puts it straight back. | <img src="pictures/06_Always_dotted.png" width="480"> |
| **What the bot says in the room**<br>**Post NOTHING in the room** makes the bot work silently. The other ticks choose what it says, and how often it may say "dotted again". | <img src="pictures/07_What_the_bot_says.png" width="480"> |
| **!slap and !dot**<br>Turn each command on or off, let it work on admins, and write the message it posts. `{name}` is who it was done to, `{admin}` is who typed it. | <img src="pictures/08_Slap_and_Dot.png" width="480"> |
| **What the bot did**<br>Everything the bot did, newest at the bottom, with how long each dot or undot took. | <img src="pictures/09_What_the_bot_did.png" width="480"> |
| **Help is built in**<br>**? How to use** opens the guide, and every control has a tip. | <img src="pictures/10_How_to_use.png" width="480"> |

## Files it makes next to itself

| File | What's in it |
|---|---|
| `cooldown_config.json` | Your settings and lists |
| `cooldowns_running.json` | The cooldowns still running, so they carry on after a restart |
| `logs\` | What the bot did (for checking problems) |

## 💬 Want something added?

If you want new features or anything added, or any programs made, just hit me up: **SodaDaPimp**. Contact me on Paltalk.

---

<p align="center">DotEnforcer © 2026 SodaDaPimp</p>
