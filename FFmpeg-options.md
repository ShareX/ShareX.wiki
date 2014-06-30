The [FFmpeg](http://www.ffmpeg.org) CLI is required for screen recording to work. When you press the `Download` button, the latest version of FFmpeg will automatically download and extract itself to Tools folder. You don’t need to manually download the FFmpeg CLI from [web site](http://ffmpeg.zeranoe.com/builds/).

![](http://i.imgur.com/rz435hF.png)

## Video sources

The sources section only loads if the FFmpeg file exists.

### [GDI grab](http://ffmpeg.org/ffmpeg-devices.html#gdigrab)

Records the screen with built-in FFmpeg methods.

### [screen-capture-recorder](https://github.com/rdp/screen-capture-recorder-to-video-windows-free)

Records the screen using the open source [DirectShow](https://trac.ffmpeg.org/wiki/Capture/Desktop) filter. It will be installed as part of ShareX. If you are planning to record audio with the `virtual-audio-capturer`, then use this instead of `GDI grab`.

### Camera

If you have a camera, it will show up in the video sources list. This allows you to record from it.

## Audio sources

### None

Does not record audio.

### [virtual-audio-capturer](https://github.com/rdp/screen-capture-recorder-to-video-windows-free)

Records what you hear using the open source [DirectShow](https://trac.ffmpeg.org/wiki/Capture/Desktop) filter. It will be installed as part of ShareX.

### Microphone

If you have a microphone, it will show up in audio sources, and will allow you to record from it.

## Video codecs

### [x264](https://trac.ffmpeg.org/wiki/Encode/H.264)

Uses libx264. x264 is a H.264/MPEG-4 AVC encoder. This is our recommended video codec to use.

* **CRF (Constant Rate Factor):** Allows you to change bitrate. The value can be between 0-51, where 0 is lossless, 23 is default, and 51 is the worst possible. A higher value means bad quality, but a low file size.
* **Preset:** A preset is a collection of options that will provide a certain encoding speed to compression ratio.

Note: Having good quality/compression can cause frame drops while recording because compression happens in real time, and uses the CPU heavily, therefore I suggest the `Fast` preset. If the frames still drop a lot, try increasing the preset to `Very fast` (or higher) until you get better results. Increasing CRF helps with performance too, at the cost of video quality.

### [VP8](https://trac.ffmpeg.org/wiki/Encode/VP8)

Uses libvpx. VP8 video encoder for [WebM](https://en.wikipedia.org/wiki/WebM), an open, royalty-free media file format.

Note: WebM doesn’t support the AAC and MP3 audio codecs. Use the Vorbis audio codec.

### [Xvid](https://trac.ffmpeg.org/wiki/Encode/MPEG-4)

Uses libxvid. Xvid (formerly "XviD") is a video codec library following the MPEG-4 standard, specifically MPEG-4 Part 2 Advanced Simple Profile (ASP).

Note: Video doesn’t work with MP4. Use the AVI or MKV containers.

## Audio codecs

### [AAC](http://trac.ffmpeg.org/wiki/Encode/AAC)

Uses libvo_aacenc. ​Advanced Audio Coding (AAC) is the successor format to MP3, and is defined in MPEG-4 part 3 (ISO/IEC 14496-3). It is often used within an MP4 container format; for music the .m4a extension is customarily used.

### [Vorbis](http://trac.ffmpeg.org/wiki/TheoraVorbisEncodingGuide)

Uses libvorbis. The Theora video format, Vorbis audio format, and Ogg container format were developed by ​Xiph.org as free and open-source media formats.

Note: Use this audio codec with VP8 (WebM).

### [MP3](http://trac.ffmpeg.org/wiki/Encode/MP3)

Uses libmp3lame. MPEG-1 or MPEG-2 Audio Layer III, more commonly referred to as MP3, is an encoding format for digital audio which uses a form of lossy data compression.

## Container format

### [MP4](https://en.wikipedia.org/wiki/MPEG-4_Part_14)

Suggested for x264. MPEG-4 Part 14 or MP4 is a digital multimedia format most commonly used to store video and audio, but can also be used to store other data such as subtitles and still images.

### [WebM](https://en.wikipedia.org/wiki/WebM)

Suggested for VP8. WebM is an audio-video container format designed to provide royalty-free, open video compression for use with HTML5 video.

### [MKV](https://en.wikipedia.org/wiki/Matroska)

The Matroska Multimedia Container is an open standard free container format, a file format that can hold an unlimited number of video, audio, picture, or subtitle tracks in one file.

### [AVI](https://en.wikipedia.org/wiki/Audio_Video_Interleave)

Suggested for Xvid. Audio Video Interleaved (also Audio Video Interleave), known by its initials AVI, is a multimedia container format introduced by Microsoft in November 1992 as part of its Video for Windows technology.

## Additional commands

In file path you need to escape ":" and "\" characters with "\".

### Scaling the video size

To scale the video by 50% of the original size, use 0.5:

`-vf "scale=trunc(iw*0.5/2)*2:trunc(ow/a/2)*2"`

### Adding watermark image

Adds watermark.png to bottom right of video with 10 pixel padding:

`-vf "movie='C\:\\ShareX\\Watermark.png' [watermark]; [in][watermark] overlay=main_w-overlay_w-10:main_h-overlay_h-10 [out]"`

### Adding watermark text

Adds text with shadow to bottom right of video with 10 pixel padding:

`-vf "drawtext=fontsize=24:fontfile='C\:\\Windows\\Fonts\\arial.ttf':text='ShareX':x=w-text_w-10:y=h-text_h-10:fontcolor=white:shadowcolor=black:shadowx=1:shadowy=1"`

If you want border instead of shadow then use:

`bordercolor=black:borderw=1`

## Command line preview

This section shows which commands will be supplied to the FFmpeg CLI for recording and encoding. It is helpful to know which commands are used by ShareX for testing purposes. You can customize these commands directly with `Use custom commands` check box.