# **CAUTION
**Please wait for at least 5 to 10 seconds before launching this program or performing 'check for new songs' action if osu! game is just closed. Failing to do so can corrupt related data. Similar thing can happen if you try to launch both osu! game and this program at the same time.**

**Launching this program while you're playing should be fine, but it is not completely safe.**

**Best practice: don't open this program while osu! is still on and vice versa.**

***

# Installation
After [downloading](https://github.com/CookieHoodie/osu-songs-collector/releases) the installer, run it and follow the instructions to install the program.

It is recommended to install it in the default location to avoid problems if future versions come out.


# First launch
In the first launch, you'll be prompted to select osu! shortcut on your desktop. If you don't have a shortcut, you can go into your osu! installation folder and choose the osu!.exe. If by any chance the program is killed abruptly while storing the data and in the next launch no song is shown in the table, see [here](https://github.com/CookieHoodie/osu-songs-collector/wiki/User-Manual#fixing-corrupted-program) to fix it.


# Subsequent launches
In the subsequent launches, the main interface will directly be shown if no change in songs is detected. Otherwise, an update will be performed before the main interface is shown. See [here](https://github.com/CookieHoodie/osu-songs-collector/wiki/User-Manual#how-change-in-songs-are-detected-and-managed) to know what is and is not detected.


# Main interface
The main interface is where your songs list is displayed. Below are some important details.
* ### Menu
    * **File**
        * **Check for new songs** - force check for changes in songs and update subsequently if any
        * **Reset all data** - remove all stored data and restart. Use with caution.
    * **View**
        * **Show** 
            * **Items** - selected items will be shown in the table
        * **Display**
            * **Items** - only data related to selected item will be displayed in the table
   
* ### Header
    * **Total songs** - number of songs you have in osu! (not beatmaps)
    * **Currently visible** - number of visible rows in the table
    * **Selected** - number of checked rows
    * **Search bar**
        * works similar to osu! search bar
        * currently only length filter is supported. E.g. length<5 / length>=3:30 / ...
    * **Hide** - hide selected songs. Hidden songs can be viewed by selecting 'unhidden songs' in Display menu.
    * **Collect** - collect selected songs. This will open up a new options dialog.
    * **Music player**
        * **Repeat** - repeat the currently played song. If this is selected, no matter how the song will be repeated unless new song is clicked and played.
        * **Shuffle** - if this is selected, random song will be chosen and played when the current song ends. Otherwise, the songs are played sequentially according to their order in the table.
        * **Stop** - stop playing any song (not even the songs that are clicked) until play is clicked

* ### Table 
    * place where songs are shown
    * collected songs will have different background color in the table


# Options dialog
This dialog will be shown after 'collect' button in main interface is clicked. 
* **Folder path** - folder where the selected songs will be copied to

* **Filename format** - you can choose the format of filename you like for the to-be-collected songs here. Currently only few are supported and they are separated by dash (-) if 2 attributes are selected. If multiple songs have the same name, the 2nd song will have '(<length_of_song>)' appended after the song name, and the subsequent songs will have '(<occurance_num>)' appended. Currently there's no way to change this default behaviour. 

* **Check for duplicated songs** - only the songs you've selected are checked against, not the songs in the destination folder.

* **Collect** - start collecting the selected songs


***

# How changes in songs are detected and managed
During launching, only metadata (i.e. the number of beatmaps) is checked and compared. If you add and delete the same number of beatmaps while you're playing, it won't be detected. Consequently, any change in date added (it can change if you update an existing song) is also not detected.

In that case, you might want to manually perform 'check for new songs' action under File menu in the main interface to detect and apply the changes.

#### *This program depends on [osu!.db](https://osu.ppy.sh/help/wiki/osu!_File_Formats/Db_(file_format)#osu!.db) to check ,update, and store the songs' data. If you add or delete any songs while you're playing osu!, the osu!.db is not updated until you quit the game, which means that you need to quit the game first before any change can be detected.


# Fixing corrupted program
The data used by this program is likely to corrupt if the program is killed abruptly while loading and storing songs data in the first launch. In that case, the main interface will still be shown in the next launch but with no data shown. Perform 'Reset all data' action under File menu if that happens.
