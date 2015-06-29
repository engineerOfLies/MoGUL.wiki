Many internal MoGUL systems work with config files to configure internal systems and to describe certain assets.  To work with then you can find samples in the code base under the `/test` folder of any sub library.  Here are the fields that each system would expect for any config file.
#mgl_graphics
The graphics system looks for these fields in config:
* **"renderWidth"** - [uint] _1200_ The desired width of the game window
* **"renderHeight"** - [uint] _700_ The desired height of the game window
* **"fullscreen"** - [bool] _True_ If you want your game to be full screen (true) or windowed(false)
* **"windowName"** - [string] _"mgl game"_ The name to show up in the window title bar
* **"frameDelay"** - [uint] _16_ The desired milliseconds to wait between rendering frames.  Defaults to 30.
* **"backgroundColor"** - [vec4d] _"0,0,0,0"_ The background fill color for new frames.  Irrelevant if you have a background image or full screen graphics.
* **"printFPS"** - [bool] _true_ If the game should log the running frames per second.

##mgl_sprite_init
The sprite resource manager looks for these fields:
* **"maxSprites"** - [uint] _1024_ The maximum amount of sprites you want to support at one time.
* **"defaultFramesPerLine"** - [uint] _16_ The default amount of frames per line sprites 

###MglSprite
To load a sprite from config, define a file with these fields:

 - __"filename"__ - [string] _"images/sample.png"_ The filename for the image file holding the sprite sheet
 - __"frameWidth"__ - [int] _32_ The width of an individual frame.  Defaults to -1 which means to use the whole image width
 - __"frameHeight"__ - [int] _32_ The height of an individual frame.  Defaults to -1 which means to use the whole image height
 - __"framesPerLine"__ - [int] _16_ How many frames per line in the sprite sprite sheet,defaults to 16
 - __"redSwap"__ - [vec4d] _"255,255,0,255"_ If set, this will swap any pure red colors in the sprite image to the color provided. Using the original color's intensity
 - __"greenSwap"__ - [vec4d] _"255,255,0,255"_ If set, this will swap any pure green colors in the sprite image to the color provided. Using the original color's intensity
 - __"blueSwap"__ - [vec4d] _"255,255,0,255"_ If set, this will swap any pure blue colors in the sprite image to the color provided. Using the original color's intensity
 - __"colorKey"__ - [vec4d] _"255,255,255,255"_ If set, this sprite will treat any color matching as a clear color.
