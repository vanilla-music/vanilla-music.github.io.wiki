**Index**:
1. [Settings](#1-settings)
2. [Shuffle and Random modes](#2-shuffle-and-random-modes)
3. [Tips and Tricks](#3-tips-and-tricks)
***


> # 1. Settings

### Audio

### Playback screen

### Library screen

### Notifications

* #### Notification mode

You can choose to never show the notification even when it's playing a track, to always show it, or to show it while a track is playing. 

You should be careful with "Never show" mode : if you remove the app from recent app panel, the music will stop playing because it will kill Vanilla.

### Accelerometer shake

### Cover art

* #### Load artwork from folder

Vanilla can load .jpg or .png file to display it as a cover art for an album. If there are multiple images in a folder, the priority is for images named 'cover', then 'album', and otherwise 'artwork.jpg'.
Note that a .jpg file will always be preferred over a .png file unless the png has a name with an higher priority.

* #### Load artwork from Android

The default Android media library automatically import embedded cover art from audio files (generally saved in /Android/data/com.android.providers.media/albumthumbs/).
Vanilla can load these images from the system library. Check this box if you want to display album art which come from the file.

### Miscellaneous features

### Media Library

* #### Group albums by folder
If that box is checked during a library scan, tracks with the same album name will be separated in different albums according to the folders they are located in, and each album will have the exact same name. 
For example : if 10 tracks have the album tag "Sky", and 3 tracks are located in "Songs" folder while 7 tracks are located in "MP3" folder, then Vanilla will show two albums named "Sky", one with 3 tracks, the other with 7 tracks.

* #### Always use built-in tag reader

Vanilla has its own tag reader. By default (box unchecked), it is only used for Ogg, Opus and FLAC while other formats (mp3, mp4...) are read by android tag reader. Checking this option will use Vanilla's internal tag reader for any file format.

* #### Scan full filesystem (slower)

By default, Vanilla's media scanner only checks files which are indexed in Android's media library. By checking this option, it will scan each and every file on the device.
It can help when Android's internal library don't update itself until a restart of the device for instance.

Note that whether the box is checked or not, only the indexed folders will be scanned.

* #### Flush media database

This will delete all entries from the internal database and recreate a fresh database.
Sorting options values will also be erased for Date added and Playcount.

Be aware that interrupting the scan by canceling it while this option is activated will reset "Hours of music played so far" number in statistics. If Vanilla is killed, not only will this number be reseted, but some playlists might be erased.

### About

* #### Issue tracker

if you encounter any problem with Vanilla music player, you can connect to Github and create an issue. To avoid duplicate issues, we highly recommend you to check the FAQ and existing issues (opened and closed) first.

> # 2. Shuffle and Random modes

![inactive](https://user-images.githubusercontent.com/19387072/28680576-1778af68-72f7-11e7-8a58-2cc259c4ae1b.png) **No shuffle** : 
It plays the queue in the normal order.

![shuffleactive](https://user-images.githubusercontent.com/19387072/28680466-b6b586f6-72f6-11e7-8d3a-9fbcac44fbfb.png)  **Shuffle tracks** :
 It shuffles all tracks in the queue each time you activate the option. 

![shuffle_album_active](https://user-images.githubusercontent.com/19387072/28680718-799c2d6e-72f7-11e7-8b15-a17f530762bf.png)  **Shuffle albums** : 
It sorts enqueued tracks by album and shuffles them.

![repeat_inactive](https://user-images.githubusercontent.com/19387072/28680714-79564df8-72f7-11e7-9182-f5468712d932.png)  **No repeat** : 
It stops playing after the last track of the queue.

![repeat_active](https://user-images.githubusercontent.com/19387072/28680716-79999a4a-72f7-11e7-8571-47e545f0182f.png)  **Repeat** : 
The queue is repeated endlessly.

![repeat_current_active](https://user-images.githubusercontent.com/19387072/28680715-796f1c52-72f7-11e7-956a-186602169721.png)  **Repeat current track** : 
The current playing track is repeated endlessly.

![stop_current_active](https://user-images.githubusercontent.com/19387072/28680905-04af8446-72f8-11e7-991c-28e4831e528c.png)  **Stop after current track** : 
The current playing track is played one time.

![random_active](https://user-images.githubusercontent.com/19387072/28680906-04cdbc4a-72f8-11e7-8fdf-25bea4728664.png)
  **Random** : 
At the end of the queue, totally random tracks are added gradually from your entire library.


> # 3. Tips and tricks

* #### Long pressing Shuffle and Random buttons

Rather than pressing continuously those buttons to change Shuffle and Random modes without necessarily knowing the signification of the icons, you can long press each icon to quickly choose a specific mode :

![1](https://user-images.githubusercontent.com/19387072/28534335-a1f20814-70a0-11e7-81c7-688826d664d3.jpg)
![2](https://user-images.githubusercontent.com/19387072/28534334-a1d6ce1e-70a0-11e7-995c-ac0d1fb34a4e.jpg)


* #### Long pressing Play all

Long pressing Play all button may be useful to do a batch-add of tracks to queue or to playlist. You can do it in any tab (Tracks, Files, Albums..) and it can be coupled with filters --> ![screenshot
2017-07-20-14-26-40](https://user-images.githubusercontent.com/19387072/28417506-a9973f80-6d58-11e7-88a4-1c648fd00bcf.png)

![28416701-65344e12-6d55-11e7-914d-1b7ef238568a](https://user-images.githubusercontent.com/19387072/28533897-0bce9c22-709f-11e7-8c5f-5a56af32e806.jpg)

* #### Sliding queue and controls

When you are in library screen, slide a little bit the now playing bar up to show controls, and slide it more to show the entire queue :

![1](https://user-images.githubusercontent.com/19387072/28533812-c9453e38-709e-11e7-9563-b02bc71a1e0c.jpg)

When your are in Playback screen (now playing), you can also show queue quickly by sliding controls up :

![2](https://user-images.githubusercontent.com/19387072/28533813-c9755ee2-709e-11e7-81ce-7d9d1b2b72ac.jpg)

* #### Quickly removing tracks from queue or playlist

To remove a track from the queue without long pressing it, just slide left on the move grabber located at right.
You can also perform this in a playlist while editing it.

![movegrabberdelete](https://user-images.githubusercontent.com/19387072/28535985-9437c140-70a6-11e7-9830-3af085812a05.jpg)