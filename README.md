# Mocap Studio for Windows

Turn a video of one person into a motion you can edit, preview and play in VR HOT. Studio processes your footage on your PC.

**[Download Community Beta 7.4 for Windows x64](https://github.com/Beadle1011/MocapStudio-Releases/releases/download/v0.1.0-beta.7.4/MSb7.4.zip)** · [SHA-256](https://github.com/Beadle1011/MocapStudio-Releases/releases/download/v0.1.0-beta.7.4/MSb7.4.zip.sha256) · [Release notes](https://github.com/Beadle1011/MocapStudio-Releases/releases/tag/v0.1.0-beta.7.4) · [All releases](https://github.com/Beadle1011/MocapStudio-Releases/releases)

**You no longer need to install Living Actor separately.** The `MSb7.4.zip` download includes PhotoBooth preview.22, FluidPools 1.6.4, the MelonLoader 0.7.3 x64 archive and Personality Lab service for Control. Use **Setup → 4 Export and preview** to install the mod and, if you want AI or speech, connect the service. First-time mod installation is optional.

> **Coming from Living Actor?** Stop the old Personality Lab before switching. Start VR HOT normally through Steam in desktop or VR mode. An old Living Actor shortcut can put its older DLL back every time you launch. Retire that shortcut. If you must use an older launcher, add `-SkipInstall` to its command.

## What's new in Beta 7.4

**Creator Tools** lets you export static rooms, props and skyboxes from Unity. In **Setup.exe → 1 Install**, choose **Creator Tools** for the files or **Creator guide** for the walkthrough. Both work directly from the extracted ZIP.

**[Download Creator Tools only](https://github.com/Beadle1011/MocapStudio-Releases/releases/download/v0.1.0-beta.7.4/Creator-Tools-7.4.zip)** · [SHA-256](https://github.com/Beadle1011/MocapStudio-Releases/releases/download/v0.1.0-beta.7.4/Creator-Tools-7.4.zip.sha256)

For the standalone download, extract the ZIP and open `Creator Tools/CREATOR_GUIDE.html`. The exporter is in the adjacent `Editor` folder. You can skip Setup.

1. Copy `tools\Creator Tools\Editor\PhotoBoothRoomExporter.cs` into `Assets\Editor` in your Unity project. Match the game’s Unity version. We tested 6000.3.18f1.
2. Select a saved prefab or skybox material in the Project window and use the **PhotoBooth** menu to export it.
3. In Control, open **Scene → Custom rooms** and import the ZIP. Select the imported room to load it, or use **Props, walls & sky** for individual objects and skies.

The Studio player and game mods are unchanged from Beta 7.3. If you already have that version, you can use the Creator Tools folder directly without reinstalling the mods.

## Features from Beta 7.3

- **Remove motions from the right place.** In **My motions**, choose **Select** to move several search results to **Trash**. In **In game**, remove your imported copy and recover it under **Removed**. You can also right-click an imported motion on the timeline. These are separate actions. Your source video or FBX stays in place, and built-in game animations are protected.
- **Give a character the lead.** In **Control → AI & voice → Character setup**, pause the character, enable **Lead sometimes**, allow speech and movement, save and start again. The character can start a conversation, turn toward you or choose a short solo clip during a lull. After two unanswered remarks, the character waits. You can keep a restricted clip list or enable full search.
- **See expressions during conversation.** Characters can smile, blink, raise their eyebrows or gesture as they speak. For a direct test, address one running character and try “wave with your right hand”, “open your mouth” or “close your mouth”. Manual playback and lip sync keep priority. Lab also checks the character binding again when the game reconnects.
- **Try FluidPools 1.6.4.** Drops shrink as they leave a trail, catch on edges and fall into pools. The stream follows its source. Objects displace stored liquid, faster motion increases outflow, and a sealed opening holds it in. Press **Ctrl+Shift+Backspace** to clear the effect. To disable it, close VR HOT and set `Enabled = false` under `[PhotoBoothFluidPools]` in `UserData/MelonPreferences.cfg`.
- **Customise the swallow sound.** Open **Voice Studio → Swallow SFX** to listen, change volume, mute or restore the built-in gulp. For your own sound, use **Create voice → Single excerpt**, trim to 0.1–3 seconds, click **Save sound**, then choose **Use clip** in **Swallow SFX**. Each character plays the sound once when swallowing liquid. Changes apply on the next swallow and persist with Studio closed. No voice profile is needed.

**Verify the game mods.** Close VR HOT before upgrading. Setup updates recognised builds and adds FluidPools to a supported PhotoBooth installation if missing. It preserves unknown builds. To install the mods for the first time or deliberately replace different DLLs, use **Install bundled game mod** on step 4. Refresh Control and look for **v0.2.0-preview.22** beside the title. Look for **PhotoBooth Fluid Pools v1.6.4** in `MelonLoader/Latest.log`.

## Features from Beta 7.2

- **Find animations in chat.** In **AI & voice**, pause the character, enable **Search all playable solo animations for this character**, save and start the character again. Select one character in Control. Ask for a move such as “kneel down” or “play Slow dance”. The setting includes native game animations and installed solo mocap clips. The original selection becomes a favourites list. Leave full search off to keep a restricted list.
- **Describe animations.** Load the character in a scene and click **Describe animations** in **AI & voice**. The game plays each solo clip on a hidden rig and measures posture, transitions and joint movement. Search those descriptions or open **Map for AI** to review them. Add your own notes to explain the intended use. Scan again when you change the library. The resulting index stays on your PC. The model receives descriptions of shortlisted clips when it chooses a motion.
- **Replay by reference.** After a request, “play it again” can refer to the same character’s recent clip. If the reference is unclear, the character can ask which move to use.
- **Adjust speed during playback.** Try “faster”, “slower”, “normal speed” or “1.5x” while the character's own animation is playing. The range is 0.1× to 2×. Manual and paired playback stay under their own controls. The game must confirm a change before Control reports success.
- **Follow the conversation.** Control combines recent saved turns with game subtitles, joins split replies and lets you jump back to the latest line. Personal follow-ups encourage new details. Audio without text cannot appear in the transcript.
- **Reimport split-bone FBXs.** The preview and export paths preserve separate pelvis and upper-neck animation. Rebuild old exports from the original FBX to pick up these channels. A static bone track stays static.
- **Manage motions and updates.** Find the running version in Import & library. Move a motion to Trash and restore it later. This leaves original files and installed game copies alone. Setup can retry an interrupted update.
- **Game stability.** Control backs off while the game is busy. Appearance loading checks for missing optional meshes. These changes do not establish the cause of every freeze, shading issue or crash.

The search uses each actor's catalog, clip names and descriptions. Give unclear imports a descriptive name. The model can decline or find no match. Solo playback controls one actor. A matching animation cannot change clothing or guarantee physical contact.

## Also included from Beta 7

- **Studio contacts** let you mark a time range, drag a target in 3D, rotate the hand and try the movement on a stand-in. Hand fitting and finger adjustments help keep contact as the character moves. Save a timeline to retain live targets. Flat clips cannot follow another character.
- **Control → Move → Align** lets you line up points, adjust In / Out by up to 100 mm and change hip height by up to 50 mm. Keep aligned follows the entry as it turns. The Extra depth limit is now 300 mm.
- **Player thrust range (T)** in Move sets the desktop player's travel to 30–150 mm each way. Cycle T steps through the four levels and off. Game default restores the original range. Physics affects the actual travel.
- **Preview calibration** reads joint and collision settings from your game. After preparing character preview, load one female NPC in VR HOT, choose **Calibrate physics** on Setup step 4 and reopen the motion. Repeat after game updates if secondary motion is missing.
- **Extra NPC playback** uses an isolated rig for native animations. Body collisions pause during that playback and resume on stop.

## Install or upgrade

Finish any captures, back up important work and close Studio, VR HOT and the old Personality Lab. If an update downloaded without installing, use the manual upgrade below.

- **Beta 6, 6.1, 7, 7.1, 7.2 and 7.3 users** can open the installed **Setup.exe → Check for updates**. Studio also checks daily at launch and asks before downloading. You can turn off these checks in Setup.
- **For earlier betas or manual updates**, use the ZIP above. Extract it to a separate short folder such as `C:\Mocap74`, run the new **Setup.exe**, select the existing Studio folder and choose **Upgrade Mocap Studio**. Use **Browse** if needed. Your projects, captures, settings and compatible models stay in place. Run **Check setup** after upgrading.
- **For a first install**, extract the entire ZIP to a short folder such as `C:\Mocap74`, run **Setup.exe** and choose a new installation folder. Follow [Capture from video](#capture-from-video) for the tools and models. Use **MSb7.4.zip** under Assets. GitHub’s automatic source archives do not contain the installer. Open `VIDEO_GUIDE.html` for the illustrated guide.

## Connect VR HOT and Control

1. In Steam, select **VR HOT → Manage → Browse local files**. Use the folder containing `VR HOT.exe`, including on a custom Steam drive. Leave the game files in place.
2. **Keep a working MelonLoader installation.** For a first install, extract the contents of `VRHOT-Mod/Prerequisites/MelonLoader-0.7.3-x64.zip` into the game folder so `version.dll` sits beside `VR HOT.exe`. Start the game once, let MelonLoader finish setup and close it. See `VRHOT-Mod/README.txt` for the .NET 6 Desktop Runtime, backup and rollback instructions.
3. In **Setup → 4 Export and preview**, choose the same folder. Close the game and click **Install bundled game mod** for a manual installation. Setup verifies both DLLs and backs up different versions under `UserData/PhotoBooth/InstallBackups`. Keep one copy of each mod. The SHA-256 hashes for `MelonPhotoBooth.dll` and `PhotoBooth.FluidPools.dll` are in `VRHOT-Mod/README.txt`.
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
