# As package (recommended)
**Spider Monkey Panel 1.6.1 or higher is required**. Only stable releases are supported.

Download the package zip file at the releases page, and import the file 'as is' using the package manager at the Spider Monkey Panel Configuration window. Then close these SMP windows and follow the instructions at the UI.

![image](https://user-images.githubusercontent.com/83307074/236961773-89e1ac08-f06b-486d-bb84-f9226896d60d.png)

Additionally, some fonts are required on the system. They can installed by double clicking on the ’.ttf’ files and then selecting the ’install’ option (requires Admin rights):
- Font Awesome (v4.7.0 or greater): found at ’.\ resources\fontawesome-webfont.ttf’

Dependencies may be found at the package folder, by clicking at ’Open folder’ on the ’Script Package Manager’ window:

![layout_04](https://github.com/regorxxx/Playlist-Manager-SMP/assets/83307074/5d3ef079-c7e9-481c-b49f-8f8cf4e3c776)

# As script file (not recommended)
**Spider Monkey Panel 1.6.1 or higher is required**. Only stable releases are supported.

Copy all files from the zip into ’YOUR FOOBAR PROFILE PATH\scripts\SMP\xxx-scripts´. If the folders don’t exist, create them. Any other path WILL NOT work without editing the scripts. (see ’_TIPS_and_INSTALLATION_vX.X.jpg’). Multiple scripts may share some files (specially helpers) so overwrite if asked to do so. Then load the script named ’playlist_manager.js’ into a SMP panel within foobar.

* For standard installations: ’C:\Users\yourUser\AppData\Roaming\foobar2000\scripts\SMP\xxx-scripts\...’
* For portable installations >= 1.6: ’.\foobar2000\profile\scripts\SMP\xxx-scripts\...’
* For portable installations <= 1.5: ’.\foobar2000\scripts\SMP\xxx-scripts˙..’

## Note on upgraded portable installations
If you upgraded to >1.6 from an older portable version then it may be possible that the ’profile’ folder does not exist. In such case you have to create it and move all the configuration folders/files to it (ask for support at the forums in this case).

Additionally, some fonts are required on the system. They can installed by double clicking on the ’.ttf’ files and then selecting the ’install’ option (requires Admin rights):

* Font Awesome: found at ’.\ resources\fontawesome-webfont.ttf’

# Portable installations tip
When the script finds it’s being loaded within a portable installation, it will set the default paths using relative paths. It will also warn with popups and/or the console about the -non recommended use of absolute paths on portable installations. For more info see the [PDF Manual](https://github.com/regorxxx/Playlist-Manager-SMP/blob/main/readmes/playlist_manager.pdf).

# Multiple panels
Multiple panels are allowed without any special requisite. Note all panels will use by default the same cache (to speedup their processing). Some features may require every panel to have different names, it will be warned via popups.

# Updating from older script versions
There is nothing special to do but following the standard installation steps and overwriting all files as needed. In case an update changes something or requires an additional step, that will be warned on the release itself.

# Nightly versions
it's possible to download the more recent version directly from the repository, instead of the releases page. In such case it's possible that some changes are not fully tested; the list of "unreleased" changes is always shown -and updated- at the [changelog](https://github.com/regorxxx/Playlist-Manager-SMP/blob/main/CHANGELOG.md). The installation instructions are the same than the other cases (except when using packages, since they must be [rebuilt](https://github.com/regorxxx/Playlist-Manager-SMP/wiki/Package-builder)). You have 3 options:
- Download an automatic package [built from GitHub](https://nightly.link/regorxxx/Playlist-Manager-SMP/workflows/build/main/file.zip) (using the latest commit).
- Download the repository and create the package by [yourself ](https://github.com/regorxxx/Playlist-Manager-SMP/wiki/Package-builder)).
- Install as script file.

To download the current repository, look below:

![image](https://user-images.githubusercontent.com/83307074/212145898-407646da-237b-4dae-b8c5-59e7e13f3751.png)