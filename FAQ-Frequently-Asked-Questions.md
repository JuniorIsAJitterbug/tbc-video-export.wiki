## Limitations

- Windows Version < 10.0.14393 (Windows 10 Anniversary Update 1607) does not support ANSI escape sequences, real-time progress is not viewable on versions older than this.

- 4FSC Luma export on combined TBCs does not filter out the chroma and thus has crosshatching.


## Known Issues


- Windows fails with `OSError: There is a process on other end of the pipe.` - This should be fixed on the latest version. Please file a bug report if you still have this issue.



## FAQ


**Q:** Is this production ready/extensively tested?  

**A:** Not really. This script works for me and my use case and I can not guarantee it works well for you. I only use this script on Linux to export PAL VHS - Jitterbug

----------

**Q:** What's wrong with gen_chroma_vid.sh or just using the tools directly?  

**A:** Nothing is "wrong" with them (aside from incorrect field store flagging) and you should continue using them if they work well for you. This was built as a cross platform enhanced replacement with native windows builds.

----------

**Q:** Can you implement/fix X thing?  

**A:** If it's easy or I would like the feature implemented, maybe.

----------

**Q:** Can I implement/fix X thing?  

**A:** Sure, do a pull request.

----------

**Q:** Why did you write this in Python if you don't know Python?  

**A:** To learn and because the vhs-decode project is currently written in Python.

----------

**Q:** Are all users considered beta testers?

**A:** Yes, welcome to open-source world.