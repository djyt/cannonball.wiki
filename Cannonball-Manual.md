![CannonBall Logo](http://3.bp.blogspot.com/-wHz4hf8H0kQ/UZIDwolhHaI/AAAAAAAAAqg/wdf9M-v2isk/s1600/logo_600px.png)

## What is Cannonball?

Cannonball is a program which allows you to play an enhanced version of [Yu Suzuki](http://segaretro.org/Yu_Suzuki)'s seminal arcade racer, [OutRun](http://segaretro.org/Outrun), on a variety of systems. 

Cannonball is not an emulator; it is a complete rewrite of the original game into portable C++.

![Screenshot](http://4.bp.blogspot.com/-HAZstwy1nS0/UrmyYzHn87I/AAAAAAAAA0U/A14aQz5xBxM/s1600/view1.png)

## Getting Started

1. Compiled versions of CannonBall can be downloaded from [here](https://github.com/djyt/cannonball/wiki).  

2. You will need the OutRun Revision B ROMs. They must be uncompressed to the roms subdirectory.    
You can optionally add the Japanese ROMS for additional courses (found in the outruno set).  

3. Run Cannonball by clicking the relevant icon.

4. Most options can be toggled with the internal menu.  
Some advanced options, like force feedback and music configuration, must be configured by editing the **config.xml** file. 


## Enhancements
* 60 fps gameplay (smoother than the original game)
* True widescreen mode (extend the play area by 25%)
* High Resolution mode (improves sprite scaling)
* [New Camera Views](http://reassembler.blogspot.co.uk/2013/12/cannonball-0121-new-views-attract-mode.html)
* Time Trial Mode (Beat your time on a chosen level)
* Continuous Mode (Play all 15 stages sequentially)
* Western, Japanese & [Prototype Track Support](http://reassembler.blogspot.co.uk/2013/01/unused-prototype-coconut-beach-track.html)
* Support for Custom Tracks from [LayOut](https://github.com/djyt/layout/wiki)
* Customisable Music
* Toggle [Fixed Audio ROM](http://reassembler.blogspot.co.uk/2013/01/outrun-original-game-shipped-with.html)
* High Score Saving
* Analog and Digital Controllers Supported
* Rumble Support for GamePads
* Force Feedback / Haptic Support for wheels (Windows Only)
* Automatic gear change
* Cheats (No Traffic, Infinite Time)
* Optional Attract Mode AI Improvements
* [More level objects](http://reassembler.blogspot.co.uk/2012/01/gateways-broken-arches.html)

## Bug Fixes
Fixes for bugs present in the original game:
* [Erroneous shadow fix](http://reassembler.blogspot.co.uk/2012/03/mame-graphics-bug.html)
* [Sprite zoom fix](http://reassembler.blogspot.co.uk/2012/01/outrun-sprite-zoom-bug.html)
* Correct millisecond value shown on passing checkpoint
* [Steering bug](http://reassembler.blogspot.co.uk/2012/03/vroom-vroom.html)
* Misplaced tile on music selection screen fixed

## Controls

### Digital Controls

 The default keys are as follows. You can redefine the keys in the menu. 

* Cursors: Steering
* Z: Accelerate
* X: Brake
* Space: Gear Change (when Gears are set to manual)
* 5: Insert Coin (when Freeplay is disabled)
* 1: Start
* Shift: Change Camera View
* F1: Pause
* F2: Advance a frame when paused (useful for observing visual problems)
* F3: Toggle/Freeze timers. (i.e. infinite time)
* F5: Menu

Analog controls are simulated with digital controls. For example, when you press the left key it takes a second or so until the steering wheel is actually at the hard-left position. You can adjust this speed in the settings to make the controls more responsive (or twitchy if you like!) 

### Gamepads

Most common gamepads (XBox 360, Playstation) should be supported out of the box. The default mappings are as follows:

* Left Thumbstick: Wheel
* Left Trigger: Brake
* Right Trigger: Accelerate
* A: Gear Change (when Gears are set to manual)
* START: Start Button
* Y: Insert Coin (when Freeplay is disabled)
* X: Change Camera View
* BACK: Menu

If your controller does not have analog triggers and sticks, you can switch to *Digital Controls* in Settings -> Controls -> Configure Gamepads.

You can optionally redefine your Gamepad buttons if you aren't content with the defaults.

Supported Gamepads will rumble when you drive off-road or you crash. The rumble code is directly linked to the original Deluxe Upright code which moved the steering column.

### Wheels & More Complex Controllers

Cannonball can also work with analog controllers including racing wheels and pedals.

There are a few advanced options you might need to edit in the config.xml file. These may include which axis the steering and pedals are mapped to if things don't work out of the box. You should be able to check this using the driver software provided with your wheel. It is recommended that each control is mapped to a **separate axis** in your driver software. 

There is a further **zone** setting to denote how much of the turning circle of your wheel should be used. Increasing this value from 0 means less of the turning circle of your wheel will be used. This results in tighter steering.

### Force Feedback (Not to be confused with Rumble)

Cannonball provides support for force feedback devices on Windows only. 

Firstly, some background; the original OutRun arcade machines provide feedback in three ways:

* The **mini-upright** offers the most basic feedback. During a crash, or when driving off-road, the end of the steering column is struck repeatedly. This causes the wheel to vibrate outwards in a crude manner.

* The **deluxe upright** is somewhat more sophisticated. The steering assembly is mounted on a movable layer. This layer, and therefore the steering column, is shifted left and right at varying speeds by a motor. 

* The **deluxe sitdown** is different yet again. The steering wheel is not connected to a motor mechanism at all. Instead, the entire unit rolls left and right based on your cornering speed, driving off-road and crashing. 

On all machines, the wheel is centred by a pair of strong springs. 

Cannonball ports the deluxe sitdown motor code. Instead of connecting it to a giant moving seat, the forces are channelled directly to the wheel. This results in both appropriate cornering forces and vibrations on impact. The codebase was not intended to be used in this way, so the results may not be perfect. And the benefits of force feedback will vary depending on your hardware and configuration options.

Force Feedback is one of the more complex areas of Cannonball to configure correctly. Here is what you need to do:

1. Open the **config.xml** file to make these changes. 
2. Enable analog controls and ensure your analog wheel works fine in Cannonball without feedback. I would suggest setting the **zone** to a minimum to use most of your wheel's turning circle, presuming your wheel has around 270 degrees of movement. 
3. Set **haptic enabled** to **"1"**.
4. Experiment with **max_force** to cap the maximum force sent to the wheel. If the force feels too strong, lower this value. The value should be between 0 and 10,000.
5. Experiment with **min_force** to set the weakest force sent to the wheel. Cannonball sends a range of strengths to the wheel, so you can scale the range appropriately with this setting. The value should be between 0 and max_force.
6. If the forces appear to be in the wrong direction, you should make both the max_force and min_force negative.
7. Cannonball sends up to 30 commands per second to the hardware. Adjusting the **force_duration** will alter the length of each of these commands. The value is 1/force_duration seconds. So raising this value shortens the length of each effect.

Unfortunately, due to the range of hardware on the market it's impossible to say how the experience will differ. Start by using the default settings and make adjustments as necessary. 

If the wheel rocks left and right whilst driving normally, lower the zone and/or lower the min_force setting. 

## Game Modes

### Original Mode

Replicate the original 4:3 arcade experience as closely as possible.

### Enhanced Mode

Enable enhanced features including widescreen, 60 fps gameplay and high resolution sprite scaling.

### Time Trial Mode

This is a new game mode that allows you to compete for a best time on any of the 15 tracks. You select a particular track and choose the number of laps you would like to attempt. 

![screenshot](http://1.bp.blogspot.com/-3zkhUGa2kpM/UPLzRCIkocI/AAAAAAAAAfo/bp7OLZiZQBc/s1600/Image2.png)
![screenshot](http://3.bp.blogspot.com/-8UsZXRjyUBU/UPLzfpphGsI/AAAAAAAAAfw/07Oantetpg0/s1600/Image6.png)
![screenshot](http://2.bp.blogspot.com/-njr7DW7PHXE/UPLz0N8QVdI/AAAAAAAAAf4/JMb8sbTUNig/s1600/Image7.png)
![screenshot](http://3.bp.blogspot.com/-ELD1YYPTb1w/UPL0S9pnV6I/AAAAAAAAAgA/1YLygdUemh0/s1600/Image9.png)

More details can be found [here.](http://reassembler.blogspot.co.uk/2013/01/cannonball-015-time-trial-mode.html)

### Continuous Mode

This is a new game mode. Play all 15 stages sequentially with no road split. This mode features its own high-score table.

## Additional Course Options

### Japanese Courses

The original Japanese release of OutRun had different track layouts to the final Western release. Overall, the game is tougher with sharper unforgiving hills, and more aggressive turns. 

This selection of tracks is less polished; Coconut Beach is nowhere near as rich in terms of design and the overall difficulty curve doesn't feel as good. 

However, it's great to see the evolution of the track design between versions. And Gateway has some cool twists and turns that were removed due to it becoming an easier stage in the Western version. 

![World Map](http://3.bp.blogspot.com/_G8-NchROEFI/S8N-R2-y9UI/AAAAAAAAABU/D0tkCXwcMas/s1600/0005.png)![Jap Map](http://1.bp.blogspot.com/_G8-NchROEFI/S8N-OHV7l4I/AAAAAAAAABM/hpdaRoK1JKc/s1600/0014.png)

Japanese tracks can be selected using the internal menu. Note that each set of tracks has its own high score table.

### Prototype Coconut Beach 

OutRun contains an early, unused version of Coconut Beach (aka Stage 1). It is significantly different from both the Japanese and World versions of this level. It's tougher, with sharper bends although the final chicane is missing.  You'll notice there are a few scenery changes, as well as small amounts of ground debris. There are also scenery errors with directional signs pointing the wrong way.

This track can be enabled in the game engine settings using the menu system.

### Customized Tracks

Bored of the existing OutRun tracks? You can make your own using [LayOut](https://github.com/djyt/layout/wiki) and play them in CannonBall. 

![LayOut Screenshot](https://camo.githubusercontent.com/3d38b618f848005f3b6e95c72173229cb5b24c67/687474703a2f2f6d6173736465737472756374696f6e2e636f2e756b2f6c61796f75742f73637265656e732f73637265656e73686f74312e706e67)

## Camera Views

There are a choice of three views: original, in-car and overhead. You can use the shift key to toggle between them, although this can be redefined. You can toggle the view at any point during gameplay. 

<img src="http://4.bp.blogspot.com/-HAZstwy1nS0/UrmyYzHn87I/AAAAAAAAA0U/A14aQz5xBxM/s1600/view1.png" width="300px">
<img src="http://1.bp.blogspot.com/-y7mlmhiYwRI/Urmyd1YpyJI/AAAAAAAAA0c/ly2iuSb7JEk/s1600/view2.png" width="300px"><img src="http://2.bp.blogspot.com/-lIZ3MpoEdmU/UrmymykuE_I/AAAAAAAAA0k/RK-VEvxffBk/s1600/view3.png" width="300px">

## Configuration Options

Basic configuration is available through the built in interface.
Advanced configuration is done by editing [config.xml](https://github.com/djyt/cannonball/blob/master/res/config.xml) manually. 

### Video Modes

**Window Modes**

CannonBall can be run in the following modes:

* Windowed (Can be scaled appropriately)
* Full-Screen Mode (Aspect ratio maintained. Borders may be present.)
* Full-Screen Stretch (Aspect ratio may be lost. No borders.)

**Vertical Sync**

CannonBall should v-sync in full-screen mode. For the OpenGL version, you may need to force a vertical sync at 60Hz in your driver settings. 

**Hi Res Mode**

![screenshot](http://2.bp.blogspot.com/-kV0N19zq2OM/UPxKRfseaHI/AAAAAAAAAhg/CO3NEMbaHzc/s1600/hires_mode.png)

The original game ran at 320x224. This mode doubles that resolution to 640x448. However, rather than simply doubling up the display, the sprites and road are rendered at a higher resolution where possible. 

More details can be found [here](http://reassembler.blogspot.co.uk/2013/01/cannonball-016-high-resolution-mode.html).

**Scanlines**

Simulate CRT scanlines. You can select the intensity of the scanlines.

![Screenshot](http://3.bp.blogspot.com/-mTEZd7VqUUw/UOhBUZPX0uI/AAAAAAAAAd8/qeO14VTkEts/s1600/scanlines.png)

In windowed mode, scanlines require a scale factor of 2 or more.  

**Frames Per Second**

The frame rate of the original arcade hardware is somewhat confusing. The game logic, road scrolling and therefore sprite zooming updates at 30fps. However, the horizon scrolls at 60fps. 

Cannonball provides three options:
* 30 fps mode.   (Useful for slower machines)
* Original mode. (Replicates the arcade hardware)
* 60 fps mode.   (The game engine runs at full 60 fps).

**Widescreen Mode**

![Widescreen Mode ](http://4.bp.blogspot.com/-DEYljkkPu5Q/UM5iQ-MW9DI/AAAAAAAAAbY/9VRu91QM_l8/s1600/widescreen1.png) ![Normal Mode](http://3.bp.blogspot.com/-KNzCt17yE9M/ULuPIVnns6I/AAAAAAAAAYQ/IPG4DPazXPI/s1600/cannonball1.png)

Extends the play area to widescreen. The internal resolution is set to 398x224, which is approximately a 16:9 aspect ratio. This means the screen is 25% wider and you get to see more of the game world. 

The tilemap x-scroll position is different, to compensate for tilemap wrapping. So the backdrop position will be slightly different to the normal mode.

### OutRun Engine Settings

**Game Time**

The time setting matches the dip switch setting of the original machine, with the exception of infinite time. The time setting does more than adjust the start time. More details can be found [here](http://reassembler.blogspot.co.uk/2009/11/extend-time.html).

* 0 = Easy      (80 seconds)
* 1 = Normal    (75 seconds) 
* 2 = Hard      (72 seconds) 
* 3 = Very Hard (70 seconds)  
* 4 = Infinite Time 

**Traffic Difficulty**

The traffic setting matches the dip switch setting of the original machine, with the exception of no traffic. The setting controls the number of traffic objects that can be spawned. This varies on a per-stage basis. More details can be found [here](http://reassembler.blogspot.co.uk/2009/11/extend-time.html).

* 0 = Easy
* 1 = Normal
* 2 = Hard
* 3 = Very Hard 
* 4 = No Traffic

**Gear Settings**

Change the gear shift behaviour. Useful to configure based on your target hardware.

* 0 = Manual    (Click to shift, for normal play)
* 1 = Manual    (Hold to shift, for cabinet play)
* 2 = Manual    (Separate Buttons for High/Low)
* 3 = Automatic (No need to change gear)

**Extra Level Objects**

For performance reasons, the original game has a limited number of object slots. On particularly busy levels, like Gateway, all the slots are used. This randomly causes elements from the level to be missing. The broken arches are an example of this. Setting this option fixes this issue. Disable it for the original experience.

This screenshot illustrates the problem on MAME:

![Screenshot](http://2.bp.blogspot.com/-Lpi7_WvSIVU/TyhetoRL5wI/AAAAAAAAAKo/NoloCOJ3SUw/s1600/0002.png)

More information can be found [here.](http://reassembler.blogspot.co.uk/2012/01/gateways-broken-arches.html)

**New Attract Mode**

Ever been frustrated by just how bad the attract mode AI is? Selecting this option enables a new attract mode that replaces the AI and cycles the camera views for added coolness. 

## Audio Settings

### Advertise Sound

Play sounds in attract mode.

### Preview Music

Preview the music tracks at the point of selection in-game. The original game did not have this option and you would not hear the audio track until the game started. 

### Fix Corrupted Audio

OutRun shipped with a corrupted ROM which contained some of the percussion samples used by the music tracks. Every music track bar Last Wave, is affected by this. Even the original sound track CDs, recorded from the production boards, contain the glitch!

The offending rom, **opr-10188.71**, appears to have a single bit stuck high (xx1xxxxx). The sample data is distorted as a result.

The samples in this file include the wood blocks and big cymbal crashes. The most noticeable difference is for Splash Wave, which uses many of these samples in it's introduction.

You can visually see the problem in the screenshot below. The bottom waveform is the glitched version. The top waveform is a corrected version. 

![Screenshot](http://2.bp.blogspot.com/-zn6in6BlhNk/UOhwnALSEeI/AAAAAAAAAeg/nJXtTPlB0t8/s400/waveforms.png)

The corrupt audio ROM can be patched using the [bspatch](http://www.daemonology.net/bsdiff/) tool. 

The file to patch against the audio rom can be found in the [following file](http://www.massdestruction.co.uk/outrun_enhanced_v103.zip). You will need the file entitled **patch-opr-10188.71**. Patch this against the original audio rom to produce the fixed file. 

The fixed file should be placed in the roms subdirectory. It can be toggled using the in-built configuration menu. 

### Custom Audio Tracks

Additional music can be added to Cannonball. This will appear in the music selection menu. You can either add music in streaming WAV format or BIN format ([extracted from the Nintendo 3DS or Switch versions](https://github.com/djyt/cannonball/wiki/Extracting-OutRun-Music-From-the-Switch)).

![Screenshot](http://3.bp.blogspot.com/-zl1uefT_KFk/UN-NkDghETI/AAAAAAAAAc0/ZRgJnLtf1fY/s1600/music_customize.png)

- You must edit the config.xml file to configure the music. You can see some examples already setup in the configuration. 
- Audio files should be placed in the 'res' subdirectory. 

Please note, I do not intend to support additional file formats like MP3. This is a decision to avoid bloating the codebase with third party libraries. Convert your files with a free audio editor like [Audacity](http://audacity.sourceforge.net/). I would recommend normalizing WAV files to ensure the volume is consistent. 

***
 
Copyright (c) 2012-2021 Chris White.

OutRun is a trademark of the SEGA Corporation. This project is not affiliated with SEGA in any way.