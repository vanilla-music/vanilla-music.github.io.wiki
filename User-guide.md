# 1. Settings

## Audio

## Playback screen

## Library screen

## Notifications

## Accelerometer shake

## Cover art

* #### Load artwork from Android

The default Android media library automatically import embedded cover art from audio files
(generally saved in /Android/data/com.android.providers.media/albumthumbs/).
Vanilla can load these images from the system library. Check this box if you want to display album art which come from the file.

## Miscellaneous features

## Media Library

* #### Group albums by folder
If that box is checked during a library scan, tracks with the same album name will be separated in different albums according to the folders they are located in, and each album will have the exact same name. 
For example : if 10 tracks have the album tag "Sky", and 3 tracks are located in "Songs" folder while 7 tracks are located in "MP3" folder, then Vanilla will show two albums named "Sky", one with 3 tracks, the other with 7 tracks.

* #### Always use built-in tag reader

* #### Scan full filesystem (slower)

By default, Vanilla's media scanner only checks files which are indexed in Android's media library. By checking this option, it will scan each and every file on the device.
It can help when Android's internal library don't update itself until a restart of the device for instance.

Please note that whether the box is checked or not, only the indexed folders will be scanned.

* #### Flush media database

This will delete all entries from the internal database and recreate a fresh database.

Note : interrupting the scan by canceling it while this option is activated will reset "Hours of music played so far" number in statistics. If Vanilla is killed, not only will this number be reseted, but some playlists might be erased.

## About

* #### Issue tracker

if you encounter any problem with Vanilla music player, you can connect to Github and create an issue. To avoid duplicate issues, we highly recommend you to check the FAQ and existing issues (open and closed) first.

# 2. Tips and tricks

* #### Long pressing Shuffle and Random buttons

Rather than pressing continuously those buttons to change Shuffle and Random modes without necessarily knowing the signification of the icons, you can long press each icon to quickly choose a specific mode :

![screenshot_2017-07-20-13-35-18](https://user-images.githubusercontent.com/19387072/28415854-d6d77fde-6d51-11e7-84b5-1d28ad1ede2c.png)
![screenshot_2017-07-20-13-35-30](https://user-images.githubusercontent.com/19387072/28415855-d6d818cc-6d51-11e7-820c-70a3306b4b35.png)

* #### Long pressing Play all

Long pressing Play all button may be useful to do a batch-add of tracks to queue or to playlist. You can do it in any tab (Tracks, Files, Albums..) and it can be coupled with filters --> ![screenshot_2017-07-20-14-26-40](https://user-images.githubusercontent.com/19387072/28417506-a9973f80-6d58-11e7-88a4-1c648fd00bcf.png)

![screenshot_2017-07-20-13-20-16](https://user-images.githubusercontent.com/19387072/28416701-65344e12-6d55-11e7-914d-1b7ef238568a.png)
![screenshot_2017-07-20-13-20-37](https://user-images.githubusercontent.com/19387072/28416700-6533244c-6d55-11e7-97c3-25d5b0bfdc34.png)