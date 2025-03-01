# As package (recommended)
**[Spider Monkey Panel](https://theqwertiest.github.io/foo_spider_monkey_panel/) 1.6.1+** or **[JSplitter](https://foobar2000.ru/forum/viewtopic.php?t=6378) 3.6.1.0+ is required.** Scripts are compatible with both components and both may be installed at the same time; check this [page for more info](./SMP-vs-JSplitter-notes).

Download the package zip file at the releases page, and import the file 'as is' using the 'Package manager' at the Spider Monkey Panel/JSplitter Configuration window. The 'Package manager' can be found at the panel menu (**Shift + Win + R. Click anywhere on the panel**), at 'Configure panel...'.

![image](https://github.com/user-attachments/assets/4026258e-d456-40de-94d1-9187b94cdeac)![image](https://github.com/user-attachments/assets/6634296c-f36d-41c8-839e-c3d8e6909fb3)

Click on 'Import' and load the package zip file previously downloaded. Then select it at the list (as shown on the right window).

![image](https://user-images.githubusercontent.com/83307074/236961773-89e1ac08-f06b-486d-bb84-f9226896d60d.png)

Close all these SMP windows and follow the instructions at the UI.

# Dependencies
**Additionally, some fonts are required on the system**. They can be installed by double clicking on the ’.ttf’ files and then selecting the ’install’ option (requires Admin rights):
- Font Awesome (v4.7.0 or greater): found at ’.\resources\fonts\Font Awesome 4.ttf’.
- Arial Unicode MS: should already come with Windows, otherwise found at ’.\resources\fonts\Arial Unicode MS.ttf’.
- Segoe UI: should already come with Windows, otherwise found at ’.\resources\fonts\Segoe UI.zip’.
- Tahoma: should already come with Windows.

If any font is missing, warnings will be shown with popups and instructions to fix it.

In general, dependencies can be found at the package folder (within the '_resources' subfolder), by clicking at ’Open folder’ on the ’Package Manager’ window:

![layout_04](https://github.com/regorxxx/Playlist-Manager-SMP/assets/83307074/5d3ef079-c7e9-481c-b49f-8f8cf4e3c776)

# As script file (not recommended)
**[Spider Monkey Panel](https://theqwertiest.github.io/foo_spider_monkey_panel/) 1.6.1+** or **[JSplitter](https://foobar2000.ru/forum/viewtopic.php?t=6378) 3.6.1.0+ is required.** Scripts are compatible with both components and both may be installed at the same time; check this [page for more info](./SMP-vs-JSplitter-notes).

Copy all files from the zip into ’YOUR FOOBAR PROFILE PATH\scripts\SMP\xxx-scripts´. If the folders don’t exist, create them. Any other path WILL NOT work without editing the scripts. (see ’_TIPS_and_INSTALLATION_vX.X.jpg’). Multiple scripts may share some files (specially helpers) so overwrite if asked to do so. Then load the script named ’playlist_manager.js’ into a SMP panel within foobar. You will have to install any dependencies found within the '_resources' subfolder.

* For standard installations: ’C:\Users\yourUser\AppData\Roaming\foobar2000\scripts\SMP\xxx-scripts\...’
* For portable installations >= 1.6: ’.\foobar2000\profile\scripts\SMP\xxx-scripts\...’
* For portable installations <= 1.5: ’.\foobar2000\scripts\SMP\xxx-scripts\...’

# Portable installations tip
When the script finds it’s being loaded within a portable installation, it will set the default paths using relative paths. It will also warn with popups and/or the console about the -non recommended use of absolute paths on portable installations. For more info see the [PDF Manual](https://github.com/regorxxx/Playlist-Manager-SMP/raw/main/readmes/playlist_manager.pdf).

## Note on upgraded portable installations
If you upgraded to >1.6 from an older portable version then it may be possible that the ’profile’ folder does not exist. In such case you have to create it and move all the configuration folders/files to it (ask for support at the forum in this case).

# Multiple panels
Multiple panels are allowed without any special requisite. Note all panels will use by default the same cache (to speedup their processing). Some features may require every panel to have different names, it will be warned via popups.

# Updating from older script versions
There is nothing special to do but following the standard installation steps and overwriting all files as needed. In case an update changes something or requires an additional step, that will be warned on the release itself.