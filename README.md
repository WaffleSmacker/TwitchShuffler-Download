# TwitchShuffler

> **Credit:** the game swapping is [BizHawk Shuffler 2](https://github.com/authorblues/bizhawk-shuffler-2)
> by **authorblues**. TwitchShuffler adds the Twitch part on top.


Let your chat shuffle your games. When viewers cheer bits, sub, or redeem channel
points, [BizHawk Shuffler 2](https://github.com/authorblues/bizhawk-shuffler-2)
swaps to a different game.

The download has two parts:

- **TwitchShuffler.exe**: a small Windows app. You log in with Twitch and it
  decides when to swap.
- **shuffler folder**: BizHawk Shuffler 2 plus a plugin that lets the app tell it
  to swap.

No server, no account to make. The app talks to Twitch directly.

---

## Download

**[Download TwitchShuffler here](https://github.com/WaffleSmacker/TwitchShuffler-Download/releases/latest)** (Windows only).
Grab the .zip, unzip it, and follow the steps below.

Windows might show a warning the first time since the app isn't signed. Click
**More info**, then **Run anyway**.

## Setup

### 1. Install BizHawk

Download [BizHawk](https://github.com/TASEmulators/BizHawk/releases) (version 2.6.3
to 2.10) and unzip it anywhere. Open `EmuHawk.exe` once, then close it.

### 2. Unzip TwitchShuffler

Unzip it anywhere you like. Just keep `TwitchShuffler.exe` and the `shuffler`
folder next to each other. It does not need to go in your BizHawk folder.

```
TwitchShuffler\
├─ TwitchShuffler.exe
└─ shuffler\
   ├─ games\          <- put your ROMs here
   └─ ...
```

Put your ROMs in `shuffler\games\`. Or, if you already have a ROM folder, point
the app at it in **Setup > Games to shuffle**. ROMs need to be right in the
folder, not in sub-folders.

### 3. Open TwitchShuffler.exe

1. Click **Connect Twitch**. Your browser opens, enter the code it shows you and
   approve.
2. Click **Launch Shuffler**. This opens BizHawk with the shuffler. The first time,
   it may ask you where `EmuHawk.exe` is.

### 4. Set up the shuffler (first time only)

BizHawk opens a setup window:

1. Set the **Min/Max swap time** in seconds (default is 20 to 100).
2. Click **Plugins** and check **Twitch Shuffler**. Leave the file names as they are.
3. Click **Start** (or **Resume**).

Back in TwitchShuffler, the **Status** tab should say the shuffler is **running**
and Twitch is **listening**.

### 5. Test it

Go to the **Test** tab and click **Force swap now**. If the game swaps, you're
ready to go live.

---

## What makes it swap

| Event | Default | Countdown |
|---|---|---|
| Bits | 100 or more | none, swaps right away |
| Sub | any tier | 3 seconds |
| Resub | any tier | 3 seconds |
| Gift subs | 1 or more | 3 seconds |
| Channel points | off until you set it up | 3 seconds |

Follows don't swap. You can change all of this on the **Swaps** tab.

When there's a countdown, the viewer's name shows over the game and counts down
(`Bob subscribed - 3, 2, 1`) and then it swaps.

### The meter

Every bit and sub also adds to a meter. 100 bits is 1 point, and tier 1/2/3 subs
are 1/2/5 points. When the meter hits 25 points, that's a bonus swap and it
starts over.

### Banked swaps

If someone gifts 5 subs, firing 5 swaps in a row is just a mess. So the first one
swaps right away and the rest get saved to that viewer. They can use them any
time by typing in chat:

```
!go       use one of your swaps
!swaps    see how many you have
```

The app replies in chat from your account, so there's no bot to set up.

- **Gift bonus:** every 5 gifted subs in one gift gives 1 extra swap. A 5-sub gift
  is worth 6 swaps, a 20-sub gift is worth 24.
- **Bits work the same way:** a 1000-bit cheer swaps once now and saves 9 for later.
- **Saved swaps never expire** and stay saved when you close the app.
- **Spam protection:** each viewer can only use one every 10 seconds.

You can change the commands and numbers on the **Rewards** tab, or turn banking
off completely. **Test > Clear banked swaps** resets everyone.

---

## Channel points

You need to be Affiliate or Partner for this.

1. Go to the **Rewards** tab.
2. Check **Let viewers redeem a swap with channel points**.
3. Pick a name and cost, then click **Create / update on Twitch**.

The app makes the reward on your channel for you. Your other rewards aren't
touched.

- **Refunds are automatic.** If a swap can't happen (you hit Stop, or the limit is
  reached), the viewer gets their points back.
- **Limits:** only one redeem every 10 seconds, and 3 per viewer per stream. You
  can change both.
- A redeem is always 1 swap. It doesn't fill the meter or save extra swaps.

---

## The Status tab

- **Stop / Start:** pauses swapping. Bits and subs still show in the list but
  nothing swaps. The app always opens on Start.
- **Also shuffle on the shuffler's own timer:** uncheck this if you only want chat
  to swap games.

## Swap timer tips

- The timer picks a random time between your min and max each swap. Set both to
  the same number for a fixed time.
- **Don't set it to 0.** It will try to swap every frame and lock up. Keep it at
  5 seconds or more.
- Any swap, including one from chat, restarts the timer.

## Name on screen

When a viewer causes a swap, their name shows in the corner of the game for 4
seconds:

```
┌──────────────────────────────┐
│ Alice cheered 500 bits       │
└──────────────────────────────┘
```

It resizes itself to fit your game window. You can turn it off, move it, or change
the size in BizHawk under **Plugins > Twitch Shuffler**.

## Lots of swaps at once

If a bunch of people trigger swaps at the same time, they line up and go one at a
time, 5 seconds apart, so chat can actually see each one. If more than 10 are
waiting, the extras are dropped. You can change both on the **Swaps** tab.

## For OBS

These text files in `shuffler\output-info\` can be added as text sources:

| File | Shows |
|---|---|
| `current-game.txt` | the game being played |
| `twitch-meter.txt` | meter progress, like `13/25` |
| `twitch-tokens.txt` | the top 5 viewers with saved swaps |

---

## Good to know

- **Silent resubs don't trigger anything.** If someone's sub renews without them
  sharing it, Twitch doesn't tell anyone.
- **Gift subs count once.** A 20-sub gift is one event worth 20, not 20 events.
- **Updated from an old version and chat commands don't work?** Click **Log out**
  and connect again. Newer features need extra Twitch permissions.
- **Keep `twitch_shuffler_config.json` private.** It has your Twitch login in it.
  If it ever leaks, click **Log out** and remove the app at
  [twitch.tv/settings/connections](https://www.twitch.tv/settings/connections).
- One copy of the app runs one shuffler at a time.

## Troubleshooting

| Problem | Fix |
|---|---|
| `run-shuffler.bat` can't find EmuHawk.exe | Don't use that file. Use **Launch Shuffler** in the app. |
| Shuffler: folder not found | On the **Setup** tab, point *Shuffler folder* at the folder with `shuffler.lua`. |
| Shuffler: not running | Start the shuffler in BizHawk and make sure **Twitch Shuffler** is checked under Plugins. |
| Listening: not listening | Click **Connect Twitch** again. |
| Events show up but nothing swaps | Check the **Activity** list for "could not reach the shuffler". |
| Something else | **Test** tab > **Open log file**. Everything gets logged there. |

---

## License

Free to use, all rights reserved. See [LICENSE](LICENSE.txt). Bundles
[BizHawk Shuffler 2](https://github.com/authorblues/bizhawk-shuffler-2) by authorblues,
which stays MIT (see `shuffler/LICENSE`). Full credits in [CREDITS.txt](CREDITS.txt).
