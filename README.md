# TwitchShuffler

> **Credit:** the game swapping is [BizHawk Shuffler 2](https://github.com/authorblues/bizhawk-shuffler-2)
> by **authorblues**. TwitchShuffler adds the Twitch side: bits, subs and channel
> points decide when it swaps.


Let your viewers shuffle your games. When chat cheers bits or subscribes,
[BizHawk Shuffler 2](https://github.com/authorblues/bizhawk-shuffler-2) swaps to a
different game.

Two pieces ship together:

- **`TwitchShuffler.exe`** — a small Windows app. You log in with Twitch, it listens
  for bits and subs, and decides when a swap should happen.
- **`shuffler/`** — BizHawk Shuffler 2 with one extra plugin (`twitch-shuffler.lua`)
  that lets the app tell it to swap.

There is no server and no account to make. The app talks to Twitch directly.

---

## Download

**[Download the latest TwitchShuffler (.zip)](https://github.com/WaffleSmacker/TwitchShuffler-Download/releases/latest)**,
unzip it anywhere, and follow Setup below. Windows only.

Windows SmartScreen may warn the first time because the exe isn't code-signed:
click **More info**, then **Run anyway**.

## Setup

### 1. Install BizHawk

Download [BizHawk](https://github.com/TASEmulators/BizHawk/releases) (2.6.3–2.10) and
unzip it anywhere. Run `EmuHawk.exe` once so it creates its config.

### 2. Unzip TwitchShuffler anywhere

Keep `TwitchShuffler.exe` and the `shuffler` folder together. That's the only rule —
it does **not** have to go inside your BizHawk folder.

```
TwitchShuffler\
├─ TwitchShuffler.exe
└─ shuffler\
   ├─ shuffler.lua
   ├─ games\          <- put your ROMs here
   └─ plugins\
      └─ twitch-shuffler.lua
```

Put the ROMs you want in the rotation into `shuffler\games\` — or keep them wherever
they already are and point the app at that folder (**Settings → Games to shuffle**).
Either way, ROMs must sit *directly* in the folder; the shuffler doesn't look inside
sub-folders.

### 3. Run TwitchShuffler.exe

- **Connect Twitch** — a code appears and your browser opens to `twitch.tv/activate`.
  Enter the code and approve.
- **Launch Shuffler** — starts BizHawk with the shuffler loaded. The first time, it
  asks for your `EmuHawk.exe` if it couldn't find it on its own, then remembers it.

### 4. Set up the shuffler (once)

BizHawk opens with the shuffler's setup window:

- Set **Min/Max swap time**, in seconds (defaults are 20 and 100). For chat-only
  swaps, leave it and untick the timer box in the app instead — see
  [Start / Stop, and chat-only mode](#start--stop-and-chat-only-mode).
- Click **Plugins**, tick **Twitch Shuffler**, and leave both filenames alone.
- Click **Start** / **Resume**.

Back in TwitchShuffler, the **Status** tab should now read *Shuffler: **running***
and *Listening: **listening***.

### 5. Try it

On the **Test** tab, hit **Force swap now**. The emulator should swap games. If it
does, you're done — go live.

---

## What triggers a swap

Only **bits and subs** move the game. Follows don't, and neither do channel
points — if it didn't cost anything, it doesn't swap. Three systems run at the
same time; all are editable on the **Settings** tab.

**Rules** fire straight away:

| Event | Default | Countdown |
|---|---|---|
| Bits | ≥ 100 | instant |
| Sub | any tier | 3 seconds |
| Resub | any tier | 3 seconds |
| Gift subs | ≥ 1 | 3 seconds |

The countdown is the number in the last column of the Rules panel. `0` swaps the
instant it happens; anything else puts a ticking caption over the game first
(`Bob subscribed - 3… 2… 1…`) and then swaps. Mixing them is the point — bits hit
you immediately, a sub gives you three seconds to panic.

**The meter** fills alongside them. Every event adds points — 100 bits = 1 point,
a tier 1/2/3 sub = 1/2/5 points, and a gift bomb counts every sub in it. When the
meter hits its goal (25 points by default) that's another swap, and it resets.

**Banked swaps** hold on to whatever an event was worth beyond its first swap —
see below.

### Banked swaps

Five gifted subs are worth five swaps, but firing all five turns the next minute
into a blur nobody can follow, and the gifter is forgotten by the time it stops.
So the first one swaps immediately and the other four are **banked** to whoever
paid. They spend them whenever they like by typing:

```
!go       use one banked swap
!swaps    check how many you have left
```

Both are renameable under **Settings → Banked swaps**. They just have to differ
from each other — the app won't save a pair that collides, because it checks for
a spend first and an identical pair would leave the balance check dead.

**The app answers in chat**, threaded under the message that asked, so viewers
get a straight reply:

```
Viewer   !swaps
You      ↳ You have 3 banked swaps - type !go to use one.
```

Replies come from your own account — there's no bot to set up and no second
login. Untick **Reply in chat** to keep chat quiet; answers then appear over the
game instead, which is also what happens automatically if you haven't granted
chat permission.

Each viewer gets at most one reply every 15 seconds, so nobody can turn the app
into the loudest thing in your chat.

Bigger gifts are worth a little more than their parts: **every 5 gifted subs
earns one bonus swap**, so a 5-sub bomb is worth 6, a 20-sub bomb 24, and a
19-sub bomb 22. It counts whole blocks within a single gift, so two separate
3-sub gifts earn no bonus but one 6-sub gift does. Set **Gift bonus every** to 0
to turn it off.

The same applies to bits: at the default 100 bits per swap, a 1000-bit cheer
swaps once now and banks nine for later. One purchase spreads across the whole
stream, and the person who paid stays part of the show long after their alert
has scrolled past.

## Channel points

Viewers can also redeem a swap with channel points. Tick **Let viewers redeem a
swap with channel points** under Settings, pick a name and a cost, and press
**Create / update on Twitch** — the app makes the reward on your channel for
you. Renaming or repricing it later is the same button.

**Points are refunded automatically** when a swap can't happen — you pressed
Stop, or the redeem rule is switched off. Nobody pays points for nothing. This
is the one thing channel points can do that bits and subs can't, and it's why
the app creates the reward rather than using one you made by hand: Twitch only
lets an app refund redemptions on a reward it created itself.

Your other channel point rewards are untouched — the app only ever acts on the
one it made.

A redemption is worth exactly one swap. It banks nothing and doesn't fill the
meter, because points come from watching rather than paying.

Two limits keep points from taking over, both adjustable on the Rewards tab:

| Setting | Default | |
|---|---|---|
| Seconds between | 10 | channel-wide, so redemptions can't pile up (0 = off) |
| Per viewer | 3 | how many each viewer gets per stream (0 = unlimited) |

Anyone turned away by either one **gets their points straight back**. "Per
stream" means per run of the app, so the counts start fresh each time you open
it — and **Test → Reset redemption limits** hands everyone their allowance back
without closing the window.

The price is set once, on the Rewards tab. The Swaps tab shows it but won't let
you edit it there, so the two can't drift apart.

> Channel points need an **Affiliate or Partner** channel. Without one, this
> section does nothing and the rest of the app is unaffected.

Under **Settings → Banked swaps**:

| Setting | Default | |
|---|---|---|
| Bits per swap | 100 | how many bits earn one banked swap |
| Gift bonus every | 5 | +1 swap per this many gifted subs (0 = off) |
| Seconds between | 10 | per viewer, so nobody can drain their bank at once |
| Countdown | 3s | delay when a banked swap is spent |
| Spend command | `!go` | what viewers type to use one |
| Check command | `!swaps` | what they type to see their balance |
| Reply in chat | on | off means answers appear over the game instead |

There's no ceiling on a balance — swaps someone paid for are never discarded.
The **Seconds between** setting is what stops a big bank being dumped all at
once; it paces spending the same whether a viewer holds three or three hundred.

Balances survive closing the app — they're money someone already spent. **Test →
Clear banked swaps** wipes them if you need a fresh start. Untick the box at the
top of the panel to turn the whole thing off, in which case a gift bomb goes back
to being a single swap.

Anonymous cheers and anonymous gift bombs still fire their swap, but there's
nobody to bank the remainder to.

**Pacing.** Swaps still don't fire all at once — see below.

### Start / Stop, and chat-only mode

Two controls on the **Status** tab:

- **Stop / Start** — the big button. While stopped, bits and subs are still shown
  in the activity list but nothing swaps. Anything already queued is discarded, so
  starting again doesn't replay a backlog of old cheers.
- **"Also shuffle on the shuffler's own timer"** — untick it for **chat-only
  mode**: the game then swaps *only* when viewers cheer or sub. The app keeps this
  applied even if you restart BizHawk mid-stream.

Stop is per-session and always starts live; the timer tick-box is remembered.

### Swap timing

When the timer is on, BizHawk's setup window controls it. **Min/Max Swap Time**
is in **seconds**:

| | |
|---|---|
| Default | **20** min, **100** max |
| Maximum | 9,999,999 seconds (~115 days) — anything higher is clamped |
| Minimum | none enforced, but don't go below ~5s (see below) |

Before each swap the shuffler picks a random delay between min and max, so 20/100
means "somewhere between 20 and 100 seconds". Set both to the same number for a
fixed interval.

- **Don't set it to 0.** Nothing stops you, but `0` means the shuffler swaps
  *every single frame* — it will thrash savestates and lock up. Every swap writes
  a savestate and reloads a ROM, so a few seconds is the practical floor.
- Entering them backwards is fine — the shuffler sorts them, so 100/20 becomes
  20/100. Leaving a box blank falls back to the defaults.
- **Any swap resets the timer**, including one a viewer triggered. So a cheer
  buys a fresh full interval on the new game rather than landing on a countdown
  that was nearly finished.

### On-screen credit

When a viewer causes a swap, their name appears over the game for **4 seconds**
in the bottom-right corner, on a solid dark panel with a purple border:

```
                                    ┌──────────────────────────────┐
                                    │ Alice cheered 500 bits       │
                                    └──────────────────────────────┘
```

Timer swaps show nothing — only swaps somebody actually caused get a caption.

If the rule has a countdown, the caption counts down first and the name stays up
for four seconds after the swap:

```
                                    ┌──────────────────────────────┐
                                    │ Bob subscribed - 3           │
                                    └──────────────────────────────┘
```

**It sizes itself to your setup.** The text scales with the game picture, so it
looks the same whether you're playing a Game Boy at 1x in a small window or a SNES
fullscreen on a 4K monitor — and it re-checks every frame, so resizing the window,
changing the zoom or going fullscreen mid-stream just works.

Tweak it in BizHawk's **Plugins → Twitch Shuffler** window: turn it off, change the
duration, move it to any of the four corners, set a fixed **Text size** (0 means
auto), or turn the countdown off while keeping the caption. Long names are trimmed
so the panel can't run off the edge, even on a Game Boy's 160px screen.

### What if several people trigger a swap at once?

They queue — they don't rapid-fire, and none are lost. Four subs from four people
arriving together become four separate swaps released one every **5 seconds**
(Settings → Pacing).

This spacing isn't cosmetic. The shuffler schedules swaps by moving a single
timer, so four swaps fired in the same frame would collapse into **one** and the
other three would silently vanish. Spacing them out is what makes a run of
triggers produce a run of swaps chat can actually watch.

A swap with a countdown isn't finished when it's queued — it lands a few seconds
later — so the gap is measured from when it actually swaps, not when it was
scheduled. A 3-second countdown plus a 5-second gap means 8 seconds until the
next one.

Past 10 queued swaps the rest are dropped, so a burst doesn't leave the shuffler
swapping for four minutes after chat has moved on. Both numbers are adjustable.

### Using your existing ROM folder

**Settings → Games to shuffle** takes any folder on your machine, so you don't have
to copy or move your ROM library. It shows a live count of what it found, and
**Clear** goes back to the shuffler's own `games\` folder.

Your ROM folder is only ever read from — savestates and the shuffler's cached game
list stay inside the `shuffler\` folder, so nothing gets written next to your ROMs.

The shuffler reads this setting **once, when it starts**, so change it before hitting
Launch Shuffler. If you change it while BizHawk is open, the app reminds you to
restart it.

### For OBS

The shuffler already writes `shuffler\output-info\current-game.txt` and friends.
TwitchShuffler adds two more text sources you can put on stream:

| File | Contents |
|---|---|
| `twitch-meter.txt` | `13/25` — progress toward the next meter swap |
| `twitch-tokens.txt` | the top five banked-swap balances, one `Name: 4` per line |

---

## Notes and limits

- **Silent resubs don't fire anything.** If a viewer's sub auto-renews without them
  clicking "share my resub", Twitch sends no event at all. Nobody can see those —
  it isn't a bug in this app.
- **Gift subs are counted once, from the gifter.** Twitch also sends a separate
  event for each recipient; those are deliberately ignored so a 20-sub bomb counts
  as one gift event of 20, not 21 separate triggers.
- **Upgrading from a version before banked swaps? Log out and back in.** Reading
  and writing chat need permissions your existing login doesn't have, and Twitch
  only grants them on a fresh sign-in. Everything else keeps working meanwhile;
  the app says so in the activity list if this applies to you.
- **Replies come from your own account, not a bot.** They appear in chat as you.
  Twitch also blocks two identical messages in a row, so an occasional reply may
  not appear — the app logs it rather than retrying.
- **`twitch_shuffler_config.json` holds your Twitch login token.** Don't share it,
  don't put it in a screenshot, don't commit it. If it leaks, click **Log out** in
  the app and disconnect the app at
  [twitch.tv/settings/connections](https://www.twitch.tv/settings/connections).
- Only one BizHawk + shuffler at a time per copy of the app.

## Troubleshooting

| Symptom | Cause |
|---|---|
| `run-shuffler.bat` says it can't find EmuHawk.exe | You don't need that file — use **Launch Shuffler** in the app instead. The `.bat` only works if the folder sits inside your BizHawk directory. |
| *Shuffler: folder not found* | Settings tab → *Shuffler folder* isn't pointing at the folder with `shuffler.lua`. |
| *Shuffler: not running* | The shuffler isn't started, or the **Twitch Shuffler** plugin isn't ticked in its Plugins window. |
| *Listening: not listening* | Not logged in to Twitch, or the login expired — click **Connect Twitch** again. |
| Events show up but nothing swaps | Check the pacing settings; also check the **Activity** list for `could not reach the shuffler`. |
| Nothing at all | **Test** tab → **Open log file**. Everything, including crashes, goes to `twitch_shuffler.log`. |

---

## License

Free to use, all rights reserved; see [LICENSE.txt](LICENSE.txt). Bundles
[BizHawk Shuffler 2](https://github.com/authorblues/bizhawk-shuffler-2) by authorblues,
which stays MIT (see `shuffler/LICENSE`). Full credits in [CREDITS.txt](CREDITS.txt).
