This page shows what is done and what is planned for when this project is complete.
# Stand Alone Libraries
## Mgl Types
a library of type aliases. Mostly bult from the SDL standard types, but also provides some common types that will be useful in games in general such as vectors (the math construct, not the linked list) and matrices.

### mgl_types
mgl_types defines basic types:
* MglInt - common signed integer - size is determined by architecture
* MglUint - common unsigned integer - size is determined by architecture
* MglFloat - common floating point number - size is determined by architecture
* MglUI8 - Unsigned 8 bit integer
* MglSI8 - signed 8 bit integer
* MglUI32 - unsigned 32 bit integer
* MglSI32 - signed 32 bit integer
* MglUI64 - unsigned 64 bit integer
* MglSI64 - signed 64 bit integer
* MglBool - technically an unsigned 8 bit integer, but additional support to evaluate strings as MglBools

mgl_types also defines some useful constants:
* MGL_RADTODEG - scaling factor to convert radians to degrees
* MGL_DEGTORAD - scaling factor to convert degrees to radians
* MGL_2PI - Pi * 2, a whole circle
* MGL_EPSILON - a really tiny floating point value used to adjust floating point math to account for precision error.

mgl_types also defines some macros:
* mgl_random() - returns a random floating point number between 0 and 1 [ahem 'borrowed' from Id Software's Quake 2 source]
* mgl_crandom() - returns a random floating point number between -1 and 1 [ahem 'borrowed' from Id Software's Quake 2 source]
* MIN(a,b) - if its not already defined, mgl_types defines the macro that returns the least of two '<' comparable values
* MAX(a,b) - if its not already defined, mgl_types defines the macro that returns the largest of two '>' comparable values

mgl_types also defines a callback type:
* mgl_callback - Callbacks are (data, function pointer) pairs to be used whenever a callback is appropriate.  mgl_types defines a number of a support functions for the allocation, deletion, copying and setting values of an mgl_callback.

### mgl_vector
### mgl_dict
### mgl_rect
### mgl_text
### mgl_matrix
## Mgl Logger
### mgl_logger
## Mgl Resource
### mgl_resource
## Mgl File
### mgl_file
# Graphics Core Libraries
## Mgl Graphics
### mgl_draw
### mgl_shape
### mgl_sprite
### mgl_actor
# Extension Libraries
## Mgl Audio
### mgl_audio
### mgl_music
### mgl_sound
## Mgl Level
### mgl_level
### mgl_parallax
### mgl_tileset
### mgl_tilemap
### mgl_mapgen
### mgl_path