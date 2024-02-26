# FFmpeg Profiles 
This page contains all of the FFmpeg profiles listed in plaintext.  
These are also viewable with `--list-profiles`.

## Profiles

```
ffv1_10bit (default)
  Container:    mkv
  Video Codec:  ffv1 (yuv422p10le)
  Video Opts:   -coder 1 -level 3 -context 1 -slices 24 -slicecrc 1 -g 1
  Audio Codec:  flac
  Audio Opts:   -compression_level 12
  Sub Profiles: ffv1, flac

ffv1_10bit_pcm
  Container:    mkv
  Video Codec:  ffv1 (yuv422p10le)
  Video Opts:   -coder 1 -level 3 -context 1 -slices 24 -slicecrc 1 -g 1
  Audio Codec:  pcm_s24le
  Sub Profiles: ffv1, pcm_24

ffv1_8bit
  Container:    mkv
  Video Codec:  ffv1 (yuv422p)
  Video Opts:   -coder 1 -level 3 -context 1 -slices 24 -slicecrc 1 -g 1
  Audio Codec:  flac
  Audio Opts:   -compression_level 12
  Sub Profiles: ffv1, flac

ffv1_8bit_pcm
  Container:    mkv
  Video Codec:  ffv1 (yuv422p)
  Video Opts:   -coder 1 -level 3 -context 1 -slices 24 -slicecrc 1 -g 1
  Audio Codec:  pcm_s24le
  Sub Profiles: ffv1, pcm_24

ffv1_444
  Container:    mkv
  Video Codec:  ffv1 (yuv444p)
  Video Opts:   -coder 1 -level 3 -context 1 -slices 24 -slicecrc 1 -g 1
  Audio Codec:  flac
  Audio Opts:   -compression_level 12
  Sub Profiles: ffv1, flac

ffv1_444_pcm
  Container:    mkv
  Video Codec:  ffv1 (yuv444p)
  Video Opts:   -coder 1 -level 3 -context 1 -slices 24 -slicecrc 1 -g 1
  Audio Codec:  pcm_s24le
  Sub Profiles: ffv1, pcm_24

ffv1_luma (default)
  Profile Type: LUMA
  Container:    mkv
  Video Codec:  ffv1 (y8)
  Video Opts:   -coder 1 -level 3 -context 1 -slices 24 -slicecrc 1 -g 1
  Audio Codec:  flac
  Audio Opts:   -compression_level 12
  Sub Profiles: ffv1, flac

ffv1_luma_pcm
  Profile Type: LUMA
  Container:    mkv
  Video Codec:  ffv1 (y8)
  Video Opts:   -coder 1 -level 3 -context 1 -slices 24 -slicecrc 1 -g 1
  Audio Codec:  pcm_s24le
  Sub Profiles: ffv1, pcm_24

ffv1_luma_no_audio
  Profile Type: LUMA
  Container:    mkv
  Video Codec:  ffv1 (y8)
  Video Opts:   -coder 1 -level 3 -context 1 -slices 24 -slicecrc 1 -g 1
  Sub Profiles: ffv1

prores_hq
  Container:    mov
  Video Codec:  prores (yuv422p10le)
  Video Opts:   -profile:v 3 -vendor apl0 -bits_per_mb 8000 -quant_mat hq -mbs_per_slice 8
  Audio Codec:  pcm_s24le
  Sub Profiles: prores_422_hq, pcm_24

prores_4444xq
  Container:    mov
  Video Codec:  prores (yuv444p10le)
  Video Opts:   -profile:v 5 -vendor apl0 -bits_per_mb 8000 -quant_mat hq -mbs_per_slice 8
  Audio Codec:  pcm_s24le
  Sub Profiles: prores_4444_xq, pcm_24

v210
  Container:    mov
  Video Codec:  v210 (yuv422p10le)
  Audio Codec:  pcm_s24le
  Sub Profiles: v210, pcm_24

v410
  Container:    mov
  Video Codec:  v410 (yuv422p10le)
  Audio Codec:  pcm_s24le
  Sub Profiles: v410, pcm_24

d10_pal
  Container:    mxf (mxf_d10)
  Video Codec:  mpeg2video (yuv422p)
  Video Opts:   -minrate 50000000 -maxrate 50000000 -b:v 50000000 -g 1 -flags ildct+ilme+low_delay -intra_vlc 1 -non_linear_quant 1 -dc 10 -ps 1 -qmin 1 -qmax 3 -bufsize 2000000 -rc_init_occupancy 2000000
  Audio Codec:  pcm_s24le
  Include VBI:  True
  Filter:       scale=720x608:flags=lanczos
  Sub Profiles: d10_mpeg2_pal, pcm_24, resize_pal_d10

x264_web
  Container:    mov
  Video Codec:  libx264 (yuv420p)
  Video Opts:   -crf 18 -preset slow -maxrate 8M -bufsize 16M -movflags +faststart -x264opts interlaced=0
  Audio Codec:  aac
  Audio Opts:   -ar 48000 -b:a 320K
  Filter:       bwdif
  Filter:       colorlevels=rimin=32/255:gimin=32/255:bimin=32/255
  Sub Profiles: x264_web, aac_320, bwdif, colorlevels32

x264_lossless
  Container:    mov
  Video Codec:  libx264 (yuv422p10le)
  Video Opts:   -qp 0 -preset veryslow
  Audio Codec:  flac
  Audio Opts:   -compression_level 12
  Sub Profiles: x264_lossless, flac

x264_lossless_8bit
  Container:    mov
  Video Codec:  libx264 (yuv422p)
  Video Opts:   -qp 0 -preset veryslow
  Audio Codec:  flac
  Audio Opts:   -compression_level 12
  Sub Profiles: x264_lossless, flac

x265_web
  Container:    mov
  Video Codec:  libx265 (yuv420p)
  Video Opts:   -crf 20 -preset slow -maxrate 8M -bufsize 16M -movflags +faststart -x265-params interlace=false
  Audio Codec:  aac
  Audio Opts:   -ar 48000 -b:a 320K
  Filter:       bwdif
  Filter:       colorlevels=rimin=32/255:gimin=32/255:bimin=32/255
  Sub Profiles: x265_web, aac_320, bwdif, colorlevels32

x265_lossless
  Container:    mov
  Video Codec:  libx265 (yuv422p10le)
  Video Opts:   -preset veryslow -movflags +faststart -x265-params lossless=1
  Audio Codec:  flac
  Audio Opts:   -compression_level 12
  Sub Profiles: x265_lossless, flac

x265_lossless_8bit
  Container:    mov
  Video Codec:  libx265 (yuv422p)
  Video Opts:   -preset veryslow -movflags +faststart -x265-params lossless=1
  Audio Codec:  flac
  Audio Opts:   -compression_level 12
  Sub Profiles: x265_lossless, flac

av1_web
  Container:    mp4
  Video Codec:  libaom-av1 (yuv420p)
  Video Opts:   -crf 30 -cpu-used 6 -row-mt 1 -lag-in-frames 48 -b:v 0 -movflags +faststart
  Audio Codec:  aac
  Audio Opts:   -ar 48000 -b:a 320K
  Filter:       bwdif
  Filter:       colorlevels=rimin=32/255:gimin=32/255:bimin=32/255
  Sub Profiles: av1_web, aac_320, bwdif, colorlevels32

av1_lossless
  Container:    mkv
  Video Codec:  libaom-av1 (yuv422p10le)
  Video Opts:   -crf 0 -cpu-used 6 -row-mt 1 -lag-in-frames 48 -b:v 0 -error-resilience 1 -aom-params lossless=1
  Audio Codec:  flac
  Audio Opts:   -compression_level 12
  Sub Profiles: av1_lossless, flac

av1_lossless_8bit
  Container:    mkv
  Video Codec:  libaom-av1 (yuv422p)
  Video Opts:   -crf 0 -cpu-used 6 -row-mt 1 -lag-in-frames 48 -b:v 0 -error-resilience 1 -aom-params lossless=1
  Audio Codec:  flac
  Audio Opts:   -compression_level 12
  Sub Profiles: av1_lossless, flac
```

