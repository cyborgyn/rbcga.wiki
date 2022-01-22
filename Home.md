# Welcome to the CGA Emulator for DEC Rainbow 100B wiki!

Here I plan to collect my thoughts on the project.

If you plan to contribute, here are some info:
- I use gitflow
- Development always happens on the _develop_ branch, or a feature branch
- You need to create pull request against the _develop_ branch
- The project needs to be built also with _tinyasm_
- **tinyasm** is sort of **nasm** compatible, and runs on Rainbow, but it has some reduced feature set
- You can use **dosbox** for build testing with _tinyasm_
- I use Kermit to push and run testing binaries to the Rainbow, where Kermit is started in server mode
- **CGA.COM** has an additional parameter: **TEST**, which if defined, can run on Rainbows with less than required memory, placing a test CGA frame buffer inside it's TSR's segment, but only **CGATST.COM** is aware of that, no other program will use it

### [[Problem statements]]

#### [[Solution for BIOS char set]]