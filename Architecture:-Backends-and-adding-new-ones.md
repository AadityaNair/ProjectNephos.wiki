Backends are places where you store your recordings. The API has been constructed in such a way that it is very easy to add a new one. Currently we have in place, a Drive backend and an FTP backend. 

All backends are collected in one file, `storage.py`. This is the only interface available to other parts of the program. The job for `storage.py` is simple. Make all available backends available from a single interface. It also allows us to upload to multiple backends at once. The config lets the program know which backend to use during run time.

To add a new backend, following things need to be done.
1. Code the new backend file. This file contains a class which contains all the functions defined in the `storage.py` class.
2. Import that class into `storage.py` and add the class to the `options` dict.
3. Enable that option in the config.

More info on the config in the Configuration page.