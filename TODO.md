SOUND
- DONE: Integrate YM2151 chip emulation from MAME.
- Finish porting Z80 program code.
- Ability to play WAV/MP3s in place of in-game music.
- DONE: Fix SDL audio stuttering.

ROM LOADING
- Integrate failure messages with inbuilt display. 
- Implement CRC32 checking on ROMs.
- Load ROMs based on CRC32 as opposed to filename to avoid naming problems.

UI
- Create UI framework, using existing display window, OutRun fonts and graphics etc. 
- Ability to toggle dipswitches via inbuilt menu.
- Frame rate options
- Control calibration options
- Save/Load/Reset settings
- Save/Load/Clear Hi-scores

SDL
- Full Screen Option
- Zoom Modes
- Joypad Support
- Analogue Support
- App Icon

REFACTORING/SOURCE CODE CLEANUP
- Combine cpp/hpp directories and update CMake files. 
- Separate video.cpp further into SDL and emulation based class.
- Rename oinitengine class to something sensible 

GAME ENGINE
- Add time trial mode with individual level select.
- Add ghost racing.
- Adjust camera y-position. 
- Load Japanese version track layouts. 

GAME EDITOR
- Edit track layout in real-time. 