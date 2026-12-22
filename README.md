

https://github.com/user-attachments/assets/26f09a22-4511-4ef5-b703-3c15ee5fb1e3

<img width="1920" height="2560" alt="photo_2026-12-22_17-14-51" src="https://github.com/user-attachments/assets/6b321a4d-a567-429c-a19a-86dbaeb0bf93" />


# Sony a5000 DOOM (DoomCam Port)

A port of classic **DOOM** (`doomgeneric`) adapted specifically for the **Sony α5000 (ILCE-5000)** camera, based on [EfelerGibi/A6000-DOOM](https://github.com/EfelerGibi/A6000-DOOM).

## What was changed for Sony a5000

Because the Sony a5000 lacks the top mode dial and extra physical buttons (`AEL`, `C1`, `Fn`) found on the Sony a6000, the input mapping in `DoomActivity.java` was modified:

- **Control wheel rotation** (`SC_DIAL_L` / `SC_DIAL_R`) now **turns the camera left and right** (with corrected direction) instead of cycling weapons.
- **Play (`▶`)** and **Movie (`●`)** buttons are mapped to **Use / Open doors (`K_USE`)** in addition to the center button.
- Unmapped camera keys are safely consumed so the camera UI does not accidentally close the game.

## Controls on Sony a5000

| Camera Button | Action in DOOM |
| :--- | :--- |
| **Control Wheel (Rotate)** | Turn Left / Right |
| **D-Pad Up / Down** | Move Forward / Backward |
| **D-Pad Left / Right** | Strafe Left / Right |
| **Shutter Button (Full press)** | Fire |
| **Center Button / `PLAY` / `MOVIE`** | Open Doors / Use / Confirm |
| **Trash / `SK2` Button** | Game Menu / Back (`ESC`) |
| **`MENU` Button** | Exit DOOM |

## Installation

1. Install **OpenMemories: Tweak** (or any PMCA app installer) on your Sony a5000 using [Sony-PMCA-RE](https://github.com/ma1co/Sony-PMCA-RE).
2. Download **`DoomCam_a5000.apk`** from the [Releases](https://github.com/darkveil666/Sony-a5000-DOOM/releases) page and install it via USB (`pmca-gui`) or over Wi-Fi (`adb install DoomCam_a5000.apk`).
3. Copy a valid **`doom1.wad`** (classic shareware ~4.2 MB or `freedoom1.wad` renamed to `doom1.wad`) to the **root of your SD card**.
4. Open `MENU` → `Application` → `Application List` → **DoomCam** on your camera.

> **Note:** Audio is not supported due to Sony PMCA / Android 2.3 hardware limitations. Always exit the game using the **`MENU`** button (otherwise the background process stays frozen and requires removing the battery for 5 seconds before the next launch), and turn off Wi-Fi in *OpenMemories: Tweak* before powering off the camera.

## Building from Source

Run `./setup.sh` once on Linux/WSL to download the Android NDK and build tools, then build with:

```bash
JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64 ./build.sh
```

## Credits

- Original Sony camera port by [EfelerGibi/A6000-DOOM](https://github.com/EfelerGibi/A6000-DOOM)
- [doomgeneric](https://github.com/ozkl/doomgeneric) by ozkl
- [Sony-PMCA-RE](https://github.com/ma1co/Sony-PMCA-RE) by ma1co
