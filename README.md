# Pillion for Hero motorcycles in Colombia

Google Maps turn-by-turn and calls on your Hero motorcycle's console. Free, open source, no servers.

An adaptation for the Hero motorcycles sold in Colombia, based on
[Pillion](https://github.com/nisabmohd/pillion) by Mohd. Nisab. Credit for the original app is theirs.

> **Unofficial. Not affiliated with Hero MotoCorp or Hero Colombia.** Provided as is, without warranty.
> Keep your eyes on the road.

> **Work in progress.** Not confirmed to work on motorcycles sold in Colombia yet. The Xpulse 200 4V connects,
> but its console doesn't show turns so far. The original app was tested only on the Xpulse 210.

## Motorcycles

| Motorcycle | Status |
|---|---|
| Xpulse 200 4V | Testing: connects, console shows nothing yet |
| Other Hero bikes with a Bluetooth console | Not tested |

A Bluetooth console doesn't always show turns: some models only show calls and messages.

## Changes from the original
Modified since 2026-12-15, starting from commit `5e7bc6b`:

- Spanish translation of the app.
- Reads Google Maps turns in Spanish as well as English.
- Pairing lists every nearby Bluetooth device with a name when no console is recognised.
- Diagnostic log, in the `dev` build only.

## How it works
1. Start a route in Google Maps (or from Pillion's Home / Work / Recent).
2. Pillion reads Google Maps' turn notification and sends each turn to your bike over Bluetooth.
3. Calls show on the console. If your bike supports it, answer or reject with the handlebar switch.

No internet permission, no account, no ads. Nothing leaves your phone on its own.

## Install
This adaptation has no published APK yet: build it from source. On Android 13+, allow **restricted settings**
for Pillion (App info → ⋮) so it can read Google Maps turns.

## For contributors
Android app in Kotlin and Compose.

- Build: `./gradlew :app:assembleFossDebug` (`foss` = public app, `dev` = same + console bench).
- Check: `./gradlew test lint`

What helps most is trying it on a Hero sold in Colombia and reporting the model, the year and what the console
showed. Check the `ride-…` log before sharing it: it may include streets on your route and names of callers.

## Licence and credits
[GPL-3.0](LICENSE), same as the original project: [nisabmohd/pillion](https://github.com/nisabmohd/pillion).

Fonts: Racing Sans One, Inter, Rajdhani (OFL). Icons: Solar by 480 Design (CC BY 4.0).
