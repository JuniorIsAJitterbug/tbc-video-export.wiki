# Change Log & Development Log


tbc-video-export is on version 2 of its codebase after a full-rewrite and move away from being just a script. 

The original goal was to clone the `gen_chroma_vid.sh` a highly limited and clunky to edit export script for vhs-decodes S-Video dual TBC file output.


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

- Complete overhaul of code and --arguments
- High detail readout screen for processing tasks
- No longer a single `.py` script now directly callable with just `tbc-video-export`.

---------

- Fixed / Added Monochrome
- 4fsc full-frame monochrome added via FFmpeg
- Run ld-tools from an Linux AppImage
- Ability to run process-vbi, process-efm and export-metadata (auto-embeds the metadata + subtitles)
- `ffmetadata` usage
- Audio tracks can now define rate/format/channels/layout
- Simple and advanced audio mapping options
- FFmpeg checksums of the outbound streams
- Force black level via FFmpeg `colorlevels` filter
- Configuration/profiles now embedded with ability to read from external file
- Additional logging features
- Fixed CVBS chroma decoder for NTSC
- Luma only working for merged TBCs
- Two-step for support edge case issues where named pipes are not working
- Icon Created by Harry Munday B/W & Festive Edition
- Output path is now changable


## Version v0.1.1 - In Planning

- Automatic HiFi & Linear audio sync alignment for shared clock source duel ADC captures.
- AV1 web profiles.
- SECAM / MESECAM colour decoding integration.

## Future ideas

- Better deinterlacing, improved automation for audio.
- Potential VapourSynth QTGMC integration.
- Potential NNEDI integration.
- Basic Pulldown de-interlacing integration.

