## What is Cannonball?

Cannonball is a program which allows you to play an enhanced version of Yu Suzuki's seminal arcade racer, OutRun, on a variety of systems. 

Cannonball is not an emulator; it is a complete rewrite of the original game into portable C++.

## Getting Started

You will need the OutRun Revision B ROMs. No other set will work. They must be named correctly and placed in the roms subdirectory.

## Configuration Options

Currently, configuration is done by editing **config.xml** manually. In the future, there will also be a front-end menu system. 

**Frames Per Second**

The frame rate of the original arcade hardware is somewhat confusing. The majority of the game logic, road scrolling and therefore sprite zooming updates at 30fps. However, the horizon scrolls at 60fps. 

Cannonball provides three options:
* 30 fps mode.   (Useful for slower machines)
* Original mode. (Replicates the arcade hardware)
* 60 fps mode.   (The game engine runs at full 60 fps).

**Video Modes**

You can select between a window and full-screen. The original game runs at 320x224. Scaling beyond this could incur a performance hit on underpowered platforms. 

**Full-Screen Mode**

For full-screen mode, Cannonball retains the existing resolution your monitor is set to and scales the screen appropriately. This is to avoid problems with widescreen LCD monitors stretching lower resolution images. If you run into problems in full-screen mode, change your desktop resolution before starting Cannonball.

The image can be stretched to fit the entire screen at the expense of maintaining the true aspect ratio.

**Windowed Mode**

There is an option to toggle the scale factor. 
