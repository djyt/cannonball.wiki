## What is Cannonball?

Cannonball is a program which allows you to play an enhanced version of Yu Suzuki's seminal arcade racer, OutRun, on a variety of systems. 

Cannonball is not an emulator; it is a complete rewrite of the original game into portable C++.

## Getting Started

You will need the OutRun Revision B ROMs. No other set will work. They must be named correctly and placed in the roms subdirectory.

## Configuration Options

**Frames Per Second**

The frame rate of the original arcade hardware is somewhat confusing. The majority of the game logic, road scrolling and therefore sprite zooming updates at 30fps. However, the horizon scrolls at 60fps. 

Cannonball provides three options:
* 30 fps mode.   (Useful for slower machines)
* Original mode. (Replicates the arcade hardware)
* 60 fps mode.   (The game engine runs at full 60 fps).