## Filters
```
bwdif
  Description: BWDIF
  Filter: bwdif

colorlevels32
  Description: Colorlevels (32)
  Filter: colorlevels=rimin=32/255:gimin=32/255:bimin=32/255

map_l_to_lr
  Description: Map L to L+R
  Filter: [2:a]pan=stereo|FL=FL|FR=FL

map_r_to_lr
  Description: Map R to L+R
  Filter: [2:a]pan=stereo|FR=FR|FL=FR

resize_pal_standard
  Description: Resize to PAL standard SD resoluton (720x576)
  Filter: scale=720x576:flags=lanczos,setdar=4/3

resize_ntsc_standard
  Description: Resize to NTSC standard SD resoluton (720x480)
  Filter: scale=720x480:flags=lanczos,setdar=4/3

resize_pal_d10
  Description: Resize and pad to D10 (Sony IMX/XDCAM) resoluton (720x608)
  Filter: scale=720x608:flags=lanczos

resize_ntsc_d10
  Description: Resize and pad to D10 (Sony IMX/XDCAM) resoluton (720x512)
  Filter: scale=720x512:flags=lanczos
```

## Custom Profiles
To create a custom profile, use `--dump-default-config` to generate `tbc-video-export.json`, this will be used instead of the default config if found in the current directory.

