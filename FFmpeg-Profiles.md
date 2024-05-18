# FFmpeg Profiles 
This page contains all of the FFmpeg profiles listed in plaintext.  
These are also viewable with `--list-profiles`.

## Profiles

```
Profiles

--ffv1 (default)

    Description FFV1 [ffv1]
    Video Codec ffv1
    Video Opts  -coder 1 -level 3 -context 1 -slices 24 -slicecrc 1 -g 1
    Format      yuv422p10le
    Container   mkv

  Audio Codec:  flac
  Audio Opts    -compression_level 12

--prores_hq 

    Description ProRes 422 HQ [prores_422_hq]
    Video Codec prores
    Video Opts  -profile:v hq -vendor apl0
    Format      yuv422p10le
    Container   mov

  --videotoolbox 
    Description ProRes 422 HQ - Apple Video Toolbox [prores_422_hq_videotoolbox]
    Video Codec prores_videotoolbox
    Video Opts  -profile:v hq
    Format      uyvy422
    Container   mov

  Audio Codec:  pcm_s24le

--prores_4444xq 

    Description ProRes 4444 XQ [prores_4444_xq]
    Video Codec prores
    Video Opts  -profile:v xq -vendor apl0
    Format      yuv444p10le
    Container   mov

  --videotoolbox 
    Description ProRes 4444 XQ - Apple Video Toolbox [prores_4444_xq_videotoolbox]
    Video Codec prores_videotoolbox
    Video Opts  -profile:v xq
    Format      p416le
    Container   mov

  Audio Codec:  pcm_s24le

--v210 

    Description V210 [v210]
    Video Codec v210
    Format      yuv422p10le
    Container   mov

  Audio Codec:  pcm_s24le

--v410 

    Description V410 [v410]
    Video Codec v410
    Format      yuv422p10le
    Container   mov

  Audio Codec:  pcm_s24le

--d10 

    Description D10 (Sony IMX/XDCAM) [d10_mpeg2_pal]
    Video Codec mpeg2video
    Video Opts  -minrate 50000000 -maxrate 50000000 -b:v 50000000 -g 1 -flags ildct+ilme+low_delay -intra_vlc 1 -non_linear_quant 1 -dc 10 -ps 1 -qmin 1 -qmax 3 -bufsize 2000000 -rc_init_occupancy 2000000
    Format      yuv422p
    Container   mxf (mxf_d10)
    Filters     resize_pal_d10
    System      pal


    Description D10 (Sony IMX/XDCAM) *BROKEN* [d10_mpeg2_ntsc]
    Video Codec mpeg2video
    Video Opts  -minrate 49999840 -maxrate 49999840 -b:v 49999840 -g 1 -flags ildct+ilme+low_delay -intra_vlc 1 -non_linear_quant 1 -dc 10 -ps 1 -qmin 1 -qmax 3 -bufsize 1668328 -rc_init_occupancy 1668328
    Format      yuv422p
    Container   mxf (mxf_d10)
    Filters     resize_ntsc_d10
    System      ntsc

  Audio Codec:  pcm_s24le
  Include VBI   True

--x264 

    Description H.264 AVC [x264]
    Video Codec libx264
    Video Opts  -crf 18 -preset slow -x264opts interlaced=1 -movflags +faststart
    Format      yuv420p
    Container   mov

  --vaapi 
    Description H.264 AVC - VA-API [x264_vaapi]
    Video Codec h264_vaapi
    Video Opts  -rc_mode CQP -global_quality 24 -movflags +faststart
    Format      yuv420p
    Container   mov

  --nvenc 
    Description H.264 AVC - Nvidia NVENC - Web [x264_nvenc]
    Video Codec h264_nvenc
    Video Opts  -rc constqp -qp 22 -movflags +faststart
    Format      yuv420p
    Container   mov

  --quicksync 
    Description H.264 AVC - Intel QuickSync - Web [x264_quicksync]
    Video Codec h264_qsv
    Video Opts  -global_quality 19 -movflags +faststart
    Format      yuv420p
    Container   mov

  --amf 
    Description H.264 AVC - AMD AMF - Web [x264_amf]
    Video Codec h264_amf
    Video Opts  -quality 2 -rc cqp -qp_i 28 -qp_p 28 -movflags +faststart
    Format      yuv420p
    Container   mov

  --videotoolbox 
    Description H.264 AVC - Apple Video Toolbox - Web [x264_videotoolbox]
    Video Codec h264_videotoolbox
    Video Opts  -profile:v main -q:v 60 -tag:v hvc1
    Format      yuv420p
    Container   mov

  Audio Codec:  aac
  Audio Opts    -ar 48000 -b:a 320K

--x264_lossless 

    Description H.264 AVC - Lossless [x264_lossless]
    Video Codec libx264
    Video Opts  -qp 0 -preset veryslow
    Format      yuv420p
    Container   mov

  Audio Codec:  aac
  Audio Opts    -ar 48000 -b:a 320K

--x264_web 

    Description H.264 AVC [x264]
    Video Codec libx264
    Video Opts  -crf 18 -preset slow -x264opts interlaced=1 -movflags +faststart
    Format      yuv420p
    Container   mov

  --vaapi 
    Description H.264 AVC - VA-API [x264_vaapi]
    Video Codec h264_vaapi
    Video Opts  -rc_mode CQP -global_quality 24 -movflags +faststart
    Format      yuv420p
    Container   mov
    Filters     bwdif

  --nvenc 
    Description H.264 AVC - Nvidia NVENC - Web [x264_nvenc]
    Video Codec h264_nvenc
    Video Opts  -rc constqp -qp 22 -movflags +faststart
    Format      yuv420p
    Container   mov
    Filters     bwdif

  --quicksync 
    Description H.264 AVC - Intel QuickSync - Web [x264_quicksync]
    Video Codec h264_qsv
    Video Opts  -global_quality 19 -movflags +faststart
    Format      yuv420p
    Container   mov
    Filters     bwdif

  --amf 
    Description H.264 AVC - AMD AMF - Web [x264_amf]
    Video Codec h264_amf
    Video Opts  -quality 2 -rc cqp -qp_i 28 -qp_p 28 -movflags +faststart
    Format      yuv420p
    Container   mov
    Filters     bwdif

  --videotoolbox 
    Description H.264 AVC - Apple Video Toolbox - Web [x264_videotoolbox]
    Video Codec h264_videotoolbox
    Video Opts  -profile:v main -q:v 60 -tag:v hvc1
    Format      yuv420p
    Container   mov
    Filters     bwdif

  Audio Codec:  aac
  Audio Opts    -ar 48000 -b:a 320K

--x265 

    Description H.265 HEVC [x265]
    Video Codec libx265
    Video Opts  -crf 23 -preset slow -movflags +faststart -x265-params interlace=true
    Format      yuv420p
    Container   mov

  --vaapi 
    Description H.265 HEVC - VA-API - Web [x265_vaapi]
    Video Codec hevc_vaapi
    Video Opts  -rc_mode CQP -global_quality 24 -movflags +faststart
    Format      yuv420p
    Container   mov

  --nvenc 
    Description H.265 HEVC - Nvidia NVENC - Web [x265_nvenc]
    Video Codec hevc_nvenc
    Video Opts  -rc constqp -qp 24 -b_ref_mode 0 -movflags +faststart
    Format      yuv420p
    Container   mov

  --quicksync 
    Description H.265 HEVC - Intel QuickSync - Web [x265_quicksync]
    Video Codec hevc_qsv
    Video Opts  -global_quality 19 -movflags +faststart
    Format      yuv420p
    Container   mov

  --amf 
    Description H.265 HEVC - AMD AMF - Web [x265_amf]
    Video Codec hevc_amf
    Video Opts  -quality 2 -rc cqp -qp_i 28 -qp_p 28 -movflags +faststart
    Format      yuv420p
    Container   mov

  --videotoolbox 
    Description H.265 HEVC - Apple Video Toolbox - Web [x265_videotoolbox]
    Video Codec hevc_videotoolbox
    Video Opts  -profile:v main -q:v 60 -tag:v hvc1 -movflags +faststart
    Format      yuv420p
    Container   mov

  Audio Codec:  aac
  Audio Opts    -ar 48000 -b:a 320K

--x265_lossless 

    Description H.265 HEVC - Lossless [x265_lossless]
    Video Codec libx265
    Video Opts  -crf 20 -preset slow -movflags +faststart -x265-params lossless=1
    Format      yuv420p
    Container   mov

  Audio Codec:  aac
  Audio Opts    -ar 48000 -b:a 320K

--x265_web 

    Description H.265 HEVC [x265]
    Video Codec libx265
    Video Opts  -crf 23 -preset slow -movflags +faststart -x265-params interlace=true
    Format      yuv420p
    Container   mov
    Filters     bwdif

  --vaapi 
    Description H.265 HEVC - VA-API - Web [x265_vaapi]
    Video Codec hevc_vaapi
    Video Opts  -rc_mode CQP -global_quality 24 -movflags +faststart
    Format      yuv420p
    Container   mov
    Filters     bwdif

  --nvenc 
    Description H.265 HEVC - Nvidia NVENC - Web [x265_nvenc]
    Video Codec hevc_nvenc
    Video Opts  -rc constqp -qp 24 -b_ref_mode 0 -movflags +faststart
    Format      yuv420p
    Container   mov
    Filters     bwdif

  --quicksync 
    Description H.265 HEVC - Intel QuickSync - Web [x265_quicksync]
    Video Codec hevc_qsv
    Video Opts  -global_quality 19 -movflags +faststart
    Format      yuv420p
    Container   mov
    Filters     bwdif

  --amf 
    Description H.265 HEVC - AMD AMF - Web [x265_amf]
    Video Codec hevc_amf
    Video Opts  -quality 2 -rc cqp -qp_i 28 -qp_p 28 -movflags +faststart
    Format      yuv420p
    Container   mov
    Filters     bwdif

  --videotoolbox 
    Description H.265 HEVC - Apple Video Toolbox - Web [x265_videotoolbox]
    Video Codec hevc_videotoolbox
    Video Opts  -profile:v main -q:v 60 -tag:v hvc1 -movflags +faststart
    Format      yuv420p
    Container   mov
    Filters     bwdif

  Audio Codec:  aac
  Audio Opts    -ar 48000 -b:a 320K

--av1 

    Description AV1 [av1]
    Video Codec libsvtav1
    Video Opts  -crf 24 -cpu-used 6 -row-mt 1 -movflags +faststart
    Format      yuv420p
    Container   mov

  Audio Codec:  aac
  Audio Opts    -ar 48000 -b:a 320K

--av1_lossless 

    Description AV1 - Lossless [av1_lossless]
    Video Codec libaom-av1
    Video Opts  -crf 0 -cpu-used 6 -row-mt 1 -error-resilience 1 -aom-params lossless=1
    Format      yuv420p
    Container   mov

  Audio Codec:  aac
  Audio Opts    -ar 48000 -b:a 320K

--av1_web 

    Description AV1 [av1]
    Video Codec libsvtav1
    Video Opts  -crf 24 -cpu-used 6 -row-mt 1 -movflags +faststart
    Format      yuv420p
    Container   mov
    Filters     bwdif

  Audio Codec:  aac
  Audio Opts    -ar 48000 -b:a 320Kczos
```