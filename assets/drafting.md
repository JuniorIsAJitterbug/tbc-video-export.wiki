# tbc-video-export


Cross platform tool for exporting S-Video & CVBS type TBC files to standard video files created by the decode projects:

[VHS-Decoode (Tape Decoding)](https://github.com/oyvindln/vhs-decode/wiki/) / [LaserDisc-Decode](https://github.com/happycube/ld-decode) / [CVBS-Decode (Composite Decoding)](CVBS-Composite-Decode) / [HiFi-Decode (FM Audio Decoding)](https://github.com/oyvindln/vhs-decode/wiki/hifi-decode)

To playback an 4fsc TBC file to analogue playout systems have a look at:

[FL2K TBC Player](https://github.com/oyvindln/vhs-decode/wiki/TBC-To-Analogue)


# Basic Usage 


[Download Page](https://github.com/JuniorIsAJitterbug/tbc-video-export/tags)

Linux & MacOS:

    python3 tbc-video-export.py input.tbc

Windows 10 & 11:

    tbc-video-export.exe input.tbc


## Help 


`--help` - Lists command list

`--list-profiles` - Lists all FFmpeg profiles.

`--dump-default-config` - Will dump the FFmpeg profiles config to a `tbc-video-export.json` file, easy to edit for your own needs.


## Readout Terminal


CVBS (Combined)

![tbc-video-export-readout-v14-cvbs](https://github.com/JuniorIsAJitterbug/tbc-video-export/assets/56382624/37af49e8-adfa-43c0-9dcf-8dda0515ee17)

S-Video (Y + C)

![tbc-video-export-readout-v14_s-video](https://github.com/JuniorIsAJitterbug/tbc-video-export/assets/56382624/73d479f7-3ee9-4f2e-9b0e-ad149e00d7ca)


## Features


- FFmpeg Encoding Profiles
- Automtic CVBS or S-Video type `tbc` input detection
- Clear processing readout screen & logging
- Automated ld-tool interactions
- Checksums for Audio & Video streams


## Internal function


`input.tbc`, `input_chroma.tbc` & `input.json` --> ld-process-* --> ld-chroma-decoder --> YUV stream --> FFmpeg Handling --> Video file with metadata & sound.


## Changelog


tbc-video-export is on version 2 of its codebase after a full-rewrite and move away from being just a script. 


0.0.1 Initial release

0.0.2 Add Windows named pipe support, add audio track offset opt, various fixes

0.0.3 Fix interlaced tagging in FFmpeg, various fixes

0.0.4 Add letterbox opt, add VITC timecode parsing, various fies

0.0.5 Fix profile loading locations

0.0.6 Add GOP to FFV1 profiles

0.0.7 Cleanup FFmpeg stream order

0.0.8 Fix input file paths, add x264 web profile, allow filters opts in profiles

0.0.9 Add x264 lossless profile, use bt709 trc, various profile fixes

0.0.10 Fix NTSC rate

0.0.11 Fix default chroma gain, various profile adjustments

0.0.12 Add PAL-M support, re-apply fixed NTSC rate

0.0.13 Fix runtime directory on Windows, use mono decoder for luma, auto add PCM audio if file exists, add FFmpeg audio format, rate and channels opts, run automatically run ld-process-vbi before export, fix tool path searching, attach TBC json to MKV containers, add short opts for active line opts, add output path opt, add combined TBC support (CVBS/LD), various fixes 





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


## Credits 


- [JuniorIsAJitterbug](https://github.com/JuniorIsAJitterbug/) - Development & Implimentation
- [Harry Munday](https://github.com/harrypm/) - Development Direction, Testing


## Disclaimer


I don't usually write python. There are likely bugs and other terrible pieces of code that go against best practices.
If you have any comments, suggestions or improvements feel free to do a pull request or contact me `@jitterbug (videodump)` on the [Domesday86](https://discord.gg/pVVrrxd) discord.






# TLDR;

- 0.0.1 Initial release
- 0.0.2 Add Windows named pipe support, add audio track offset opt, various fixes
- 0.0.3 Fix interlaced tagging in FFmpeg, various fixes
- 0.0.4 Add letterbox opt, add VITC timecode parsing, various fixes
- 0.0.5 Fix profile loading locations
- 0.0.6 Add GOP to FFV1 profiles
- 0.0.7 Cleanup FFmpeg stream order
- 0.0.8 Fix input file paths, add x264 web profile, allow filters opts in profiles
- 0.0.9 Add x264 lossless profile, use bt709 trc, various profile fixes
- 0.0.10 Fix NTSC rate
- 0.0.11 Fix default chroma gain, various profile adjustments
- 0.0.12 Add PAL-M support, re-apply fixed NTSC rate
- 0.0.13 Fix runtime directory on Windows, use mono decoder for luma, auto add PCM audio if file exists, add FFmpeg audio format, rate and channels opts, run automatically run ld-process-vbi before export, fix tool path searching, attach TBC json to MKV containers, add short opts for active line opts, add output path opt, add combined TBC support (CVBS/LD), various fixes