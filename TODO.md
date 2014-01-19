SOUND
- Adjustments to sound/speed throttling
- Ability to set volume of SFX vs. BGM
- DONE: Toggle fixed audio ROM
- DONE: Ability to play WAVs in place of in-game music.
- DONE: Integrate YM2151 chip emulation from MAME.
- DONE: Finish porting Z80 program code.
- DONE: Fix SDL audio stuttering.

ROM LOADING
- Integrate failure messages with inbuilt display. 
- Load ROMs based on CRC32 as opposed to filename to avoid naming problems.
- DONE: Implement CRC32 checking on ROMs.

CONTROLS
- XInput and Rumble
- DONE: Microsoft XBox 360 Controller Support
- DONE: Ability to abort controller reconfig
- DONE: Support for controllers on different ports
- DONE: Support for cabinets with a separate switch for high/low
- Pedals min/max scaling values
- DONE: Force Feedback [Ref1](http://askubuntu.com/questions/235297/when-will-the-sdl-1-3-libraries-be-available-implementing-force-feedback-or-h) [SDL 1.3 Docs](http://www.libsdl.org/tmp/SDL-1.3-docs/SDL__haptic_8h.html#_details) [DirectX API](http://msdn.microsoft.com/en-us/library/windows/desktop/ee417563%28v=vs.85%29.aspx)
- DONE: Vibration
- DONE: Analog input
- DONE: Control pad
- DONE: Control calibration options/redefinable keys
- DONE: Non-toggling shifter (for driving cabs)

UI
- Multiple config support
- Scrolling menus
- DONE: Save/Load/Reset settings
- DONE: Frame rate options
- DONE: Ability to toggle dipswitches via inbuilt menu.
- DONE: Create UI framework, using existing display window, OutRun fonts and graphics etc. 
- DONE: Save/Load/Clear Hi-scores
- DONE: App Icon
- DONE: Parse XML Config file. 
  See: http://www.boost.org/doc/libs/1_42_0/doc/html/boost_propertytree/tutorial.html

VIDEO
- xBR style filter. 
- DONE: Higher Resolution Video Mode.
- DONE: Scanlines. 
- DONE: Investigate a genuine widescreen 16:9 mode, with additional viewing area.
- DONE: Full Screen Option
- DONE: Zoom Modes
- DONE: Stretch Mode

REFACTORING/SOURCE CODE CLEANUP
- Rename oinitengine class to something sensible
- DONE: Clean up OSprites arrays
- DONE: Combine cpp/hpp directories and update CMake files. 
- DONE: Separate video.cpp further into SDL and emulation based class.

GAME ENGINE
- Add ghost racing.
- Port service mode for completeness.
- DONE: Adjust camera y-position. 
- DONE: Load Japanese version track layouts.
- DONE: Add time trial mode with individual level select.
- DONE: Ability to play prototype Coconut Beach. 
- DROPPED: Play tracks in reverse? 

GAME EDITOR
- DONE: Edit track layout in real-time.
- DONE: Save and Load tracks to external files.
- DONE: Convert ROM based tracks to new format. 

BUILD/PACKAGING
- Integrate CPack to facilitate build distribution. Ref: http://isiswiki.georgetown.edu/zivy/software/CPackWindowsTutorial/CPackForWindows.html