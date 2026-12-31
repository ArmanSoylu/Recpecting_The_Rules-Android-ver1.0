# Respecting the Rules (Android)

![GameMaker](https://img.shields.io/badge/GameMaker-000000?logo=gamemaker&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)

The Android version of my 2D [platformer](https://github.com/ArmanSoylu/Platformer-Project), made with GameMaker and played with touch controls.

## What is different from the PC version

- **Touch input:** on-screen buttons for left, right and jump, plus gestures on the player
- **Four levels** instead of three
- **More enemies:** two extra variants and a large one, each with its own death effect
- A wider 1366×768 interface

The menu, gun pickup, crates, signs, kill counter and save file work as in the PC version.

## Evaluation

- **Works well:** the project shows what a port really needs. Rules and levels carry over, but input has to be designed again.
- **Could be better:** movement mixes GameMaker's built-in speed (`hspeed`) with the project's own variables (`hsp`, `vsp`). Using only one of them would make movement and collisions more predictable.

## Run it

1. Open `Recpecting the Rules android.yyp` in GameMaker (saved with version 2023.6)
2. Set up the Android export (Android SDK, NDK and JDK)
3. Choose Android as the target and run it on a phone or an emulator

## Credits

Assets by Shaun Spalding.
