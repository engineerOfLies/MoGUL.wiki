Welcome to the MoGUL wiki!
Mosaic Game Utility Library. A suite of libraries designed to facilitate game programming. Taken as a whole it will be a comprehensive game engine library.
MoGUL is written in C with the goal of providing bindings to popular languages. As it is written it can be included natively in any C based language (C, C++, Obj-C)

# Libraries
MoGUL is a collection of libraries that can be used as a whole or taken in parts. The libraries are broken down into libraries that can be used independently from the rest of MoGUL, the core set of graphics related libraries and optional extension libraries.

* mgl_types - [complete] - a library of type aliases. Mostly bult from the SDL standard types, but also provides some common types that will be useful in games in general such as vectors (the math construct, not the linked list) and matrices. mgl_dict is a complex generic type that will work well storing config data loaded from JSON, XML or YAML
    * mgl_rect - An axis aligned rectangle library.  Wraps SDL_Rect and provides some related functions
    * mgl_vector - A library that provides types for 2d, 3d and 4d vectors and related functions.
    * mgl_dict - a dictionary type primary used for supporting config.  Dictionaries are built on hashes, lists and strings.
    * mgl_text - support for finite length strings. Used frequently in config
* mgl_logger - a simple logger with support for different logging levels. Support for logging in a separate thread.
* mgl_resource - a resource manager "class" that allows the automatic tracking of use and cleaning up of any type of "resource" such as image or audio files or in-project constructs such as entities and windows.
mgl_config - a config file parser and resource manager. Will support xml, json and yaml when complete. Converts config files to MglDict.
    * mgl_json_parse - translation from libjansson json_t to mgl_dict
    * mgl_yaml_parse - yaml parser using libyaml, parses it to mgl_dict
    * mgl_xml_parse - [in progress] - xml parser using expat, parses it to mgl_dict

## Stand Alone

These libraries provide useful utility for the C language that the rest of MoGUL will use, but these are not dependent on the rest of MoGUL.  These might find use outside of any game project.