# Mocap Studio for Windows

Turn a video of one person into a motion you can edit, preview and play in VR HOT. Studio processes your footage on your PC.

**[Download Community Beta 4 for Windows x64](https://github.com/Beadle1011/MocapStudio-Releases/releases/tag/v0.1.0-beta.4)** · [All releases](https://github.com/Beadle1011/MocapStudio-Releases/releases)

Choose **MSb4.zip** under Assets. The automatically generated source archives only contain the files in this release repository.

Beta 4 adds right-click menus, snapping, looping, repeat and trim tools. For live mixing and saved performances, install the included mod and open **Layers** or **Timelines** in Control. See the [release notes](https://github.com/Beadle1011/MocapStudio-Releases/releases/tag/v0.1.0-beta.4) for shortcuts, optional voice requirements and a known secondary-physics issue.

## Before you start

- Use Windows 10 or 11 x64 with an NVIDIA GPU. Testing used an RTX 4060 with 8 GB of VRAM.
- Allow at least 40 GB of free space, plus room for Unity and your videos. Initial setup downloads several GB.
- The wizard helps you find Blender 4.5 LTS and FFmpeg. You also need an activated Unity Editor 6000.3.18f1 for game exports.
- Capture uses the public BlendCap source. No BlendCap purchase is required. You need access to [SAM 3D Body](https://huggingface.co/facebook/sam-3d-body-dinov3) through a Hugging Face account. The [MoGe model weights](https://huggingface.co/microsoft/moge-2-vits-normal) have non-commercial terms.
- Use your own VR HOT installation for character preview and in-game playback. The optional mod, MelonLoader archive and installation guide are in the download.

## Your first motion

1. Extract the whole ZIP into a short folder such as `C:\Mocap4`. Open `VIDEO_GUIDE.html` and run `Setup.exe`.
2. In **New capture**, choose 5–15 seconds of well-lit footage. Keep the performer's head, hands and feet in view. A steady camera and a continuous shot help.
3. Choose **Create motion** and follow progress in **Processing queue**. Open the result in **My motions** to review the body, face and speech.
4. For game playback, follow `VRHOT-Mod/README.txt` and choose **Install in VR HOT**.

## Feedback

[Report a problem](https://github.com/Beadle1011/MocapStudio-Releases/issues) with your Studio version, Windows version, GPU, the step that failed and the error message. Remove personal paths and access tokens from logs before posting. Private footage isn't needed.

This is an independent community beta. The Windows launchers are unsigned. The release page includes a SHA-256 checksum and details of the local checks.
