MoGUL is designed to be highly configurable.  To this end as much as of the engine as possible has been implemented to support configuration options.  Most sub systems have the option to be configured through hard coded options or by config file.

### Config Files
MoGUL seamlessly supports YAML and JSON files with XML on the horizon.  Config files are loaded through mgl_config, the config file resource manager.  This operates as a MRU resource manager, so frequently accessed config files will remain in cache while active.  MoGUL config parses the file into an MglDict for ease of use.
## Usage
    #include <mgl_config>
    ...
    mgl_config_init();
    ...
    MglDict *data;
    MglConfig *conf = mgl_config_load("config.def");
    ...
Once you have a valid config file handle, you can access the dictionary information like so:

    data = mgl_config_get_dictionary(conf);
    mgl_dict_get_hash_value_as_line(filename,data,"filename");
    mgl_dict_get_hash_value_as_int(&frameWidth,data,"frameWidth");
    mgl_dict_get_hash_value_as_int(&frameHeight,data,"frameHeight");

When you are done with the config data, just free it:
    
    mgl_config_free(&conf);
Note that MoGUL free functions take pointers to pointers.  They help you to never forget to change your pointers to NULL when done, by doing that step for you in the free function.