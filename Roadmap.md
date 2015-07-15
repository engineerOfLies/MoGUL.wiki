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

### mgl_callback
Callbacks are (data, function pointer) pairs to be used whenever a callback is appropriate.  mgl_types defines a number of a support functions for the allocation, deletion, copying and setting values of an mgl_callback.

### mgl_vector
mgl_vector defines a number of vector types (not to be confused STL vectors) that are commonly used in drawing, physics and game applications.
* MglVec2D - a 2D vector containing MglFloat values for x,y
* MglVec3D - a 3D vector containing MglFloat values for x,y,z
* MglVec4D - a 4D vector containing MglFloat values for x,y,z,w - commonly used as a color value where x=>r, y=>g, z=>b, w=>alpha
mgl_vector defines a number of functions for each type including:
* mgl_vec#d(x,y,...) - sets and returns a vector of the dimensions provided.  eg: mgl_vec2d(3,7.8) returns an MglVec2D with values x = 3 and y = 7.8
* mgl_vec#d_set_angle_by_radians(output,angle) - sets the ouput vector a unit vector rotated to angle provided.
* mgl_vec2d_angle() - returns the angle of a vector in 2D space.
* mgl_angle_between_degrees(a,b) - returns the angle between the two angles. Takes into account wrapping around 0 and 360 units are degrees

### mgl_dict
### mgl_rect
### mgl_text
### mgl_matrix
## Mgl Logger
### mgl_logger
## Mgl Resource
### mgl_resource
## Mgl File
**_TODO_**

### mgl_file
**_TODO_**
mgl_file will provide loading from and saving data to disk in an architecture agnostic format.  Support for loading from compressed files will also be provided. 

## Mgl Config
The config library is build on Mgl Resource to provide a config file resource manager.  It abstracts parsing multiple config file formats and converts them into the common Mgl Dictionary type, MglDict.

### mgl_config
The config resource manager.  mgl_config.h is the only file required to include in your project to use it.

### mgl_yaml_parse
Uses libyaml to parse yaml files into MglDict.

### mgl_json_parse
Uses libjansson to parse json files into MglDict.

### mgl_xml_parse
**_TODO_**
Will use expact to parse xml files into MglDict.

# Graphics Core Libraries
## Mgl Graphics
### mgl_draw
Currently supports the rendering of:
* pixels
* lines
* aligned rectangles
* cirlces
* bezier curves
* curved line sequences

**_TODO_**
* triangles

### mgl_shape
provides simple shape information.  Currently only supports line sequences.

**_TODO_**
* mgl_shape abstraction - meant to be a union of all shape data types
* Polygons

### mgl_sprite
### mgl_actor
### mgl_svg
**_TODO_**
Depends on mgl_xml_parse.  Will be a library for loading and rendering SVG files.

### mgl_particle
**_TODO_**

mgl_particle will be a lightweight particle effects library.  Particles are simple, non physics interacting special effects.  They can be made with pixels, shapes or even actors.

# Extension Libraries
## Mgl Audio
### mgl_audio
### mgl_music
### mgl_sound
## Mgl Level
### mgl_camera
 * MglCamera - The 2D "camera" is a rectangle that keeps track of a rendering context.  Support for multiple cameras is provided if your project has a need.  Provides a position mutation function so anything be drawn relative to the camera position.
### mgl_level
* MglLevel - The Mogul library's level system is meant to work for a variety of game types.  The level type is built from layers that can be made of tilemaps, parallax backgrounds, flat images or collision spaces.  

### mgl_parallax
 * MglParallax - A system that can layer multiple background images and adjust positions relative to each other and the camera position.  This allows you to create the illusion that some background images are further away than the foreground.

### mgl_tileset
 * MglTileSet - A set of tile data that will be used in the tile map.  Tilesets allow you specify default tile size and specify some tiles as taking up more than one tile space.

### mgl_tilemap
 * MglTileMap - System supports an array of tiles that reference the tileset.  The tilemap is what is used to draw a tile-based level and will be used to provide collision masks to the collision context

### mgl_collision
**_TODO_**

 * MglCollision - Wrapper for a Chipmunk physics space.  One of the types that will be available for a level layer.  

### mgl_mapgen
**_TODO_**
randomly generates tile maps based on settings

### mgl_path
**_TODO_**
provides a threaded path finding system to work with the tile system.  Fed a node map and it will pre-calculate paths and serve up paths on demand.

## Mgl Entity
**_TODO_**
The entity framework provided for the Mogul Library will support basic entity / level integration, support for custom callbacks for entity events (thinking, touching, taking damage, pre- and post- physics processing) as well as any extra data your game require as a dictionary or a void pointer.

### mgl_entity
**_TODO_**
The Mogul Entity is the generic entity type that all game entities will be made of.

### mgl_projectile
**_TODO_**
Projectiles are provided as a common entity type that is used in many games.

### mgl_static_entity
**_TODO_**
Static entities will be level based entities that provide support for common objects like player spawn points, event triggers, doors, switches, level exits, traps and containers (Chests)

### mgl_pickup
**_TODO_**
Pickup entities are for the types of entities that go away when picked up.

## Mgl UI
**_TODO_**

### mgl_component
A widget library for building window components such as labels, buttons, lists, sliders, etc

### mgl_window
A window rendering stack.  Windows will contain component contexts for drawing widgets and provide means to catch user input

# MGL
**_TODO_**

## mgl.h
**_TODO_**
mgl.h will be interface that simplifies initializing all mgl sub systems.  It will wrap all mgl_*_init() functions in one central mgl_init();

# Other Notes
* I want to switch all config files to list object type at the start.  Ie:  Instead of just jumping into sprite config have the sprite config inside object "sprite", instead of jumping into graphics system data, wrap all of that in the object "graphics_system".  This should allow for def files to be more easily packed within others and to support a little more data validation.
* I want to setup CMake for this project.