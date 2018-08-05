# Installation
After [downloading](https://github.com/CookieHoodie/osu-songs-collector/releases) the installer, run it and follow the instructions to install the program.

It is recommended to install it in the default location to avoid problems if future versions come out.


# First launch
In the first launch, you'll be prompted to select osu! shortcut on your desktop. If you don't have a shortcut, you can go into your osu! installation folder and choose the osu!.exe.


# Subsequent launches
In the subsequent launches, the main interface will directly be shown if no change in songs are detected. Otherwise, an update will be performed before the main interface is shown. See [here](https://github.com/CookieHoodie/osu-songs-collector/wiki/User-Manual#how-change-in-songs-are-detected-and-managed) to know what is and is not detected.


# Main interface
The main interface is where your songs list is displayed. 
* Menu

* Header

* Table

***

# How change in songs are detected and managed
During launching, only metadata (i.e. the number of beatmaps) is checked and compared. If you add and delete the same number of beatmaps while you're playing, it won't be detected. Consequently, any change in date added (it can change if you update an existing song) is also not detected.

In that case, you might want to manually perform 'check for new songs' action under File menu in the main interface to detect and apply the changes.

#### *This program depends on [osu!.db](https://osu.ppy.sh/help/wiki/osu!_File_Formats/Db_(file_format)#osu!.db) to check ,update, and store the songs' data. If you add or delete any songs while you're playing osu!, the osu!.db is not updated until you quit the game, which means that you need to quit the game first before any change can be detected.


# Fixing corrupted program
The data used by this program is likely to corrupt if the program is killed abruptly while loading and storing songs data in the first launch. In that case, the main interface will still be shown in the next launch but with no data shown. Perform 'Reset all data' action under File menu if that happens.
