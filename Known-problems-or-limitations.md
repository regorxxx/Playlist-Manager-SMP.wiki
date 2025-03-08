## Crash at startup when trying to load the script on a panel on portable installs
After loading a script into a panel, the panel may crash if foobar does not has the required [full] access to the folder where the scripts reside. This may happen in portable installations since Win 11 restrict permissions to folders outside 'Program Files' or 'Users'. Ask at foobar forums for support.

## Crash -without known reason- at startup when trying to load the script on a panel
The error will warn about script files not being found, although they are in place. This is due to incorrect relative path handling on some systems. In such case, take a look at the ’_switchPaths.zip’, decompress it and follow its instructions. Scripts will be automatically edited to use absolute paths at script loading, thus fixing the problem. The cmd file (.bat) will have to be rerun on future playlist manager updates. Obviously this is only a workaround and a proper fix is expected on posterior SMP releases.

## Warning popup about a script being unresponsive
**This is not an script error but an SMP feature to avoid scripts blocking the entire software** (please don't report it). It's common for processor intensive tasks which require more time to finish (just press continue). Clicking 'stop the script' will crash the panel.

![Warning](https://user-images.githubusercontent.com/83307074/168666894-07541858-6a65-401d-ab41-517a3f1d69d1.PNG)

Since some operations may need more time than usual, to avoid seeing the popup, it’s recommended to change the timer at configuration **to the highest value allowed**. **NOTE: JSplitter allows to set it to 0 to disable it.**

![Figure 127: Slow script warning at advanced configuration.](https://user-images.githubusercontent.com/83307074/167659463-08ac6796-85af-4d00-8d85-8438e1d705e3.png)

## Wrong code-page identification while reading text files
Reporting wrong values at some instances. This usually happens while reading playlist files or importing tracks lists, with track names or artists using exotic chars (ä,â, ...) getting corrupted. Multiple code checks have been added to minimize these situations in any case.

## The instances manager will fail tracking panels if a panel crashes
Thus after reloading a panel, it will consider there is only one instance of Playlist Manager even if there are multiple ones. A restart of Foobar2000 is required to fix it or reloading all other Playlist Manager panels. Note this is only a temporal problem (until next startup) and it only affects cache calculation in any case (if it needs to be re-calculated, it will be done on all the panels in parallel).

## Playlist files can not be restored on network drives
Network drives don’t have Recycle Bin by default, so files are permanently deleted without possible restoration. This affects to deleted playlist files before updating, backups, etc. As a workaround, the Recycle Bin may be configured to include additional folders/drives. No further support will be given related to this (not an script related topic).

## Auto-backup (7za) is not working as expected on some OS'es
CMD tools may fail on Unix systems when using Wine prefixes. In particular, for 7za, since the binaries are run via command line using bat files, OS Architecture must be matched (x64, ...). Some measures have been taken to account for it automatically, since the 64 bit binaries are preferred for performance. No further support will be given (although it's possible to replace the 64 bit binaries with 32 bits versions).