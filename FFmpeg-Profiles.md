# FFmpeg Profiles 

This doc is a simple list that has all the standard FFmpeg profiles listed in plaintext for refrance.

## Profiles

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