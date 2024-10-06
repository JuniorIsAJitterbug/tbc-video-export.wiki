# Command List

<!-- toc -->

## Help

### Show Help
`-h`, `--help`  
Show help message and exit

>[!TIP]
> To read paginated  
> - Linux/macOS: `tbc-video-export --help | less`  
> - Windows (PowerShell): `tbc-video-export --help | Out-Host -Paging`  
> - Windows (cmd): `tbc-video-export --help | more`  

### List Profiles
`--list-profiles`  
Show all available [FFmpeg profiles](https://github.com/JuniorIsAJitterbug/tbc-video-export/wiki/FFmpeg-Profiles).

## General Use 

### Input File
`input_file`  
Path to the TBC file.

### Output File
`output_file`  
Path to export to. (default: input_file.X)  

>[!NOTE]
> If no argument is provided  
> - The output file will be placed in the same directory as the `input_file`.  
> - The output file will use the same file name as `input_file`.  

>[!IMPORTANT]
> You do not need to specify a file extension  
> This is set by the profile and will be ignored.  

### Show Version
`--version`  
Show program's version number and exit  

### Threads
`-t int`, `--threads int`  
Specify the number of threads each process can use.

>[!NOTE]
> Setting this to 0 uses process defaults.

### AppImage Location
`--appimage ld-tools.appimage`  
Run the ld tools suite from an AppImage file.

### Overwrite
`--overwrite`  
Set to overwrite existing video files. (default: no)

### Dry Run
`--dry-run`  
Show what commands would be run without running them. (default: no)

### Dump Default Config
`--dump-default-config`  
Dump the default configuration json to `tbc-video-export.json`.


## Fallback & Manual Override
### Enable Two-Step Process
`--two-step`  
Enables two-step mode. (default: no)  
Enabling this will export luma to a file before merging with chroma.  
If you have issues using named pipes this may be useful as a fallback.  
Only used with export modes that merge luma and chroma.  

>[!NOTE]
> This is generally not required, will take longer and require more disk space.

### Manually set the video system
`--video-system format`  
Manually force a video system format. (default: from input.tbc.json)

| System  |
| ------- |
| `pal`   |
| `pal-m` |
| `ntsc`  |

### Manually set the TBC json
`--input-tbc-json my-decode.tbc.json`  
Use a different .tbc.json file.


## Verbosity
### Enable Quiet Mode
`-q`, `--quiet`  
Only show ERROR messages. (default: no)

### Enable Debug Mode
`-d`, `--debug`  
Do not suppress INFO, WARNING or DEBUG messages. (default: no)  
If progress is enabled this will not log to console.  
Useful for developers or debugging issues.  
End-users do not need this unless providing logs.  

### Disable Progress
`--no-progress`  
Hide progress of commands. (default: no)

### Show Process Output
`--show-process-output`  
Show process output. (default: no)  
This disable progress.

### Log Process Output
`--log-process-output`  
Log process output. (default: no)  
This will log all tools processing output to separate files.


## Chroma Decoder
### Decoder Threads
`--decoder-threads int`
Specify the number of `ld-chroma-decoder` threads.

>[!NOTE]
> - This overrides `--threads`.
> - Setting to 0 uses process defaults.

### Start Frame
`-s int`, `--start int`  
Specify the start frame number.  

### Number of Frames
`-l int`, `--length int`  
Specify the number of frames to process.

### Reverse Field Order
`--reverse`  
Reverse the field order to second/first.

### Output Padding
`--output-padding int`  
Pad the output frame to a multiple of this many pixels.

>[!NOTE]
> Compatibility with all video codecs is not guaranteed.

### Show VBI
`--vbi`  
Show the VBI segment in the output video.

>[!NOTE]
> - Compatibility with all video codecs is not guaranteed due to padding.
> - Set `--output-padding` to 8 if export fails.

### Enable Full Vertical
`--full-vertical`  
Adjust FFLL/LFLL/FFRL/LFRL for full vertical export.

### Enable Letterbox
`--letterbox`  
Adjust FFLL/LFLL/FFRL/LFRL for letterbox crop.

### First Active Field Line
`--first-active-field-line int`, `--ffll int`  
The first visible line of a field.  

Ranges:

| Format | Range   | Default |
| ------ | ------- | ------- |
| NTSC   | 1 - 259 | 20      |
| PAL    | 2 - 308 | 22      |

### Last Active Field Line
`--last-active-field-line int`, `--lfll int`  
The last visible line of a field.  

Ranges:

| Format | Range   | Default |
| ------ | ------- | ------- |
| NTSC   | 1 - 259 | 259     |
| PAL    | 2 - 308 | 308     |

### First Active Frame Line
`--first-active-frame-line int`, `--ffrl int`  
The first visible line of a field.  

Ranges:

| Format | Range   | Default |
| ------ | ------- | ------- |
| NTSC   | 1 - 525 | 40      |
| PAL    | 2 - 620 | 44      |

### Last Active Frame Line
`--last-active-frame-line int`, `--lfrl int`  
The last visible line of a field.  

Ranges:

| Format | Range   | Default |
| ------ | ------- | ------- |
| NTSC   | 1 - 525 | 525      |
| PAL    | 2 - 620 | 620      |

### Luma Decoder
`--chroma-decoder-luma decoder`  
Chroma decoder to use for the luma instance.

>[!CAUTION]
> It is unlikely you need to adjust this.  

Available decoders:

| Format | Decoder         | Default     |
| ------ | --------------- | ----------- |
|        | `MONO`          | LUMA        |
| PAL    | `PAL2D`         |             |
| PAL    | `TRANSFORM2D`   |             |
| PAL    | `TRANSFORM3D`   |             |
| NTSC   | `NTSC1D`        |             |
| NTSC   | `NTSC2D`        |             |
| NTSC   | `NTSC3D`        |             |
| NTSC   | `NTSC3DNOADAPT` |             |

### Chroma Decoder
`--chroma-decoder decoder`  
Chroma decoder to use.  

Available decoders:

| Format | Decoder         | Default     |
| ------ | --------------- | ----------- |
|        | `MONO`          | LUMA        |
| PAL    | `PAL2D`         | PAL/PAL-M   |
| PAL    | `TRANSFORM2D`   |             |
| PAL    | `TRANSFORM3D`   | PAL CVBS/LD |
| NTSC   | `NTSC1D`        |             |
| NTSC   | `NTSC2D`        | NTSC        |
| NTSC   | `NTSC3D`        | NTSC CVBS   |
| NTSC   | `NTSC3DNOADAPT` |             |

### Chroma Gain
`--chroma-gain float`  
Gain factor applied to chroma components.

### Chroma Phase
`--chroma-phase float`  
Phase rotation applied to chroma components (degrees).

### Luma NR
`--luma-nr float`  
Luma noise reduction level in dB.  
>[!CAUTION]
> It is unlikely you need to adjust this.  
> We recommend applying noise reduction in post.  

>[!NOTE]
> For Y/C separated TBCs  
> - This will only apply to the luma decoder instance.  
> - Requires the luma decoder to be set to something other than `MONO` via `--chroma-decoder-luma`.  

### Transform Threshold
`--transform-threshold float`  
Transform: Uniform similarity threshold in 'threshold' mode.

`--transform-thresholds file_name`  
Transform: File containing per-bin similarity thresholds in 'threshold' mode.


### Chroma Decoder (NTSC)
### Chroma NR
`--chroma-nr float`  
Chroma noise reduction level in dB.  
>[!CAUTION]
> It is unlikely you need to adjust this.  
> We recommend applying noise reduction in post.  

### NTSC Phase Comp
`--ntsc-phase-comp`, `--no-ntsc-phase-comp`  
Enable or disable adjusting phase per-line using burst phase.  
Enabled by default on S-Video and Composite.  
Disabled by default on Composite (LD).  

### Overlay Filter Test
`--oftest`  
Overlay the adaptive filter map (only used for testing).


### Chroma Decoder (PAL)
### Simple PAL
`--simple-pal`  
Transform: Use 1D UV filter.  
>[!NOTE]
> Only available with `TRANSFORM2D` and `TRANSFORM3D` decoders.  

### No Dropout Correct
`--no-dropout-correct`  
Disable dropout correction. (default: no)  
This will run `ld-chroma-decoder` without dropout correction.

### Dropout Correct Threads
`--dropout-correct-threads int`
Specify the number of `ld-dropout-correct` threads.

>[!NOTE]
> - This overrides `--threads`.
> - Setting to 0 uses process defaults.

## Pre-procs
### Process VBI
`--process-vbi`  
Run ld-process-vbi before export. (default: no)  
>[!NOTE]
> The generated JSON file will be used for decoding.  

### Keep Going (Process VBI)
`--process-vbi-keep-going`  
Keep going on error. (default: no)

### Process VBI Threads
`--process-vbi-threads int`
Specify the number of `ld-process-vbi` threads.

>[!NOTE]
> - This overrides `--threads`.
> - Setting to 0 uses process defaults.

### Process EFM
>[!CAUTION]
> Experimental  
> This requires manual muxing of the created audio track using [advanced mode](#add-audio-track-advanced).  

`--process-efm`  
Run ld-process-efm before export. (default: no)

### Keep Going (Process EFM)
`--process-efm-keep-going`  
Keep going on error. (default: no)

### Enable DTS (Process EFM)
`--process-efm-dts`  
Audio is DTS rather than PCM. (default: no)


### Export Metadata
`--export-metadata`  
Run ld-export-metadata before export. (default: no)  
>[!NOTE]
> The generated subtitles and `ffmetadata` will be used when encoding.  

### Export Metadata Keep Going
`--export-metadata-keep-going`  
Keep going on error. (default: no)


## Luma
### Luma Only
`--luma-only`  
Only output a luma video. (default: no)

### Export Luma 4FSC
`--luma-4fsc`  
This uses luma data from the TBC to produce a full signal frame export. (default: no)  
For S-Video separated TBC this is direct.  
For Composite combined TBC filtering is applied to strip the colour carrier signal out.  


## FFmpeg
### FFmpeg Threads
`--ffmpeg-threads int`
Specify the number of `ffmpeg` threads.

>[!NOTE]
> - This overrides `--threads`.
> - Setting to 0 uses process defaults.

### List Profiles
`--list-profiles`  
Show all available [FFmpeg profiles](https://github.com/JuniorIsAJitterbug/tbc-video-export/wiki/FFmpeg-Profiles).

### Set Profile
`--profile profile_name`  
Specify an FFmpeg profile to use.

>[!NOTE]
> You can also select a profile with `--profile_name`.  

### Set Luma Profile
`--profile-luma profile_name`  
Specify an FFmpeg profile to use for luma. (default: ffv1_luma)

### Set Pixel Format
`--gray`, `--yuv420`, `--yuv422`, `--yuv444` &  
`--8bit`, `--10bit`, `--16bit`

>[!NOTE]
> You must set a bit depth when setting a pixel format.

| Options              | Format        | Description      |
| -------------------- | ------------- | ---------------- |
| `--gray` `--8bit`    | `gray8`       | Y, 8bpp          |
| `--gray` `--10bit`   | `gray16le`    | Y, 16bpp         |
| `--gray` `--16bit`   | `gray16le`    | Y, 16bpp         |
| `--yuv420` `--8bit`  | `yuv420p`     | YUV 4:2:0, 12bpp |
| `--yuv420` `--10bit` | `yuv420p10le` | YUV 4:2:0, 15bpp |
| `--yuv420` `--16bit` | `yuv420p10le` | YUV 4:2:0, 24bpp |
| `--yuv422` `--8bit`  | `yuv422p`     | YUV 4:2:2, 16bpp |
| `--yuv422` `--10bit` | `yuv422p10le` | YUV 4:2:2, 20bpp |
| `--yuv422` `--16bit` | `yuv422p10le` | YUV 4:2:2, 32bpp |
| `--yuv444` `--8bit`  | `yuv444p`     | YUV 4:4:4, 24bpp |
| `--yuv444` `--10bit` | `yuv444p10le` | YUV 4:4:4, 30bpp |
| `--yuv444` `--16bit` | `yuv444p10le` | YUV 4:4:4, 48bpp |



## Audio Muxing 
### Add Audio Track
`--audio-track file_name`  
Audio track to mux.  
You can use this option multiple times.

### Add Audio Track (Advanced)
`--audio-track-advanced`  
Audio track to mux (advanced).  
You can use this option multiple times.  

Format:  
`[file_name, title, language, rate, sample_format, channels, channel_layout, offset]`  
Only file_name is required.  

>[!TIP]
> Examples  
> - `'["/path/to/file.flac", "HiFi", "eng", 192000]'`  
> - `'["/path/to/file.flac", "Linear", "eng", None, None, None, None, 0.15]'`  
> - `'["/path/to/file.pcm", "Analog Audio", None, 44100, "s16le", 2]'`  
> - `'["/path/to/file.dts", "PCM Surround", "eng", 44100, "s16le", 6, "5.1"]'`  


>[!IMPORTANT]
> `None` must be used when skipping an argument.


## Metadata
### Set Metadata
`--metadata key value`  
Add metadata to output file, you can use this option multiple times.  

>[!TIP]
> Example  
> `--metadata Title VHS --metadata Year 2024`  


`--metadata-file filename`

Add metadata to output file from ffmetadata files. [FFmpeg Docs](https://ffmpeg.org/ffmpeg-formats.html#Metadata-1) for details.  

>[!NOTE]
> - When using `--export-metadata` the generated ffmetadata file is also used.  
> - Files defined here are used before any generated metadata and take priority.  


## Video Control
### Field Order
`--field-order order`  

Set a field order. (default: tff)  
Available formats:

| Format | Description                     |
| ------ | ------------------------------- |
| `auto` | Auto                            |
| `tff`  | Interlaced (Top Field First)    |
| `bff`  | Interlaced (Bottom Field First) |
| `prog` | Progressive                     |

### Force Anamorphic
`--force-anamorphic`  

Force widescreen 16:9 aspect ratio.

### Force Black Level
`--force-black-level` `R[,G,B]`  
Force black levels using the FFmpeg colorlevels filter.  
Use a comma separated list of numbers to provide values for colorlevels.  
If a single number is provided it is used for all 3 R/G/B values.  

>[!TIP]
> Examples  
> `--force-black-level 30`  
> `--force-black-level 12,14,18`  

### Disable JSON Embedding
`--no-attach-json`  
Disable embedding the TBC json in the video file.  

### Thread Queue Size
`--thread-queue-size int`  
Sets the thread queue size for FFmpeg. (default: 1024)  

>[!NOTE]
> Lower this if you are having out-of-memory issues.  
> A higher value will allow the decoder to consume more memory.  

### Checksum
`--checksum`  
Enable SHA256 checksumming on the output streams. (default: no)  
This will create a .sha256 file next to your output file.  

>[!NOTE]
> This may reduce export FPS slightly.  

>[!NOTE]
> FFmpeg must be used to verify checksums.  
> `ffmpeg -hide_banner -loglevel error -i video.mkv -f hash -`  