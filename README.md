# FO3DS: Fallout 3 on the New Nintendo 3DS

**A work in progress. Nothing is released yet, and there is nothing to download.**

FO3DS plays *Fallout 3* on a **New Nintendo 3DS / New 3DS XL / New 2DS XL**. It is an engine written for the 3DS,
together with a converter that turns **your own, legally obtained copy of Fallout 3: Game of the Year Edition**
(GOG's is the one it is built against) into a game you install on your own console.

This page is here so people know the project exists: if you were thinking of doing the same, this is where it is
being done, and help is welcome (see [Getting involved](#getting-involved)). The source is kept private until the
first release.

![Megaton, from the top of the crater](screenshots/megaton.png)

## What works today

Played on a New 3DS XL, at 400 x 240 on the top screen, with the 3D slider:

- **Vault 101, the Wasteland outside it and Megaton.** The town has all 17 of its interiors, and the gate swings open
  as you walk up to it.
- **Character creation.** Name, S.P.E.C.I.A.L., tag skills, and the face and hair editor with a camera you turn with
  the C-stick.
- **Combat.** Guns, melee and **VATS**: per-limb hit chances, action points, slow-motion kill cams and critical hits.
  Limbs can be crippled, on you and on enemies.
- **The Megaton people.** They keep their daily schedules and talk to you in Fallout 3's dialogue view. Speech checks,
  quest stages and quest markers work.
- **Systems.** Bartering, repair, merchant repair, radiation, Stimpaks, perks, levelling up, the day/night cycle, and
  Wait.
- **The Power of the Atom.** Megaton's bomb quest can be played through by disarming it.
- **A Pip-Boy on the bottom screen.** The touch screen is the Pip-Boy: stats, items and data.
- **Controls.** The buttons are where the Xbox 360's are.

Not done yet:

- the opening of the game: birth, childhood and the G.O.A.T.
- voiced lines
- most of the Capital Wasteland beyond the area around Megaton
- lockpicking and terminals

## Screenshots

These are captured from the converted game. Fallout 3's art in them belongs to Bethesda.

| | |
|---|---|
| ![Character creation: the face and hair editor](screenshots/race-menu.png) | ![Talking to Lucas Simms](screenshots/talk.png) |
| ![VATS](screenshots/vats.png) | ![VATS's slow-motion camera](screenshots/vats-cam.png) |
| ![Megaton's streets](screenshots/megaton-street.png) | ![The Capital Wasteland](screenshots/wasteland.png) |
| ![The bomb in Megaton](screenshots/bomb.png) | ![The Pip-Boy on the touch screen](screenshots/pipboy.png) |

*Captured in the [Azahar](https://azahar-emu.org/) emulator, at twice the 3DS's resolution. Shots from real hardware
will follow.*

## How it will work at release

No game content will ever be distributed. You bring the game:

1. **You need:**
   - a New 3DS, New 3DS XL or New 2DS XL with custom firmware (an original 3DS doesn't have the memory)
   - **Fallout 3: Game of the Year Edition**, installed on a Windows PC (the GOG edition is recommended)
2. **Convert it.** The converter reads your install without changing it, and writes the 3DS's version of the game
   elsewhere on your PC.
3. **Build the CIA.** It packs the engine and your converted data into a CIA, which you install with FBI.

The release will ship only the engine and the converter, under the GPL (see [Credits and license](#credits-and-license)).
The CIA you build contains copyrighted material from your own copy of the game: it is for your console only. Never
share or upload it.

## Legal

- FO3DS is an unofficial fan project. It is not affiliated with or endorsed by Bethesda Softworks, ZeniMax Media or
  Microsoft. *Fallout* is a trademark of ZeniMax Media Inc.
- This repository holds no game files: no ESM, BSA, meshes, textures, audio or converted data.
- To play, you need your own legally purchased copy of Fallout 3: Game of the Year Edition.

## Getting involved

If you want to help, test on hardware once there is something to test, or just ask about it:

- open an [issue](https://github.com/PatrickWalshCreates/FO3DS/issues) or a [discussion](https://github.com/PatrickWalshCreates/FO3DS/discussions) on this repository.

Useful skills include 3DS homebrew (citro3d, PICA200), Gamebryo/NIF formats, Fallout 3 scripting, and testing on real
hardware.

## Credits and license

FO3DS is built on [MW3DS](https://github.com/3ds-conspiracy/mw3ds) by 3ds-conspiracy, a Morrowind engine for the 3DS,
and is licensed like it under the **GNU General Public License v3**. The source will be published under that license
at release.
