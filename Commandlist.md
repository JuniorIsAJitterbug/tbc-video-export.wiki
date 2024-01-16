## Help


`-h`, `--help` Show help message and exit

`int` = Replace with unit/value you wish to change.


## General Use 


`input_file`   Path to the TBC file.

`output_file`  Path to export to. (default: input_file.X)

If no argument is provided the output file will be placed in the same directory as the input_file.
Do not specify a file extension as this is set by the profile.

`--version` Show program's version number and exit
  
`-t int`, `--threads int` Specify the number of concurrent threads.

`--appimage ld-tools.appimage` file Run the ld tools suite from an AppImage file.


## Fallback & Manual Override


`--two-step`  Enables two-step mode. (default: no)
              Enabling this will export luma to a file before merging with chroma.
              If you have issues using named pipes this may be useful as a fallback.
              This is generally not required, will take longer and require more disk space.
              Only used with export modes that merge luma and chroma.

`--video-system format` Manually force a video system format.  `pal`, `pal-m`, `ntsc` (default: from input.tbc.json)
        
                          
`--input-tbc-json my-decode.tbc.json` Use a different .tbc.json file.

`--overwrite`           Set to overwrite existing video files. (default: no)

`--dry-run`            Show what commands would be run without running them. (default: no)

`--dump-default-config` Dump the default configuration json to tbc-video-export.json.


## Verbosity


`-q`, `--quiet` Only show ERROR messages. (default: no)

`-d`, `--debug` Do not suppress INFO, WARNING or DEBUG messages. (default: no)
                If progress is enabled this will not log to console.
                Useful for developers or debugging issues.
                End-users do not need this unless providing logs.

`--no-progress`         Hide progress of commands. (default: no)

`--show-process-output`
                        Show process output. (default: no)
                        This disable progress.

`--log-process-output`  Log process output. (default: no) This will log all tools processing output to separate files.


## Chroma Decoder:


`-s int`, `--start int`   Specify the start frame number.

`-l int`, `--length int`  Specify the number of frames to process.
  
`--reverse`             Reverse the field order to second/first.

`--output-padding int`  Pad the output frame to a multiple of this many pixels.
  
  
`--vbi`                 Adjust FFLL/LFLL/FFRL/LFRL for full vertical export.

`--letterbox`           Adjust FFLL/LFLL/FFRL/LFRL for letterbox crop.


`--first-active-field-line int`, `--ffll int`
                      
The first visible line of a field.
Range 1-259 for NTSC (default: 20)
2-308 for PAL  (default: 22)

`--last-active-field-line int`, `--lfll int`
                      
The last visible line of a field.
Range 1-259 for NTSC (default: 259)
2-308 for PAL  (default: 308)

`--first-active-frame-line int`, `--ffrl int`

The first visible line of a field.
Range 1-525 for NTSC (default: 40)
1-620 for PAL  (default: 44)

`--last-active-frame-line int`, `--lfrl int`

The last visible line of a field.

Range 1-525 for NTSC (default: 525)

1-620 for PAL  (default: 620)


## Chroma Decoder


`--chroma-decoder decoder` Chroma decoder to use.
                      
Available decoders:

Greyscale: `MONO` (default for LUMA), 
  
PAL: `PAL2D`, `TRANSFORM2D` (default for PAL/PAL-M), `TRANSFORM3D` (default for PAL LD/CVBS), 

NTSC:  `NTSC1D`, `NTSC2D` (default for NTSC), `NTSC3D` (default for NTSC CVBS), `NTSC3DNOADAPT`

`--chroma-gain float`   Gain factor applied to chroma components.

`--chroma-phase float`  Phase rotation applied to chroma components (degrees).

`--luma-nr float`      Luma noise reduction level in dB.

`--transform-threshold float`

Transform: Uniform similarity threshold in 'threshold' mode.

`--transform-thresholds file_name`

Transform: File containing per-bin similarity thresholds in 'threshold' mode.

`--show-ffts` 

Transform: Overlay the input and output Fast Fourier Transform's (Only Works for LD-Analyse Ignore this option)


### decoder (ntsc)


`--chroma-nr float`  Chroma noise reduction level in dB.
  
`--ntsc-phase-comp`, `--no-ntsc-phase-comp`
                  Enable or disable adjusting phase per-line using burst phase.
                  Enabled by default on S-Video and Composite.
                  Disabled by default on Composite (LD).

`--oftest`  Overlay the adaptive filter map (only used for testing).


## decoder (pal):

`--simple-pal`          Transform: Use 1D UV filter.

## dropout correction:

`--no-dropout-correct`  

Disable dropout correction. (default: no) This will run ld-chroma-decoder without dropout correction.


### process vbi:


`--process-vbi`         

Run ld-process-vbi before export. (default: no)
Note: The generated JSON file will be used for decoding.

