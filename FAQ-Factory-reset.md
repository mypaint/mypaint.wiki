*Part of the MyPaint [[FAQ]].*

******

### How do I reset all settings to the installation defaults?

This can be done easily by removing MyPaint's settings.
Either delete the entire settings folder
(this will also remove any custom brushes etc.),
or just the relevant file found in the settings folder
(windowpos.conf or settings.conf or brushes/order\*.conf for instance).

On GNU/Linux this folder is called ".mypaint" in older versions of
MyPaint and is found in your home directory (\~). Please note that on
such systems folders that start with "." are hidden. In newer versions
of MyPaint - currently just development ones - look in
"\~/.config/mypaint" for configuration files and
"\~/.local/share/mypaint" for data files like brushes and backgrounds.

On Windows it should be
either "C:\\Documents and Settings\\YOURUSERNAME\\.mypaint"
or "C:\\Users\\YOURUSERNAME\\.mypaint"
depending on your version of Windows.

