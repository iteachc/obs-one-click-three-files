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

A **scene** is an empty page. A **source** is a thing you put on that page: your camera, a window, your mic. At the bottom left of OBS there are two boxes, **Scenes** and **Sources**. Click a scene on the left, and Sources shows what is on it.

You are going to build this:

```text
cam                     (scene 1: just you)
└── your camera

recording               (scene 2: the main one)
├── cam                 (scene 1, placed on top)
├── your screen         (behind you)
└── your mic
```

**Scene 1: cam**

1. Under **Scenes**, click **+**, type `cam`, and click OK.
2. With **cam** selected, under **Sources**, click **+** and choose **Video Capture Device**.
3. Click OK, pick your camera from the **Device** list, and click OK. You should see yourself.

Want your background removed? Add that now, as a filter on the camera or on this scene.

**Scene 2: recording**

1. Under **Scenes**, click **+**, type `recording`, and click OK. The page is empty again. That is right.
2. **Add your screen.** Under **Sources**, click **+** and choose one:
   - **Window Capture** for one window, such as a slideshow. Start the slideshow first, then pick it from the **Window** list.
   - **Display Capture** for everything on one monitor.
3. **Add yourself.** Under **Sources**, click **+**, choose **Scene**, and pick **cam**. This puts your whole first scene inside this one.
4. **Add your mic.** Under **Sources**, click **+**, choose **Audio Input Capture**, and pick your mic. Skip this if the Audio Mixer already shows your mic moving when you talk, or you will hear yourself twice.

**Arrange it**

- **Who is in front?** The source higher in the Sources list is in front. Drag **cam** above your screen. If you can't see yourself, this is usually why.
- **Move and resize:** click yourself in the preview. A red box appears. Drag the middle to move it and a corner to resize it.
- **Show or hide:** the eye icon next to each source.

Stay on the **recording** scene from now on. What you see in the preview is your combined file.

### 3. Attach a recorder to your camera

In the **Scenes** box, right-click **cam**, choose **Filters**, click **+** under Effect Filters, and pick **Source Record**. Name it `Face record`, then set:

| Setting | Value |
|---|---|
| Record Mode | **Recording**. This is the key setting: it makes this recorder start and stop with the Record button |
| Path | The folder your normal recordings go to |
| Filename Formatting | `face_%CCYY-%MM-%DD_%hh-%mm-%ss` |
| Rec Format | `mkv` |
| Different Audio | Ticked, **Track 1** (the same sound as the combined file) |
| Scale | **Not ticked**. With it on, the extra files came out broken in testing. Shrink them afterwards instead |
| Video Encoder | Your graphics card's, for example **Hardware (NVENC, H.264)** |
| Rate Control and Bitrate | Constant, 6000 Kbps |

If the filter sits with others, such as background removal, keep it last in the list.

### 4. Attach a recorder to your screen

Click the **recording** scene. In the **Sources** box, right-click your screen (the Window Capture or Display Capture), choose **Filters**, and add Source Record again. Name it `Screen record`. Use the same settings, with the filename `screen_%CCYY-%MM-%DD_%hh-%mm-%ss`.

### 5. Test for 30 seconds

Record, talk, move around, change a slide, stop. Then **play all three files**. Check that each has a picture and sound.

## Every time after that

1. Open the **recording** scene and check that the preview shows both your screen and your face.
2. Press **Start Recording**.
3. Press **Stop Recording**. Three files.

## Pointers

**Presenting from a tablet or a second screen?**
If that screen shows Presenter View, don't capture it, or your notes end up in the video. Capture the slideshow window instead. You write on the tablet, and the video shows the clean slide with your writing on it.

**Two mics? Check which one OBS is recording.**
I had two: one on the camera and one on the PC. Talk, and watch which meter moves in the OBS **Audio Mixer**. Keep the one you want and mute the other. If you use a noise removal app, check that it is cleaning that same mic.

**Check the level before the real take.**
Your loudest moments should reach about -12 to -6 dB on the OBS meter, never 0. If the sound is too loud, turn it down at the mic or camera itself. The OBS slider can't repair sound that arrives distorted.

**Switching to another deck?**
A Window Capture follows one particular window. Start the new slideshow, click the source in OBS, and pick the new window from the list. If you can see your slide in the preview, you are fine.

**Shrinking the video in HandBrake? Watch the cropping.**
It cut the edges off my slides, because a black slide background looks like black bars to it. I used FFmpeg instead, which doesn't crop unless you ask it to. The command is below.

## Make the files smaller

My 15-minute take:

| File | Recorded | After compressing |
|---|---|---|
| Combined | 2.2 GB | 69 MB |
| Screen | 659 MB | 30 MB |
| Face | 659 MB | 148 MB |

The face file ends up the biggest because a person never stops moving, while a slide sits still and needs almost no data.

[FFmpeg](https://ffmpeg.org/) is free. These commands make a 1080p mp4 with no cropping.

With an NVIDIA graphics card (about 80 seconds for each of my 15-minute face and screen files):

```powershell
ffmpeg -i "input.mkv" -vf "scale=1920:1080" -c:v h264_nvenc -preset p6 -tune hq -rc vbr -cq 23 -b:v 0 -pix_fmt yuv420p -c:a copy -movflags +faststart "output.mp4"
```

On any computer, without using the graphics card:

```powershell
ffmpeg -i "input.mkv" -vf "scale=1920:1080" -c:v libx264 -preset fast -crf 22 -pix_fmt yuv420p -c:a copy -movflags +faststart "output.mp4"
```

Both assume a normal widescreen (16:9) recording. A lower `-cq` or `-crf` number means better quality and a bigger file. I used the graphics card for the face and screen files and the second command for the combined one. Your sizes will depend on your slides, your camera and your settings.

If you are going to edit, edit the original files and compress only the finished video. If your editor won't open mkv, use **File > Remux Recordings** in OBS. It makes an mp4 with no quality loss.

## Credits

- [OBS Studio](https://obsproject.com/), free and open source.
- [Source Record](https://github.com/exeldro/obs-source-record) by Exeldro, which does the real work here.

This repo is only the recipe. I worked it out with Claude Code while setting up my own recordings. It is not affiliated with OBS or Exeldro.

MIT licensed. Copy it, change it, send it on.
