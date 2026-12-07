# OBS: one click, three files

Press **Start Recording** once in OBS and get three videos of the same take:

| File | What is in it | What it is for |
|---|---|---|
| **Combined** | Your screen with your face on top | Push it out as it is |
| **Screen file** | Only the screen | Editing |
| **Face file** | Only your camera | Editing |

All three carry your voice and start within a fraction of a second of each other, so they are easy to line up in an editor.

It costs nothing: [OBS Studio](https://obsproject.com/) and one free plugin. No fancy software. I teach on camera, and I wish I had known this sooner.

## The trick

**OBS has one recorder. It records whatever scene is live, and gives you one file.**

**A free add-on called [Source Record](https://github.com/exeldro/obs-source-record) lets you attach an extra recorder to any scene or source you choose.** Each extra recorder saves its own file.

So you attach two:

| Recorder | Attached to | File you get |
|---|---|---|
| OBS's own | The live scene: screen with your face on top | **Combined** |
| Extra recorder 1 | Your camera | **Face** |
| Extra recorder 2 | Your screen | **Screen** |

Then you set both extra recorders to **start and stop with the Record button**. That is why one click gives three files.

```mermaid
flowchart LR
    B[One click: Start Recording] --> R1[OBS's own recorder] --> C[Combined file]
    B --> R2[Extra recorder on the camera] --> F[Face file]
    B --> R3[Extra recorder on the screen] --> S[Screen file]
```

The add-on does not record everything by itself. It records only what you attach it to. In OBS, you attach it as a **filter**, so "add a filter" below means "attach a recorder".

**The whole setup in four lines:**

1. Install the add-on.
2. Make a scene with your camera, and a main scene with your screen and that camera scene on top.
3. Attach one recorder to the camera and one to the screen, both set to follow the Record button.
4. Stay on the main scene and press Start Recording.

You do this once. The details are below.

## Why three files?

A normal OBS recording glues your face onto your screen for good. If your head covers the one line that matters, you record again.

With three files:

- **Nothing to fix?** Upload the combined file. You are done.
- **Your face covers something?** Put the screen file down and move the face, shrink it, or hide it for those few seconds.
- **Want a short vertical clip?** Put the face file on top and the screen file below.
- **Want a full-screen face for the intro?** Cut to the face file, then back to the slides.

## Set it up once

I did this on Windows 11 with OBS 33.0.3, Source Record 0.5.0 and an NVIDIA graphics card. Names may differ a little in other versions.

Already have an OBS setup you care about? Close OBS and run this in PowerShell first. It puts a copy of your settings on the Desktop.

```powershell
Copy-Item "$env:APPDATA\obs-studio" "$([Environment]::GetFolderPath('Desktop'))\obs-studio-backup" -Recurse
```

### 1. Install the add-on

Close OBS. Download the Windows installer from the [Source Record releases page](https://github.com/exeldro/obs-source-record/releases), run it, and open OBS again.

### 2. Make two scenes

- **cam**: only your camera (and background removal, if you use it).
- **recording**: your screen or slideshow window, the **cam** scene on top of it, and your mic. This is the main scene, the one you stay on while recording.

To put one scene inside another: in Sources, click **+**, then **Scene**, then pick **cam**.

### 3. Attach a recorder to your camera

Right-click the **cam** scene, choose **Filters**, click **+** under Effect Filters, and pick **Source Record**. Name it `Face record`, then set:

| Setting | Value |
|---|---|
| Record Mode | **Recording**. This is the key setting: it makes this recorder start and stop with the Record button |
| Path | The folder your normal recordings go to |
| Filename Formatting | `face_%CCYY-%MM-%DD_%hh-%mm-%ss` |
| Rec Format | `mkv` |
| Different Audio | Ticked, **Track 1** (the same sound as the combined file) |
| Scale | **Not ticked** (see the problems below) |
| Video Encoder | Your graphics card's, for example **Hardware (NVENC, H.264)** |
| Rate Control and Bitrate | Constant, 6000 Kbps |

If the filter sits with others, such as background removal, keep it last in the list.

### 4. Attach a recorder to your screen

In the **recording** scene, right-click your screen or window source, choose **Filters**, and add Source Record again. Name it `Screen record`. Use the same settings, with the filename `screen_%CCYY-%MM-%DD_%hh-%mm-%ss`.

### 5. Test for 30 seconds

Record, talk, move around, change a slide, stop. Then **play all three files**. Check that each has a picture and sound. A file being there does not mean it is good: one of mine had perfect sound and a picture made of green and grey bands.

## Every time after that

1. Open the **recording** scene and check that the preview shows both your screen and your face.
2. Press **Start Recording**.
3. Press **Stop Recording**. Three files.

## Problems I hit, so you don't have to

**The face file was coloured bands and the screen file never appeared.**
I had ticked **Scale** in the filters to make the files 1080p. Unticking it in both fixed both. Make the files smaller afterwards instead.

**No screen file.**
Look at the source that has the filter. Mine was hidden in the scene, and it pointed at a monitor that was no longer plugged in. The filter has to be on the source you are really showing.

**The screen part was black.**
A Window Capture follows one particular window, and mine was set to a window that was no longer open. If you switch to another deck, start its slideshow, click the source, and pick the new window from the list.

**Presenting from a tablet or second screen.**
If that screen shows Presenter View, do not capture it, or your notes end up in the video. Capture the slideshow window instead.

**The sound was distorted.**
Turning down the OBS slider did not help, because the sound was already too loud when it left the camera. Turn it down at the camera or mic. Aim for your loudest moments at about -12 to -6 dB on the OBS meter, never 0.

**Noise removal did nothing.**
It was cleaning a different microphone from the one OBS was recording. Check that both point to the same mic, and leave only one mic unmuted in OBS, or your voice is doubled.

**HandBrake cut the edges off my slides.**
Slides with a black background look like black bars to its automatic crop. Set Cropping to **None** and check that the output says 1920x1080.

## Make the files smaller

My 15-minute take:

| File | Recorded | After compressing |
|---|---|---|
| Combined | 2.2 GB | 69 MB |
| Screen | 659 MB | 30 MB |
| Face | 659 MB | 148 MB |

The face file ends up the biggest because a person never stops moving, while a slide sits still and needs almost no data.

With [FFmpeg](https://ffmpeg.org/) installed, this makes a 1080p mp4 with no cropping:

```powershell
ffmpeg -i "input.mkv" -vf "scale=1920:1080" -c:v libx264 -preset fast -crf 22 -pix_fmt yuv420p -c:a copy -movflags +faststart "output.mp4"
```

It assumes a normal widescreen (16:9) recording. A lower `-crf` number means better quality and a bigger file. Your sizes will depend on your slides, your camera and your settings.

If you are going to edit, edit the original files and compress only the finished video. If your editor won't open mkv, use **File > Remux Recordings** in OBS. It makes an mp4 with no quality loss.

## Credits

- [OBS Studio](https://obsproject.com/), free and open source.
- [Source Record](https://github.com/exeldro/obs-source-record) by Exeldro, which does the real work here.

This repo is only the recipe. I worked it out with Claude Code while setting up my own recordings. It is not affiliated with OBS or Exeldro.

MIT licensed. Copy it, change it, send it on.
