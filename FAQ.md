**Index** :

[Metadata (Tags, cover art...)](#metadata-tags-cover-art)

[Media library, media scanner, missing tracks](#media-library-media-scanner-missing-tracks)

[Playlists management](#playlists-management)



***

## Metadata (Tags, cover art...)

* ****How to display track tags ?****

First, make sure that file info is set to _fixed at top_ (Playback Screen > Display mode). Then you just have to long-press the area above the progress bar (Title/Artist/Album) to show tags and others details.

* ****My non-indexed songs have no ID3 tags displayed****

If you can't see any ID3 tags for files excluded from the media scanner, it is likely that the encoding of your tags is involved. Make sure to convert your tags to unicode (UTF) if they are encoded in ISO-8859-1 with an appropriate software.

* ****Why are my ID3v2.4 tagged files not displaying any tags in Vanilla ?****

This issue can happens on some devices/ROMs. Just use Vanilla's own tag reader by checking "Always use built-in tag reader" in Settings>Media library. However, ID3v2.4 tags are not always supported by every softwares/hardwares in general. We therefore recommend you to convert your ID3v2.4 tags to ID3v2.3 to avoid any future issues.

* ****How to edit tags****

There is a plugin available for Vanilla to edit tags, you can download it either on the playstore (https://play.google.com/store/apps/details?id=com.kanedias.vanilla.audiotag) or on F-Droid (https://f-droid.org/app/com.kanedias.vanilla.audiotag).

When it is installed, longpress any song in Tracks tab, then press __Plugins__ and __Tag Editor__.

* ****Why do tracks with no album tag share the same random cover  ?****

Vanilla music player put a single cover art in cache per album.  In other words if you have multiple tracks without album tag, this group of tracks will display a cover taken from one of the tracks if it exists.
You can improve that by doing a re-scan of your library with the box "Group albums by folder" checked (Settings>Media library). This way, untagged files in different folders will not share the same cover art.
Otherwise, you can tag those tracks.

## Media library, media scanner, missing tracks

* ****Why some music files are missing from Vanilla when they are present on my SD Card/Internal Memory ?****

The media scanner of Vanilla only handles "Included" folders. 
You must go to Settings>Media Library, then press "Edit" in the Indexed Directories section and include every folders that contain the tracks you want to be displayed in the app (by long-pressing them). You just have to start a new scan afterward.

Also, make sure that there isn't any .nomedia file alongside your missing tracks.

If, despite that, some tracks are still hidden, it might be a tag issue : Vanilla ignore completely untagged files or files which only have tags unsupported by Android (e.g an .mp3 file with only ID3v1 tags will be ignore since Android only reads ID3v2).

* ****How to add recently copied tracks to Vanilla ?****

In theory, as long as new files are copied into indexed folders, Vanilla should add them automatically to its library. If for whatever reason it's not the case, just refresh manually the library in Settings>Media library by scanning the full filesystem (no need to flush the database).

* ****How to hide tracks ?****

You can hide tracks from Vanilla Music Player by excluding folders that contain them from the scanner. You can also create a .nomedia file inside those folders to avoid the scan, but it will apply to any music player on your device.

* ****Why do I have duplicate tracks?****

It can happen that a single track is duplicated if you have included multiple folders to the media scanner that lead to the same content, especially in the internal 'sdcard'.
Actually, Android OS has many symbolic links (symlink) which can be compared to "shortcuts", and their number can vary depending on the firmware version. For example, concerning the internal sdcard, all the following paths lead to the same content :

> /sdcard

> /mnt/sdcard

> /storage/emulated/0

> /storage/emulated/legacy

> /storage/sdcard0

If Vanilla scans /mnt/sdcard/music/song.mp3 and /storage/emulated/0/music/song.mp3, the same "song.mp3" file will be duplicated.
So you shouldn't include more that one of these folders to avoid duplicate tracks.

## Playlists management

* ****How to import .m3u playlists ?****

First you must ensure that Playlist Synchronisation isn't disabled. Then go to Settings > Playlists > Playlist Synchronisation. You can choose 'Full Synchronization' to import and export .m3u playlists or just 'Import M3U, never export' if you don't want to modify your .m3u files.

Note that the defaut playlist path used for synchonization is '/sdcard/Playlists', but you can change it in 'Playlists' menu.

* ****How to export .m3u playlists ?****

Same steps than above. You can choose 'Full Synchronization' or 'Write M3U, never import' if you don't want to import plalists, but just create files with Vanilla.

* ****I accidentally deleted a Playlist in Vanilla, how to get it back ?****

Vanilla backup deleted playlists by renaming them from .m3u to .backup. Just rename back your playlist to retrieve it.

* ****How to import Android system playlists to Vanilla ?****

You must first backup your system playlists to .m3u to import them to Vanilla.


* ****Why does tracks disappears inside my playlists ?****

The deletion of entries inside playlists can happens when SD Card is unmounted while the device is turned on. Every track that was on your SDCard will be deleted from Playlists because Vanilla think you have deleted them from your device.

Only tracks that are still present on your internal memory won't be removed from your playlists.

So make sure to turn it off before removing your SD Card.

At least, if you don't want to turn off your device, be sure to deactivate Playlist Synchronization or to only choose 'Import M3U, never export' option to prevent Vanilla to overwrite your m3u files with incomplete or empty playlists.

To restore your Playlists you can delete them one by one in Vanilla, they will be re-imported soon after.