`--process-vbi-keep-going`

Keep going on error. (default: no)


### process efm (EXPERIMENTAL):


`--process-efm`            Run ld-process-efm before export. (default: no)

`--process-efm-keep-going` Keep going on error. (default: no)
                        
`--process-efm-dts`     Audio is DTS rather than PCM. (default: no)


### export metadata:


`--export-metadata`  Run ld-export-metadata before export. (default: no)

Note: The generated subtitles and ffmetadata will be used when encoding.
                        
`--export-metadata-keep-going` Keep going on error. (default: no)


### luma:


`--luma-only`           Only output a luma video. (default: no)

`--luma-4fsc` This uses luma data from the TBC to produce a full signal frame export. (default: no)

For S-Video separated TBC this is direct.

For Composite combined TBC filtering is applied to strip the colour carrier signal out.


## FFmpeg:


Default: ffv1_10bit / FLAC Audio

`--list-profiles` Show all available profiles.

`--profile` profile_name Specify an FFmpeg profile to use. 

`--profile-luma` profile_name Specify an FFmpeg profile to use for luma. (default: ffv1_luma)
                      

## Audio Muxing 


`--audio-track file_name` Audio track to mux. You can use this option multiple times.


`--audio-track-advanced` Audio track to mux (advanced). You can use this option multiple times, and apply metadata to each track.

Example 

`--audio-track-advanced [file_name, title, language, rate, sample_format, channels, channel_layout, offset]`

Only file_name is required. None must be used when skipping an argument.

Examples:

`'["/path/to/file.flac", "HiFi", "eng", 192000]'`

`'["/path/to/file.flac", "Linear", "eng", None, None, None, None, 0.15]'`

`'["/path/to/file.pcm", "Analog Audio", None, 44100, "s16le", 2]'`

`'["/path/to/file.dts", "PCM Surround", "eng", 44100, "s16le", 6, "5.1"]'`


## Metadata


`--metadata key value`

Add metadata to output file, you can use this option multiple times.

Example:

`--metadata Title VHS --metadata Year 2024`

`--metadata-file filename`

