# Christmas Mode

Christmas Mode dresses up the doorbell for the holidays. When someone rings, you hear Jingle Bells instead of the ding-dong, and the bell on your screen gets snow, a string of lights and a gold bell.

It comes on by itself from 1 to 26 December. You can switch it on or off in the bell's panel at any time.

![The doorbell ringing in Christmas Mode: a gold bell, "Ho ho ho!", twinkling lights along the top of the card and snow falling behind it](../screenshots/christmas-ring.gif)

## What changes

Six things change; everything else, including the camera picture and the countdown, works as always.

![The same ring side by side: the normal bell with "Ding dong!" on the left, the Christmas bell with lights, snow and "Ho ho ho!" on the right](../screenshots/christmas-before-after.png)

| | Normal | Christmas Mode |
|---|---|---|
| Chime | Ding-dong, 2.9 s | Jingle Bells chorus over sleigh bells, 3.8 s |
| Title | Ding dong! | Ho ho ho! |
| Line under the title | One of 8 doorbell phrases | One of 8 Christmas phrases, such as "Could it be Santa?" |
| Bell | Your theme's accent colour | Gold |
| Around the card | Dark backdrop | Snow falling behind the card, and red, green, gold and blue lights along its top edge |
| Bar icon | Bell | Christmas tree |

Snow falls behind the card, never over the camera picture, so you can still see who is at the door. With animations turned off (`omarchy toggle animations`) there is no snow and the lights stay lit instead of twinkling.

The lights hang from the card's top edge, one bulb per curve of the wire, and the bell turns gold:

![Close-up of the string of red, green, gold and blue lights above the gold bell](../screenshots/christmas-lights.png)

In the bar, the bell becomes a Christmas tree while the doorbell is listening:

<img src="../screenshots/christmas-bar-icons.png" alt="The bar icon: a bell normally, a Christmas tree in Christmas Mode" width="420">

## When it is on

Christmas Mode is on from 1 to 26 December, with nothing to set. The switch *Christmas Mode* in the bell's panel turns it on or off by hand, and that choice holds until the next automatic change on 1 or 27 December. So a Christmas you turned it off still comes back next year.

| Date switched | To | It stays that way until | After that |
|---|---|---|---|
| 30 November | On | 1 December | On by itself through 26 December |
| 10 December | Off | 27 December | Off, and on again from 1 December next year |
| 28 December | On | 1 December next year | On by itself through 26 December |

## Try it

A test ring shows the whole thing in a few seconds, without anyone at the door.

1. Click the bell in the bar and switch on *Christmas Mode*, under the list of doorbells. The bell in the bar turns into a Christmas tree.
2. Middle-click the tree, or run `omarchy-shell davycardinaal.eufy-doorbell ring` in a terminal.
3. Press Esc or click anywhere to close the bell.

A test ring shows the live view but no snapshot: eufy only sends the snapshot with a real press.

## How it is made

Everything ships with the plugin: no downloads, no network, and nothing that runs while the bell is closed.

- **The jingle** is synthesized, not recorded: the chorus of Jingle Bells (James Lord Pierpont, 1857, public domain) as 14 bell strikes, each built from six partials with a slight detune for a real bell's shimmer. Sleigh bells are short bursts between 4.5 and 9.5 kHz on every beat. It plays at -16.8 LUFS, as loud as the ding-dong.
- **The snow** is Qt Quick Particles. A burst fills the screen the moment the bell opens; after that, flakes keep falling from the top and drift sideways.
- **The lights** are a wire drawn on a canvas, sagging between hooks, with a bulb at the bottom of each curve. Two sets of bulbs take turns glowing on the same 1.8-second beat as the rings around the bell.
- **The setting** lives in the plugin's bar entry in `~/.config/omarchy/shell.json` as `christmas` (on or off) and `christmasUntil` (the date the choice expires). Without those keys, the date alone decides.

The chime in sound: the bell strikes are the bright lines in the lower half, the sleigh bells the speckles above them.

![Spectrogram of the Christmas chime with the lyrics under each bell strike: "Jingle bells, jingle bells, jingle all the way"](../screenshots/christmas-jingle.png)
