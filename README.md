<p align="center">
  <img src="pictures/00_Title.jpg" alt="DotEnforcer" width="720">
</p>

<h1 align="center">DotEnforcer 1.0</h1>
<p align="center"><b>Created by SodaDaPimp</b></p>

A helper bot for your Paltalk room. Your admins type commands in the room, and DotEnforcer dots, undots and bounces people for them.

## ⬇️ Download

**[Download DotEnforcer 1.0 - Public Release.zip](https://github.com/SodaDaPimp/DotEnforcer/raw/main/DotEnforcer%201.0%20-%20Public%20Release.zip)**

Unzip it anywhere (the Desktop is fine) and double-click **DotEnforcer Created by SodaDaPimp.exe**. There's nothing to install.

If Windows says *"Windows protected your PC"*, click **More info**, then **Run anyway**. The program isn't signed with a paid certificate, so Windows doesn't know it yet.

## What you need

- Windows 10 or 11
- The Paltalk app for Windows, signed in with an account that is an admin (or the owner) of the room. The bot uses your account to dot, undot and bounce.

## Commands admins type in the room

| Command | What it does |
|---|---|
| `!cooldown @name 5` | Dots them for 5 minutes, then takes the dot off by itself (1 to 1440 minutes) |
| `!cooldown remove @name` | Ends a cooldown early and takes the dot off |
| `!cooldown list` | Shows who is on a cooldown and the time left |
| `!dot @name` | Dots somebody by hand |
| `!undot @name` | Takes somebody's dot off |
| `!slap @name` | Bounces them out of the room |

Every command gets an answer in the room. Nobody can dot, slap or put the creator (SodaDaPimp) or the room owner on a cooldown.

**The Dot list:** anybody on it stays dotted. If anybody takes the dot off, even an admin, it goes straight back on.

## Getting started

1. Open your room in Paltalk first.
2. Open DotEnforcer. The first time, a short guide opens: read it, then click **Close**.
3. **Room:** pick your room (click **Refresh** if it isn't in the list), then click **Connect**. The line under it turns green and says Connected.
4. **Admins:** click **Get admins from Paltalk** to copy your room's admins in, or type a name and click **Add admin**. Only people on this list can use the commands.
5. Click **Save**.

Leave DotEnforcer open. It only works while it's connected.

Stuck? Click **? How to use** at the top of the program, or rest the mouse on any button, tick or box to see what it does. [HOW TO USE.txt](HOW%20TO%20USE.txt) explains everything in more detail.

## Every setting, explained

| | |
|---|---|
| **Room and Connect**<br>Pick your room and click Connect. | <img src="pictures/01_Room_and_Connect.jpg" width="480"> |
| **Admins**<br>Only people on this list can use the commands. | <img src="pictures/02_Admins.jpg" width="480"> |
| **Minutes and room messages**<br>How long a cooldown lasts when no number is typed, and what the bot posts. | <img src="pictures/03_Minutes_and_room_messages.jpg" width="480"> |
| **!slap**<br>Turn it on or off, let it work on admins, and set the message. | <img src="pictures/04_Slap.jpg" width="480"> |
| **!dot and !undot**<br>Dot or undot people by hand, with your own messages. | <img src="pictures/05_Dot_and_Undot.jpg" width="480"> |
| **The Dot list**<br>Anybody on it stays dotted. | <img src="pictures/06_Dot_list.jpg" width="480"> |
| **On a cooldown now**<br>Who is on a cooldown, and ending one early. | <img src="pictures/07_On_a_cooldown_now.jpg" width="480"> |
| **Size, Save and Activity**<br>Make the window smaller or bigger, save, and see what the bot did. | <img src="pictures/08_Size_Save_Activity.jpg" width="480"> |
| **Help is built in**<br>"? How to use" and a tip on every control. | <img src="pictures/09_Help.jpg" width="480"> |
| **The commands** | <img src="pictures/10_Commands.jpg" width="480"> |

## Live in a real room

| | |
|---|---|
| **Click Connect**<br>DotEnforcer posts "DotEnforcer Loaded" in the room. | <img src="pictures/11_Live_Connect.jpg" width="480"> |
| **Dot somebody by hand**<br>`!dot @name` | <img src="pictures/12_Live_Dot.jpg" width="480"> |
| **Put somebody on a cooldown**<br>`!cooldown @name 1`: the bot takes the dot off by itself when the time is up. | <img src="pictures/13_Live_Cooldown.jpg" width="480"> |
| **The Dot list**<br>Added names are dotted straight away and stay dotted. | <img src="pictures/14_Live_Dot_list.jpg" width="480"> |
| **Slap them out of the room**<br>`!slap @name` | <img src="pictures/15_Live_Slap.jpg" width="480"> |

## Files it makes next to itself

| File | What's in it |
|---|---|
| `cooldown_config.json` | Your settings, Admins list and Dot list |
| `cooldowns_running.json` | The cooldowns still running, so they carry on after a restart |
| `logs\` | What the bot did (for checking problems) |

## 💬 Want something added?

If you want new features or anything added, or any programs made, just hit me up: **SodaDaPimp**. Contact me on Paltalk.

---

<p align="center">DotEnforcer © 2026 SodaDaPimp</p>
