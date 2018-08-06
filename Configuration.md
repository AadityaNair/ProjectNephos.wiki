Following are the currently available configuration options and how they are grouped as sections. The file format is default format for [configparser]

### [google] 
For all options to interact with Google.
  * `client_secret_location`: The location of the client secret for the file. This file should actually exist for operation
  * `auth_token_location`: Where to save the obtained auth token. This will be autmatically obtained from google.  

For more information on the above items refer [here]

### [downloads]
* `temp_save_location`: Location for most temporary files.
* `local_save_location`: This is where the final processed files be stored.

### [recording]
*`db_location`: where the database should be created.
* `multicat`: Path to the multicat binary
* `ccextractor`: Path to the ccextractor binary
* `bind`: For multicat. Specify which local IP to bind
* `logs`: Folder where to store logs.

### [ftp]
* `host`: Hostname/IP of the FTP server.
* `port`: Port the FTP server is listening to.
* `username`: Login username.
* `password`: Login password

### [others]
* `backends`: Space-separated list of all the backends to use.

Note: While all the option names are here to stay, there is a slight chance that the option section may change.

[configparser]: https://docs.python.org/3/library/configparser.html
[here]: https://developers.google.com/identity/protocols/OAuth2WebServer
