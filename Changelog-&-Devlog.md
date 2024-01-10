# Change Log & Development Log

tbc-video-export is on version 2 of its codebase after a full-rewrite and move away from being just a script. 

The original goal was to clone the `gen_chroma_vid.sh` a highly limited and clunky to edit export script for vhs-decodes S-Video duel TBC file output.


# TLDR;

- 0.0.1 Initial release
- 0.0.2 Add Windows named pipe support, add audio track offset opt, various fixes
- 0.0.3 Fix interlaced tagging in FFmpeg, various fixes
- 0.0.4 Add letterbox opt, add VITC timecode parsing, various fies
- 0.0.5 Fix profile loading locations
- 0.0.6 Add GOP to FFV1 profiles
- 0.0.7 Cleanup FFmpeg stream order
- 0.0.8 Fix input file paths, add x264 web profile, allow filters opts in profiles
- 0.0.9 Add x264 lossless profile, use bt709 trc, various profile fixes
- 0.0.10 Fix NTSC rate
- 0.0.11 Fix default chroma gain, various profile adjustments
- 0.0.12 Add PAL-M support, re-apply fixed NTSC rate
- 0.0.13 Fix runtime directory on Windows, use mono decoder for luma, auto add PCM audio if file exists, add FFmpeg audio format, rate and channels opts, run automatically run ld-process-vbi before export, fix tool path searching, attach TBC json to MKV containers, add short opts for active line opts, add output path opt, add combined TBC support (CVBS/LD), various fixes


### Steptember 13th - v0.0.1 released 

Development started September 2023

- Steptember 9th Basic porting of gen_chroma_vid.sh functions
- Steptember 11th - Working version built 
- Steptember 12th - Working FFmpeg profile system implimented


### Steptember 14th - v0.0.2 released 

- Named pipes on windows allowing for seprate temp file no longer being needed.

0.0.3 Fix interlaced tagging in FFmpeg, various fixes

- Fixed Field Store being incorrectly flagged as progressive fixed (issue from gen_chroma_vid.sh)

0.0.8 Fix input file paths, add x264 web profile, allow filters opts in profiles

- BDWIF de-interlaced 8mbps web profiles added


### Version v0.0.10 - v0.0.11 October 2023


- Add proper colour space conversion for NTSC/PAL


### Version v0.0.12 - November 2023

- vhs-decode & ld-decode Integration 21.10.2023
- Fix NTSC field rate & add PAL-M handling 25.10.2023
- IsWidescreen sets 16:9 video flag


### Version v0.0.13 - December 2023

- Added Lanaugage ID flags to audio streams
- CVBS/LD Single composite TBC support


## Version 14 - Work In Progress

- Complete overhaul of code and --arugments
- High detail readout screen for processing tasks
- Fixed / Added Monocrome
- 4fsc full-frame monocrome added via FFmpeg
- Run ld tools from an linux appimage
- Ability to run process-vbi, process-efm and export-metadata, also auto-embeds the metadata + subtitles
- Can accept an ffmetadata file to embed now instead of just metadata keys
- Audio tracks can now define rate/format/channels/layout
- FFmpeg checksums of the outbound streams
- Force black level via FFmpeg colorlevels filter
- Built in JSON config with ability to dump it and read from the local file (finally, a single .exe, no more json)
- By default creates timestamped log files containing the output from all processes it runs
- CVBS should have the correct chroma decoder for ntsc
- Luma only working for merged tbcs
- Automatic GPU acceleration via OpenCL/CUDA for FFmpeg encoding.
- 2 Step Process for support edge case issues.


## Version 15 - In Planning


- Automatic HiFi/Linear audio sync alinement for shared clock source duel ADC captures
- Potential Vapoursynth QTGMC integration
- Potential NEDDI integration
- Basic Pulldown de-interlacing integration