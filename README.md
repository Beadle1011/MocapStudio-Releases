# Mocap Studio for Windows

Turn a video of one person into a motion you can edit, preview and play in VR HOT. Studio processes your footage on your PC.

**[Download Community Beta 7.1 for Windows x64](https://github.com/Beadle1011/MocapStudio-Releases/releases/download/v0.1.0-beta.7.1/MSb7.1.zip)** · [SHA-256](https://github.com/Beadle1011/MocapStudio-Releases/releases/download/v0.1.0-beta.7.1/MSb7.1.zip.sha256) · [Release notes](https://github.com/Beadle1011/MocapStudio-Releases/releases/tag/v0.1.0-beta.7.1) · [All releases](https://github.com/Beadle1011/MocapStudio-Releases/releases)

**You no longer need to install Living Actor separately.** The `MSb7.1.zip` download includes the PhotoBooth game mod, MelonLoader 0.7.3 x64 archive and Personality Lab service for Control. Use **Setup → 4 Export and preview** to install the mod and, if you want AI or speech, connect the service. First-time mod installation is optional.

> **Coming from Living Actor?** Stop the old Personality Lab before switching. Start VR HOT normally through Steam in desktop or VR mode. An old Living Actor shortcut can put its older DLL back every time you launch. Retire that shortcut. If you must use an older launcher, add `-SkipInstall` to its command.

## What's new in Beta 7.1

**Studio upgrades now update an existing PhotoBooth mod.** Close VR HOT before upgrading. Setup checks the saved game folder, or the default Steam location if there is no saved choice. With MelonLoader in place, it backs up a recognised older DLL to `UserData/PhotoBooth/InstallBackups` inside the game folder and installs preview.14. If VR HOT was open, close it and reopen Studio or Setup to finish automatically.

Beta 7 already included preview.14. If you installed it, there’s nothing more to do. Setup leaves missing, current and unrecognised DLLs alone. Use step 4 for a first install or to replace a custom build yourself.

## Also included from Beta 7

- **Studio contacts** let you mark a time range, drag a target in 3D, rotate the hand and try the movement on a stand-in. Hand fitting and finger adjustments help keep contact as the character moves. Save a timeline to retain live targets. Flat clips cannot follow another character.
- **Control → Move → Align** lets you line up points, adjust In / Out by up to 100 mm and change hip height by up to 50 mm. Keep aligned follows the entry as it turns. The Extra depth limit is now 300 mm.
- **Player thrust range (T)** in Move sets the desktop player's travel to 30–150 mm each way. Cycle T steps through the four levels and off. Game default restores the original range. Physics affects the actual travel.
- **Preview calibration** reads joint and collision settings from your game. After preparing character preview, load one female NPC in VR HOT, choose **Calibrate physics** on Setup step 4 and reopen the motion. Repeat after game updates if secondary motion is missing.
- **Extra NPC playback** uses an isolated rig for native animations. Body collisions pause during that playback and resume on stop.

## Install or upgrade

Finish any captures, back up important work and close Studio and VR HOT.

- **Beta 6, 6.1 and 7 users** can open the installed **Setup.exe → Check for updates**. Studio also checks daily at launch and asks before downloading. You can turn off these checks in Setup.
- **For earlier betas or manual updates**, use the ZIP above. Extract it to a separate short folder such as `C:\Mocap71`, run the new **Setup.exe**, select the existing Studio folder and choose **Upgrade Mocap Studio**. Use **Browse** if needed. Your projects, captures, settings and compatible models stay in place. Run **Check setup** after upgrading.
- **For a first install**, extract the entire ZIP to a short folder such as `C:\Mocap71`, run **Setup.exe** and choose a new installation folder. Follow [Capture from video](#capture-from-video) for the tools and models. Use **MSb7.1.zip** under Assets. GitHub’s automatic source archives do not contain the installer. Open `VIDEO_GUIDE.html` for the illustrated guide.

## Connect VR HOT and Control

1. In Steam, select **VR HOT → Manage → Browse local files**. Use the folder containing `VR HOT.exe`, including on a custom Steam drive. Leave the game files in place.
2. **Keep a working MelonLoader installation.** For a first install, extract the contents of `VRHOT-Mod/Prerequisites/MelonLoader-0.7.3-x64.zip` into the game folder so `version.dll` sits beside `VR HOT.exe`. Start the game once, let MelonLoader finish setup and close it. See `VRHOT-Mod/README.txt` for the .NET 6 Desktop Runtime, backup and rollback instructions.
3. In **Setup → 4 Export and preview**, select that same game folder. For a first install or manual replacement, close VR HOT and click **Install bundled game mod**. Setup backs up a different `Mods/MelonPhotoBooth.dll` before replacing it. Clicking again leaves a matching DLL alone. Keep one copy of the mod. The bundled DLL’s SHA-256 starts with `6b7393a3d998`. The full hash is in `VRHOT-Mod/README.txt`.
4. **Character preview** — After completing capture setup, click **Prepare character preview**, then **Check setup**. This uses Studio’s Python to prepare the local character reader.
5. **Optional AI and speech** — Choose **Connect AI and voice** once. It links Control to the included Personality Lab and backs up an older connection. Keep Studio installed. Start VR HOT normally, enter a scene and open [PhotoBooth Control](http://127.0.0.1:12135/control) on the game PC. Choose **Start voice service**. Configure a model or provider for AI conversations. Manual animation playback and timeline editing work without this service.

### Game preview unavailable (404)

If imported motions play but the Game tab cannot load the motion catalogue, close VR HOT, click **Install bundled game mod** on step 4 of Setup, then launch through Steam. Load a scene with a main female NPC and click **Game → Refresh** in Studio. If it keeps happening, check that the shortcut you used did not reinstall an older DLL. Reinstalling Python will not repair a missing game API.

## Capture from video

- Use Windows 10 or 11 x64 and an NVIDIA GPU. Testing used an RTX 4060 with 8 GB of VRAM. Allow at least 40 GB of free space plus room for Unity and your videos.
- Point Setup to Blender 4.5 LTS and FFmpeg. On **AI models**, install the capture runtime, which sets up its own Python 3.12.9. Once you have model access, use a Hugging Face read token in Setup to download the models. Initial setup downloads several GB. Game exports require an activated Unity Editor 6000.3.18f1.
- Capture uses public BlendCap source. No BlendCap purchase is required. Request [SAM 3D Body access](https://huggingface.co/facebook/sam-3d-body-dinov3) with your own Hugging Face account. [MoGe model weights](https://huggingface.co/microsoft/moge-2-vits-normal) have non-commercial terms. See `THIRD-PARTY.txt` in the ZIP.

Choose **+ Import → New capture → Choose a video or animation**. Start with 5–15 seconds of steady footage showing the performer’s head, hands and feet. Select **Create motion**, follow **Processing queue**, then open **My motions** to review it. Use **Install in VR HOT** for game playback. The optional desktop duet has separate requirements in `NPC-Duet/README.txt`.

## Feedback

[Report a problem](https://github.com/Beadle1011/MocapStudio-Releases/issues) with your Studio version, Windows version, GPU, launch method and exact error. Remove personal paths and access tokens from logs. Private footage isn't needed.

This independent community beta is unsigned. Check the ZIP against the published SHA-256 before running it.
