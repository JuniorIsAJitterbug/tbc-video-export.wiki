tbc-video-export is on version 2 of its codebase after a full-rewrite and move away from being just a script. 

The orignal goal was to clone the `gen_chroma_vid.sh` a highly limited and clunky to edit export script for vhs-decodes duel tbc file output.

### Version v0.0.1 - v0.0.9 September 2023

- Steptember 9th Porting of gen_chroma_vid.sh functions
- Steptember 11th - Working version built 
- Steptember 12th - Working FFmpeg profile system implimented
- Steptember 13th - v0.0.1 released 
- Steptember 14th - v0.0.2 released - Named pipes on windows allowing for seprate temp file no longer being needed.
- Fixed Field Store being incorrectly flagged as progressive fixed (issue from gen_chroma_vid.sh)
- BDWIF de-interlaced 8mbps web profiles added


### Version v0.0.10 - v0.0.11 October 2023


- Add proper colour space conversion for NTSC/PAL


### Version v0.0.12 - November 2023

- vhs-decode & ld-decode Intergration 21.10.2023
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
- Force black level colorlevels filter
- Built in JSON config with ability to dump it and read from the local file (finally, a single .exe, no more json)
- By default creates timestamped log files containing the output from all processes it runs
- CVBS should have the correct chroma decoder for ntsc
- Luma only working for merged tbcs
- Automatic GPU acceleration via OpenCL/CUDA for FFmpeg encoding.


## Version 15 - In Planning


- Automatic HiFi/Linear audio sync alinement for shared clock souce duel ADC captures
- Potential Vapoursynth QTGMC intergration
- Basic Pulldown de-interlacing intergration