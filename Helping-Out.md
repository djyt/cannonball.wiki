## Contacting Me

I would be delighted to help and support you with attempts to port Cannonball to another platform.  
I can be e-mailed here: ![E-Mail](http://www.javagear.co.uk/images/email.png)


## Contributing Code

The **master** branch always contains the latest released version of Cannonball.  
Older versions are tagged, in case you want to revert to an older version of the codebase. 

The **develop** branch contains work in progress. It may not be stable, it may not run, it may not compile. 

I review all code that ends up back in the main codebase. You can send me code as a git patch, and I will integrate as necessary. If you have a better proposal, let's discuss. 


## About The Codebase

The original OutRun code has been ported from 68000 assembler. That codebase, like many games of its era, is not particularly clean or well structured. 

When creating Cannonball, my focus was on accuracy and ensuring the engine was a true representation of the original game. As such, the ported C++ code isn't particularly well structured or object orientated either. This is something I hope to resolve over time (albeit slowly). 

Having said that, it is both extendible (as evidenced by the new feature) and portable. And these were two of my initial goals.


## Creating Ports 

Where possible, I like to avoid **#ifdef SOME_PLATFORM** statements in the code. This soon gets unwieldy. Instead, I would rather encapsulate platform specific code in unique classes. Hopefully, if your target platform supports SDL, the changes should be minimal. 