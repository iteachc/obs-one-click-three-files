# OBS: one click, three files

Press **Start Recording** once in OBS and get three videos of the same take:

| File | What is in it | What it is for |
|---|---|---|
| **Combined** | Your screen with your face on top | Push it out as it is |
| **Screen file** | Only the screen | Editing |
| **Face file** | Only your camera | Editing |

All three carry your voice and start within a fraction of a second of each other, so they are easy to line up in an editor.

It costs nothing: [OBS Studio](https://obsproject.com/) and one free plugin. No fancy software. I teach on camera, and I wish I had known this sooner.

## Why three files?

A normal OBS recording glues your face onto your screen for good. If your head covers the one line that matters, you record again.

With three files:

- **Nothing to fix?** Upload the combined file. You are done.
- **Your face covers something?** Put the screen file down and move the face, shrink it, or hide it for those few seconds.
- **Want a short vertical clip?** Put the face file on top and the screen file below.
- **Want a full-screen face for the intro?** Cut to the face file, then back to the slides.

## How it works

OBS records your whole scene, as usual. A plugin called [Source Record](https://github.com/exeldro/obs-source-record), by Exeldro, adds a filter that records a single source to its own file. Set that filter to follow the Record button, put one on your camera and one on your screen, and one click starts all three.

```mermaid
flowchart LR
    R[Start Recording] --> A[Recording scene] --> C[Combined file]
    R --> S[Filter on the screen source] --> SF[Screen file]
    R --> F[Filter on the camera scene] --> FF[Face file]
```

## Set it up once

I did this on Windows 11 with OBS 33.0.3, Source Record 0.5.0 and an NVIDIA graphics card. Names may differ a little in other versions.

### 1. Back up your OBS settings

Close OBS and run this in PowerShell. It puts a copy on your Desktop.

```powershell
Copy-Item "$env:APPDATA\obs-studio" "$([Environment]::GetFolderPath('Desktop'))\obs-studio-backup" -Recurse
```

### 2. Install Source Record

Close OBS. Download the Windows installer from the [Source Record releases page](https://github.com/exeldro/obs-source-record/releases), run it, and open OBS again.

### 3. Arrange your scenes

- A scene called **cam**, with only your camera in it (and background removal, if you use it).
- A scene called **recording**, with your screen or slideshow window, the **cam** scene on top of it, and your mic.

To put one scene inside another: in Sources, click **+**, then **Scene**, then pick **cam**.

### 4. Add the face filter

Right-click the **cam** scene, choose **Filters**, click **+** under Effect Filters, and pick **Source Record**. Name it `Face record`, then set:

| Setting | Value |
|---|---|
| Record Mode | **Recording** (this makes it follow the Record button) |
| Path | The folder your normal recordings go to |
| Filename Formatting | `face_%CCYY-%MM-%DD_%hh-%mm-%ss` |
| Rec Format | `mkv` |
| Different Audio | Ticked, **Track 1** (the same sound as the combined file) |
| Scale | **Not ticked** (see the problems below) |
| Video Encoder | Your graphics card's, for example **Hardware (NVENC, H.264)** |
| Rate Control and Bitrate | Constant, 6000 Kbps |

If the filter sits with others, such as background removal, keep it last in the list.

### 5. Add the screen filter

In the **recording** scene, right-click your screen or window source, choose **Filters**, and add Source Record again. Name it `Screen record`. Use the same settings, with the filename `screen_%CCYY-%MM-%DD_%hh-%mm-%ss`.

### 6. Test for 30 seconds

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

**The slides were black after opening another deck.**
A Window Capture follows one particular window. Start the new slideshow, click the source, and pick the new window from the list.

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