Add metadata to output file from ffmetadata files. [FFmpeg Docs](https://ffmpeg.org/ffmpeg-formats.html#Metadata-1) for details.

Note: When using `--export-metadata` the generated ffmetadata file is also used.

Files defined here are used before any generated metadata and take priority.


### Video Control


`--field-order order`   Set a field order. (default: tff)
                      Available formats:
                        auto  Auto
                        tff   Interlaced (Top Field First)
                        bff   Interlaced (Bottom Field First)
                        prog  Progressive

`--force-anamorphic`    Force widescreen aspect ratio.

`--force-black-level` `R[,G,B]`

Force black levels using the FFmpeg colorlevels filter.

Use a comma separated list of numbers to provide values for colorlevels. 

If a single number is provided it is used for all 3 R/G/B values.

Example: `--force-black-level 30` & `--force-black-level 12,14,18`  

`--thread-queue-size int`

Sets the thread queue size for FFmpeg. (default: 1024)
Reduce this if you are having OOM issues as a higher value
will allow the decoder to consume more memory.

`--checksum` 

Enable SHA256 checksumming on the output streams. (default: no)
This will create a .sha256 file next to your output file.
This may reduce export FPS slightly. FFmpeg must be used to verify checksums.


# FFmpeg Profiles

```````
`ffv1_10bit` (default)
  Container:    mkv
  Video Codec:  ffv1 (yuv422p10le)
  Video Opts:   -coder 1 -level 3 -context 1 -slices 24 -slicecrc 1 -g 1
  Audio Codec:  flac
  Audio Opts:   -compression_level 12
  Sub Profiles: FFV1, FLAC

`ffv1_10bit_pcm`
  Container:    mkv
  Video Codec:  ffv1 (yuv422p10le)
  Video Opts:   -coder 1 -level 3 -context 1 -slices 24 -slicecrc 1 -g 1
  Audio Codec:  pcm_s24le
  Sub Profiles: FFV1, PCM

`ffv1_8bit`
  Container:    mkv
  Video Codec:  ffv1 (yuv422p)
  Video Opts:   -coder 1 -level 3 -context 1 -slices 24 -slicecrc 1 -g 1
  Audio Codec:  flac
  Audio Opts:   -compression_level 12
  Sub Profiles: FFV1, FLAC

`ffv1_8bit_pcm`
  Container:    mkv
  Video Codec:  ffv1 (yuv422p)
  Video Opts:   -coder 1 -level 3 -context 1 -slices 24 -slicecrc 1 -g 1
  Audio Codec:  pcm_s24le
  Sub Profiles: FFV1, PCM

`ffv1_444`
  Container:    mkv
  Video Codec:  ffv1 (yuv444p)
  Video Opts:   -coder 1 -level 3 -context 1 -slices 24 -slicecrc 1 -g 1
  Audio Codec:  flac
  Audio Opts:   -compression_level 12
  Sub Profiles: FFV1, FLAC

`ffv1_444_pcm`
  Container:    mkv
  Video Codec:  ffv1 (yuv444p)
  Video Opts:   -coder 1 -level 3 -context 1 -slices 24 -slicecrc 1 -g 1
  Audio Codec:  pcm_s24le
  Sub Profiles: FFV1, PCM

`ffv1_luma` (default)
  Profile Type: LUMA
  Container:    mkv
  Video Codec:  ffv1 (y8)
  Video Opts:   -coder 1 -level 3 -context 1 -slices 24 -slicecrc 1 -g 1
  Audio Codec:  flac
  Audio Opts:   -compression_level 12
  Sub Profiles: FFV1, FLAC

`ffv1_luma_pcm`
  Profile Type: LUMA
  Container:    mkv
  Video Codec:  ffv1 (y8)
  Video Opts:   -coder 1 -level 3 -context 1 -slices 24 -slicecrc 1 -g 1
  Audio Codec:  pcm_s24le
  Sub Profiles: FFV1, PCM

`ffv1_luma_no_audio`
  Profile Type: LUMA
  Container:    mkv
  Video Codec:  ffv1 (y8)
  Video Opts:   -coder 1 -level 3 -context 1 -slices 24 -slicecrc 1 -g 1
  Sub Profiles: FFV1

`prores_hq`
  Container:    mov
  Video Codec:  prores (yuv422p10le)
  Video Opts:   -profile:v 3 -vendor apl0 -bits_per_mb 8000 -quant_mat hq -mbs_per_slice 8
  Audio Codec:  pcm_s24le
  Sub Profiles: ProRes 422 HQ, PCM

`prores_4444xq`
  Container:    mov
  Video Codec:  prores (yuv444p10le)
  Video Opts:   -profile:v 5 -vendor apl0 -bits_per_mb 8000 -quant_mat hq -mbs_per_slice 8
  Audio Codec:  pcm_s24le
  Sub Profiles: ProRes 4444 XQ, PCM

`v210`
  Container:    mov
  Video Codec:  v210 (yuv422p10le)
  Audio Codec:  pcm_s24le
  Sub Profiles: V210, PCM

`v410`
  Container:    mov
  Video Codec:  v410 (yuv422p10le)
  Audio Codec:  pcm_s24le
  Sub Profiles: V410, PCM

`x264_web`
  Container:    mov
  Video Codec:  libx264 (yuv420p)
  Video Opts:   -crf 18 -preset slow -maxrate 8M -bufsize 16M -movflags +faststart -x264opts interlaced=0
  Audio Codec:  aac
  Audio Opts:   -ar 48000 -b:a 320K
  Filter:       bwdif
  Filter:       colorlevels=rimin=32/255:gimin=32/255:bimin=32/255
  Sub Profiles: x264 web, AAC, BWDIF, Colorlevels

`x264_lossless`
  Container:    mov
  Video Codec:  libx264 (yuv422p10le)
  Video Opts:   -qp 0 -preset veryslow
  Audio Codec:  flac
  Audio Opts:   -compression_level 12
  Sub Profiles: x264 lossless, FLAC

`x264_lossless_8bit`
  Container:    mov
  Video Codec:  libx264 (yuv422p)
  Video Opts:   -qp 0 -preset veryslow
  Audio Codec:  flac
  Audio Opts:   -compression_level 12
  Sub Profiles: x264 lossless, FLAC

`x265_web`
  Container:    mov
  Video Codec:  libx265 (yuv420p)
  Video Opts:   -crf 20 -preset slow -maxrate 8M -bufsize 16M -movflags +faststart -x265-params interlace=false
  Audio Codec:  aac
  Audio Opts:   -ar 48000 -b:a 320K
  Filter:       bwdif
  Filter:       colorlevels=rimin=32/255:gimin=32/255:bimin=32/255
  Sub Profiles: x265 web, AAC, BWDIF, Colorlevels

`x265_lossless`
  Container:    mov
  Video Codec:  libx265 (yuv422p10le)
  Video Opts:   -preset veryslow -movflags +faststart -x265-params lossless=1
  Audio Codec:  flac
  Audio Opts:   -compression_level 12
  Sub Profiles: x265 lossless, FLAC

`x265_lossless_8bit`
  Container:    mov
  Video Codec:  libx265 (yuv422p)
  Video Opts:   -preset veryslow -movflags +faststart -x265-params lossless=1
  Audio Codec:  flac
  Audio Opts:   -compression_level 12
  Sub Profiles: x265 lossless, FLAC
```````