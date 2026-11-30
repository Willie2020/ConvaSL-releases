# ConvaSL — downloads

Auto-rigging, rig conversion and animation retargeting for **Second Life**.
Windows 10/11, 64-bit, no installation needed.

This repository only holds the published builds. The source code lives in a
private repository, so nothing here is source — just the signed release files.

| Markers placed automatically | Rigged: the SL skeleton inside the mesh |
|---|---|
| <img src="screenshots/01-markers.png" width="420" alt="ConvaSL with a human mesh loaded and joint markers placed on the chin, shoulders, elbows, wrists, groin, knees, ankles and toes"> | <img src="screenshots/02-rigged.png" width="420" alt="The Second Life skeleton drawn inside the rigged mesh"> |

Then the shape import and Second Life's own uploader, with the settings ConvaSL asks for:

<img src="screenshots/03-second-life-upload.png" width="520" alt="Second Life Upload Model dialog, Rigging tab, Include skin weight and Include joint positions ticked">

> [!IMPORTANT]
> **Which export do you need?**
> **Avatar — SL standard body** (the normal choice) uses SL's own skeleton: tick *Include skin weight* and leave
> *Include joint positions* **OFF**. Keep **Body proportions › Fit SL skeleton · no shape file** and nothing
> else is needed; the uploader preview and the in-world result match.
> Pick **Character's own · wear shape** only if the avatar must keep its exact proportions: *Orientation & size*
> → **Fit height** before rigging, then press **Shape .xml…** to save `<name>_shape.xml` next to the `.dae`, and
> import it in Firestorm (**Edit Shape → Import…**, **Save**).
> **Avatar — exact size** and **Animesh** carry joint positions: tick *Include skin weight*, *Include joint
> positions* and *Lock scale if joint position defined*; no shape file is needed.

## Download

**[Latest release →](https://github.com/Willie2020/ConvaSL-releases/releases/latest)**

1. Open the newest release and download **`ConvaSL-<version>-win64.zip`**.
2. Right-click the zip › *Extract All…* (don't run the exe from inside the zip).
3. Start **`ConvaSL.exe`**. On older PCs, or if you only see a black window,
   start **`ConvaSL_safe_mode.bat`** instead.
4. If Windows shows *"Windows protected your PC"*, click **More info › Run anyway**
   (the build is signed with a self-signed development certificate, so
   SmartScreen still reports an unknown publisher until a commercial
   certificate is used).

`README.txt` inside the zip is the full guide, from a quick start to advanced
details. Every release also ships `SHA256.txt`; the `.cer` file is the public
part of the signing certificate, so you can verify the signature yourself.

## Checking a download

```powershell
Get-FileHash .\ConvaSL.exe -Algorithm SHA256      # compare with SHA256.txt
Get-AuthenticodeSignature .\ConvaSL.exe           # SignerCertificate matches the .cer
```

## What it does

| Tab | Input | Output |
|---|---|---|
| **Auto-Rig** | Unrigged mesh in T- or A-pose (`.fbx`, `.glb`, `.gltf`, `.obj`), plus a quadruped beta | Rigged `.dae` for SL upload, or `.glb` |
| **Convert Rig** | Already-skinned character (Mixamo, VRoid/VRM, Ready Player Me, Unreal, Unity, Rigify…) as `.fbx`, `.glb` or `.gltf` | Rigged `.dae` / `.glb` with SL bone names and joint positions |
| **Retarget Anim** | `.bvh` (CMU, Mixamo, Rokoko, Plask, QAvimator…), `.fbx` or an animated `.glb` | SL-ready `.bvh` |

Also included: texture-safe polygon reduction for AI meshes, automatic mesh
repair, LOD files on export, PBR / Legacy material preview and in-SL shape
previews.

## What's new in 0.2.2

- **FBX opens directly** (binary and ASCII, FBX 6.1-7.7): skeletons, skinned
  meshes, materials, embedded textures and animation clips from Mixamo, Blender,
  Maya, 3ds Max, Rokoko, Unreal and Unity.
- **New floating interface**: the 3D view fills the window, with panels, a step
  list and a bottom dock over it. The Tab key hides the panels.
- **Avatar - SL standard body needs no shape file by default.** The character is
  fitted onto SL's own skeleton, so the uploader preview matches the result.
  *Body proportions - Character's own* still writes the optional `_shape.xml`.
- **Retargeting**: Face Forward, Turn result in 90 degree steps, and automatic
  left/right alignment from the source's hips and shoulders.
- Soft shadows in the viewport, plus clearer warnings in the console.

## Feedback

Bug reports and questions are welcome through the download repository's
*Issues* tab. Please say which version you used (it is shown in the window
title) and attach the crash log from `%APPDATA%\ConvaSL\crash.log` if the app
closed on its own.
