Many internal MoGUL systems work with config files to configure internal systems and to describe certain assets.  To work with then you can find samples in the code base under the `/test` folder of any sub library.  Here are the fields that each system would expect for any config file.
#mgl_graphics
##mgl_sprite_init
The sprite resource manager looks for these fields:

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
