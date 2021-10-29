# use config.properties to define the program operation:
* `language.suffix` <- the language to look subtitles for, must be 2 letters [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)
* `opensubtitles.password`
* `opensubtitles.username`
* `opensubtitles.useragnet` <- alternative to the username(email)/password combo, for developers that asked for api access in OS. the program will prefer username/password over useragent.
* `ktuvit.username`
* `ktuvit.password`
* `watch.directories` <- which directories to watch for changes. on Windows, comma separated, use double backslash (e.g. C:\\\folder\\\name).
* `watch.ignorekeywords` <- the watch feature will ignore files that contain these keywords, comma separated (e.g. theme,practice,prison).
* `log.level` <- choose log level for increased verbosity. default is INFO. if you see any bug, configure this to be DEBUG/FINEST ([more options](https://docs.oracle.com/javase/8/docs/api/java/util/logging/Level.html))


format should be:
`property=value`


an example configuration file can look like:
```
language.suffix=.he
opensubtitles.username=username
opensubtitles.password=password
ktuvit.username=username
ktuvit.password=complexpassword
opensubtitles.useragnet=agent
watch.directories=C:\\folder\\name
watch.ignorekeywords=theme,practice,prison
log.level=DEBUG
```
