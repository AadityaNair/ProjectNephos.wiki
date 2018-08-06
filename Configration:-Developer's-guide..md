Almost all objects in Project Nephos get passed a `config` object. This contains all the predefined configuration options from `config.ini`.  This object is created in the `config.py` file. 
We use `confiparser` to parse the `config.ini` file.

There are two important parts to this file. 
The *default_values* is a nested dictionary that stores default values in case some options are omitted in the config.ini file. This is structured as `{section1: {key1: value1, key2: value2, ...}, section2: {} ...}`

An object of class `Configuration` is the one that is passed along as the config object. This is built over the default configparser which lacked some features. The major advantage of this is that it allows us to access the config in a dictionary format. The statement `config[section, key]` refers to the value of `key` is section `section`. Note this is not a regular nested dict. The section and key are passed in the same index. It also provides some other minor features.
1. Convert relative paths to absolute paths.
2. Convert string booleans to actual Python booleans.  
