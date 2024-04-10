## Help
#### Show Help
`-h`, `--help`  
Show help message and exit

> [!TIP]
> To read the help paginated:
> - Linux/macOS: `tbc-video-export --help | less`
> - Windows (PowerShell): `tbc-video-export --help | Out-Host -Paging`
> - Windows (cmd): `tbc-video-export --help | more`  

<br />

#### List Profiles
`--list-profiles`  
Show all available [FFmpeg profiles](https://github.com/JuniorIsAJitterbug/tbc-video-export/wiki/FFmpeg-Profiles).

<br />





## General Use 

#### Input File
`input_file`  
Path to the TBC file.

<br />

#### Output File
`output_file`  
Path to export to. (default: input_file.X)  

>[!NOTE]
>If no argument is provided:
> - The output file will be placed in the same directory as the `input_file`.
> - The output file will use the same file name as `input_file`.

> [!IMPORTANT]  
>You do not need to specify a file extension. This is set by the profile and will be ignored.  

<br />

#### Show Version
`--version`  
Show program's version number and exit  

<br />

#### Threads
`-t int`, `--threads int`  
Specify the number of concurrent threads.  
The default value is half the CPU cores.

<br />

#### AppImage Location
`--appimage ld-tools.appimage`  
Run the ld tools suite from an AppImage file.

<br />





## Fallback & Manual Override
#### Enable Two-Step Process
`--two-step`  
Enables two-step mode. (default: no)  
Enabling this will export luma to a file before merging with chroma.  
If you have issues using named pipes this may be useful as a fallback.
Only used with export modes that merge luma and chroma.  
> [!NOTE]
> This is generally not required, will take longer and require more disk space.  

<br />

#### Manually set the video system
`--video-system format`  
Manually force a video system format. (default: from input.tbc.json)  
- `pal`
- `pal-m`
- `ntsc`

<br />

#### Manually set the TBC json
`--input-tbc-json my-decode.tbc.json`  
Use a different .tbc.json file.

<br />

#### Overwrite
`--overwrite`  
Set to overwrite existing video files. (default: no)

<br />

#### Dry Run
`--dry-run`  
Show what commands would be run without running them. (default: no)

<br />

#### Dump Default Config
`--dump-default-config`  
Dump the default configuration json to `tbc-video-export.json`.

<br />





## Verbosity
#### Enable Quiet Mode
`-q`, `--quiet`  
Only show ERROR messages. (default: no)

<br />

#### Enable Debug Mode
`-d`, `--debug`  
Do not suppress INFO, WARNING or DEBUG messages. (default: no)  
If progress is enabled this will not log to console.  
Useful for developers or debugging issues.  
End-users do not need this unless providing logs.  

<br />

#### Disable Progress
`--no-progress`  
Hide progress of commands. (default: no)

<br />

#### Show Process Output
`--show-process-output`  
Show process output. (default: no)  
This disable progress.

<br />

#### Log Process Output
`--log-process-output`  
Log process output. (default: no)  
This will log all tools processing output to separate files.

<br />





## Chroma Decoder:
#### Start Frame
`-s int`, `--start int`  
Specify the start frame number.  

<br />

#### Number of Frames
`-l int`, `--length int`  
Specify the number of frames to process.

<br />

#### Reverse Field Order
`--reverse`  
Reverse the field order to second/first.

<br />

#### Output Padding
`--output-padding int`  
Pad the output frame to a multiple of this many pixels.

<br />

#### Show VBI
`--vbi`  
Show the VBI segment in the output video.  
This uses full-vertical and applies a crop filter.  

<br />

#### Enable Full Vertical
`--full-vertical`  
Adjust FFLL/LFLL/FFRL/LFRL for full vertical export.

<br />

#### Enable Letterbox
`--letterbox`  
Adjust FFLL/LFLL/FFRL/LFRL for letterbox crop.

<br />

#### First Active Field Line
`--first-active-field-line int`, `--ffll int`  
The first visible line of a field.  

Ranges:
- 1-259 for NTSC (default: 20)  
- 2-308 for PAL  (default: 22)

<br />

#### Last Active Field Line
`--last-active-field-line int`, `--lfll int`  
The last visible line of a field.  

Ranges:
- 1-259 for NTSC (default: 259)
- 2-308 for PAL  (default: 308)

<br />

#### First Active Frame Line
`--first-active-frame-line int`, `--ffrl int`  
The first visible line of a field.  

Ranges:
- 1-525 for NTSC (default: 40)  
- 1-620 for PAL  (default: 44)  

<br />

#### Last Active Frame Line
`--last-active-frame-line int`, `--lfrl int`  
The last visible line of a field.  

Ranges:
- 1-525 for NTSC (default: 525)
- 1-620 for PAL  (default: 620)

<br />

#### Luma Decoder
`--chroma-decoder-luma decoder`  
Chroma decoder to use for the luma instance.  
You likely do not need to touch this.  

Available decoders:
- `MONO` (default for LUMA) 
- `PAL2D`
- `TRANSFORM2D`
- `TRANSFORM3D`
- `NTSC1D`
- `NTSC2D`
- `NTSC3D`
- `NTSC3DNOADAPT`

<br />

#### Chroma Decoder
`--chroma-decoder decoder`  
Chroma decoder to use.  

Available decoders:
- `MONO` (default for LUMA) 
- `PAL2D`
- `TRANSFORM2D` (default for PAL/PAL-M)
- `TRANSFORM3D` (default for PAL LD/CVBS)
- `NTSC1D`
- `NTSC2D` (default for NTSC)
- `NTSC3D` (default for NTSC CVBS)
- `NTSC3DNOADAPT`

<br />

#### Chroma Gain
`--chroma-gain float`  
Gain factor applied to chroma components.

<br />

#### Chroma Phase
`--chroma-phase float`  
Phase rotation applied to chroma components (degrees).

<br />

#### Luma NR
`--luma-nr float`  
Luma noise reduction level in dB.  
>[!IMPORTANT]
>You likely do not need to use this and should instead apply any noise reduction in post.  

>[!IMPORTANT]
>For Y/C separated TBCs:
>- This will only apply to the luma decoder instance.
>- Requires the luma decoder to be set to something other than mono via `--chroma-decoder-luma`.

<br />

#### Transform Threshold
`--transform-threshold float`  
Transform: Uniform similarity threshold in 'threshold' mode.

<br />

#### Transform Threshold File
`--transform-thresholds file_name`  
Transform: File containing per-bin similarity thresholds in 'threshold' mode.

<br />





### Chroma Decoder (NTSC)
#### Chroma NR
`--chroma-nr float`  
Chroma noise reduction level in dB.  
>[!IMPORTANT]
>You likely do not need to use this and should instead apply any noise reduction in post. 

<br />

#### NTSC Phase Comp
`--ntsc-phase-comp`, `--no-ntsc-phase-comp`  
Enable or disable adjusting phase per-line using burst phase.  
Enabled by default on S-Video and Composite.  
Disabled by default on Composite (LD).  

<br />

#### Overlay Filter Test
`--oftest`  
Overlay the adaptive filter map (only used for testing).

<br />





### Chroma Decoder (PAL)
#### Simple PAL
`--simple-pal`  
Transform: Use 1D UV filter.  
Only available with Transform decoders.

<br />





## Dropout Correction:
#### No Dropout Correct
`--no-dropout-correct`  
Disable dropout correction. (default: no)  
This will run `ld-chroma-decoder` without dropout correction.

<br />





## Pre-procs
### Process VBI
#### Process VBI
`--process-vbi`  
Run ld-process-vbi before export. (default: no)  
> [!NOTE]
> The generated JSON file will be used for decoding.  

<br />

#### Keep Going (Process VBI)
`--process-vbi-keep-going`  
Keep going on error. (default: no)

<br />





### Process EFM
>[!IMPORTANT]
> This is experimental and requires manual addition of the created audio track using [advanced mode](#add-audio-track-advanced).

#### Process EFM
`--process-efm`  
Run ld-process-efm before export. (default: no)

<br />

#### Keep Going (Process EFM)
`--process-efm-keep-going`  
Keep going on error. (default: no)

<br />

#### Enable DTS (Process EFM)
`--process-efm-dts`  
Audio is DTS rather than PCM. (default: no)

<br />





### Export Metadata
#### Export Metadata
`--export-metadata`  
Run ld-export-metadata before export. (default: no)  
>[!NOTE]
> The generated subtitles and ffmetadata will be used when encoding.  

<br />

#### Export Metadata Keep Going
`--export-metadata-keep-going`  
Keep going on error. (default: no)

<br />





## Luma
#### Luma Only
`--luma-only`  
Only output a luma video. (default: no)

<br />

#### Export Luma 4FSC
`--luma-4fsc`  
This uses luma data from the TBC to produce a full signal frame export. (default: no)  
For S-Video separated TBC this is direct.  
For Composite combined TBC filtering is applied to strip the colour carrier signal out.  

<br />





## FFmpeg
#### List Profiles
`--list-profiles`  
Show all available [FFmpeg profiles](https://github.com/JuniorIsAJitterbug/tbc-video-export/wiki/FFmpeg-Profiles).

<br />

#### Set Profile
`--profile profile_name`  
Specify an FFmpeg profile to use. 

<br />

#### Set Luma Profile
`--profile-luma profile_name`  
Specify an FFmpeg profile to use for luma. (default: ffv1_luma)
                      
<br />





## Audio Muxing 
#### Add Audio Track
`--audio-track file_name`  
Audio track to mux.  
You can use this option multiple times.

<br />

#### Add Audio Track (Advanced)
`--audio-track-advanced`  
Audio track to mux (advanced).  
You can use this option multiple times.  

<br />

Example:  
`--audio-track-advanced [file_name, title, language, rate, sample_format, channels, channel_layout, offset]`  
Only file_name is required.  

Examples:  
- `'["/path/to/file.flac", "HiFi", "eng", 192000]'`
- `'["/path/to/file.flac", "Linear", "eng", None, None, None, None, 0.15]'`
- `'["/path/to/file.pcm", "Analog Audio", None, 44100, "s16le", 2]'`
- `'["/path/to/file.dts", "PCM Surround", "eng", 44100, "s16le", 6, "5.1"]'`

>[!IMPORTANT]
>None must be used when skipping an argument.

<br />





## Metadata
#### Set Metadata
`--metadata key value`  
Add metadata to output file, you can use this option multiple times.  
Examples:
- `--metadata Title VHS --metadata Year 2024`
- `--metadata-file filename`

Add metadata to output file from ffmetadata files. [FFmpeg Docs](https://ffmpeg.org/ffmpeg-formats.html#Metadata-1) for details.  

>[!NOTE]
>When using `--export-metadata` the generated ffmetadata file is also used.  
>Files defined here are used before any generated metadata and take priority.  

<br />





## Video Control
#### Field Order
`--field-order order`  

Set a field order. (default: tff)  
Available formats:
- `auto` - Auto
- `tff`  - Interlaced (Top Field First)
- `bff`  - Interlaced (Bottom Field First)
- `prog` - Progressive

<br />

#### Force Anamorphic
`--force-anamorphic`  

Force widescreen 16:9 aspect ratio.

<br />

#### Force Black Level
`--force-black-level` `R[,G,B]`  
Force black levels using the FFmpeg colorlevels filter.  
Use a comma separated list of numbers to provide values for colorlevels.  
If a single number is provided it is used for all 3 R/G/B values.  

Example:  
- `--force-black-level 30`
- `--force-black-level 12,14,18`  

<br />

#### Thread Queue Size
`--thread-queue-size int`  
Sets the thread queue size for FFmpeg. (default: 1024)  

>[!NOTE]
>Reduce this if you are having out-of-memory issues as a higher value will allow the decoder to consume more memory.  

<br />

#### Checksum
`--checksum`  
Enable SHA256 checksumming on the output streams. (default: no)  
This will create a .sha256 file next to your output file.  

>[!NOTE]
>This may reduce export FPS slightly.  
>FFmpeg must be used to verify checksums.