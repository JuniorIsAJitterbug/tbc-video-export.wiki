# Change Log & Development Log


tbc-video-export is on version 2 of its codebase after a full-rewrite and move away from being just a script. 

The original goal was to clone the `gen_chroma_vid.sh` a highly limited and clunky to edit export script for vhs-decodes S-Video duel TBC file output.


# Alpha


### September 13th - v0.0.1 released 


Development started September 2023

- September 9th Basic porting of gen_chroma_vid.sh functions
- September 11th - Working version built 
- September 12th - Working FFmpeg profile system implemented



### September 14th - v0.0.2 released 


- Named pipes on windows allowing for separate temp file no longer being needed.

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


- Added Language ID flags to audio streams
- CVBS/LD Single composite TBC support

-------- 

# Beta 

As of January 14.01.2024 the tool is in a beta production state.

## Version v0.1.0 - January 2024 


Production focused version officially now a "tool" rather then a script.

- Complete overhaul of code and --arugments
- High detail readout screen for processing tasks
- No longer a single `.py` script now directly callable with just `tbc-video-export`.

---------

- Fixed / Added Monocrome
- 4fsc full-frame monocrome added via FFmpeg
- Run ld tools from an linux appimage
- Ability to run process-vbi, process-efm and export-metadata, also auto-embeds the metadata + subtitles
- Can accept an ffmetadata file to embed now instead of just metadata keys
- Audio tracks can now define rate/format/channels/layout
- Simple & Advanced audio mapping options
- FFmpeg checksums of the outbound streams
- Force black level via FFmpeg colorlevels filter
- Built in JSON config with ability to dump it and read from the local file (finally, a single .exe, no more json)
- By default creates timestamped log files containing the output from all processes it runs
- CVBS should have the correct chroma decoder for ntsc
- Luma only working for merged tbcs
- Automatic GPU acceleration via OpenCL/CUDA for FFmpeg encoding.
- 2 Step Process for support edge case issues.
- Icon Created by Harry Munday B/W & Festive Edition
- Input / Output manually path definable


## Version v0.1.1 - In Planning


Better deinterlacing, Improved automation for audio.

- Automatic HiFi & Linear audio sync alinement for shared clock source duel ADC captures.
- AV1 web profiles.
- Potential Vapoursynth QTGMC integration.
- Potential NEDDI integration.
- Basic Pulldown de-interlacing integration.
- SECAM / MESECAM colour decoding integration.

