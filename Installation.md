# Installation #
Simply unpack and run the `JTabletPresenter.jar` file.

## Hints ##
### Windows ###
If you have Java installed, it should be possible to directly run the `.jar` file.

If you want to use the `.bat` files, the PATH environment variable must be set correctly for `javaw.exe`. (Computer -> Properties -> Advanced System Settings -> Advanced -> Environment Variables -> Under System Variables search for "`Path`" and add "`;<Path to java bin>`")

### Linux ###
If you have a Java Runtime installed, everything should work without problems. The jar can be started via `start.sh` (adds "." to the searchpath for native libraries).

On some machines it is required to copy the `libfreetype.so.*` to the binary directory as `libfreetype.so`.