### Layout
Fields with _null_ as an option do not need to be defined.  
#### Profiles
- name  
  Name of the profile

- type  
Determines where the profile is usable.  
  - default
  - luma
  - _null_

- default  
Determines if the profile is used when no profile is specified.
  - true
  - false
  - _null_

- include_vbi  
If the exported video should contain the VBI segment.  
This uses `--full-vertical` and adds a scale filter.
  - true
  - false
  - _null_

- video_profile  
Name of the video profile.

- audio_profile  
Name of the audio profile
  - name
  - _null_

- filter_profiles  
List of filter profiles
  - list
  - _null_

#### Video Profiles
- name  
Name of the video profile.

- description  
Human readable description.

- codec  
Video codec.

- container  
File container to use.

- output_format  
Used when the container needs a specific FFmpeg output format.
  - output_format
  - _null_

- opts  
List of options for the video codec.
  - opts
  - _null_

#### Audio Profiles
- name  
Name of the audio profile.

- description  
Human readable description.

- codec  
Audio codec.

- opts  
List of options for the audio codec.
  - opts
  - _null_

#### Filter Profiles
- name  
Name of the filter profile.

- description  
Human readable description.

- video_filter  
Filter to add to the video segment of the complex filter.
  - filter
  - _null_

- other_filter  
Filter to add after the video segment of the complex filter.
  - filter
  - _null_

#### Example
```
{
    "profiles": [
        {
            "name": "x264_web",
            "video_profile": "x264_web",
            "video_format": "yuv420p",
            "audio_profile": "aac_320",
            "filter_profiles": [
                "bwdif",
                "colorlevels32"
            ]
        },
    ],
    "video_profiles": [
        {
            "name": "x264_web",
            "description": "x264 (Web)",
            "codec": "libx264",
            "container": "mov",
            "opts": [
                "-crf",
                18,
                "-preset",
                "slow",
                "-maxrate",
                "8M",
                "-bufsize",
                "16M",
                "-movflags",
                "+faststart",
                "-x264opts",
                "interlaced=0"
            ]
        },
    ],
    "audio_profiles": [
        {
            "name": "aac_320",
            "description": "AAC",
            "codec": "aac",
            "opts": [
                "-ar",
                48000,
                "-b:a",
                "320K"
            ]
        }
    ],
    "filter_profiles": [
        {
            "name": "bwdif",
            "description": "BWDIF",
            "video_filter": "bwdif",
        },
        {
            "name": "colorlevels32",
            "description": "Colorlevels (32)",
            "video_filter": "colorlevels=rimin=32/255:gimin=32/255:bimin=32/255",
        },
    ]
}
```