# Catalog default paths

1. Config location - There the config stores. Connections (Local, WMS, TMS, DataBases etc.)
2. Cache location - WMS, TMS and other caches
3. Data location - GDAL_DATA, PROJ4 and etc.
4. Default root local connections
5. Connection store location (Services, Databases, etc.)

```
<APPNAME> may be manager, qgis2, glviewer
```

# Android

```
1. <APPROOT>/files/settings
2. <SDCARD>/NextGIS/cache, <APPROOT>/cache
3. <APPROOT>/files
4. <APPROOT>, sd card mount points /storage/... or /mnt ?
5. <APPROOT>/files/settings/connections

Tree looks like:
SDCARD
|-+ Android
| |-+ data
|   |-+ com.xxx
|     |-+ files
|     | |- maps
|     | |- geodata
|     |
|     |- settings
|
|-+ NextGIS
  |- cache
  |- GDAL_DATA - ?
  |- projections - ?
```

# iOS

```
1. <APPROOT>/Library/Preferences
2. <APPROOT>/Library/Caches
3. <APPROOT>/Library/Application Support
4. <APPROOT>
5. <APPROOT>/Library/Preferences/connections

<APPROOT>/Library/Application Support
|- maps
|- geodata
|- GDAL_DATA
|- projections
```

# Mac OS X

```
1. ~/Library/Application Support/NextGIS/<APPNAME>
2. ~/Library/Caches/<APPNAME>
3. ~/Applications/NextGIS/Library/Frameworks/..., 
   ~/Applications/NextGIS/Applications/<APPNAME>.app
4. ~/, ~/Documents, ~/Downloads, ~/Public
5. ~/.config/NextGIS/<APPNAME>/connections
```

# Linux 

```
1. ~/.config/NextGIS/<APPNAME>
2. ~/.cache/<APPNAME>
3. ~/.local/share/<APPNAME>, /usr/share/<APPNAME>
4. ~/ - user home
5. ~/.config/NextGIS/<APPNAME>/connections
```

# Windows

```
1. C:/Users/<USER>/AppData/Local/NextGIS/<APPNAME>
2. C:/Users/<USER>/AppData/Local/NextGIS/<APPNAME>/cache
3. C:/Program Files/NextGIS/share/<APPNAME>
4. C:, D:, ... - all disks
5. C:/Users/<USER>/AppData/Local/NextGIS/<APPNAME>/connections
```