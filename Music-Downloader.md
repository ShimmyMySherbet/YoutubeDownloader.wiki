# Interface
![](https://i.ibb.co/BLp3448/image.png)
***
* Back Button: Takes you back to the [Home Menu](https://github.com/ShimmyMySherbet/YoutubeDownloader/wiki/home-menu)
* Search Bar: Search for songs or paste links to Spotify songs/albums/playlists or Youtube videos/playlists.
* Search Button: Alternative to pressing [ENTER] on the search bar.
* Music Folder Button: Opens the output directory for downloaded music.
* Download All: Starts a download for all music in the Music List, useful for downloading large quantities of songs (e.g playlists)
* Music List Controls: You can clear the songs in the music list with [Clear List], see [Music List Controls](https://github.com/ShimmyMySherbet/YoutubeDownloader/wiki/Music-Downloader#music-list-controls)
* Music List: This is where your music will show, for you to listen to/trim/download. Shows as a scrollable list.

## Music Interface

![](https://i.ibb.co/SmfjyH7/Music-Entry-Diagram.png)

***
Basic Rundown:
* Video Title: The title of the Youtube video.
* Youtube Channel: The title of the Youtube Channel the track is from.
* Platform icons: Displays the platforms YoutubeDownloader has found the specified song on.
* Track Data: Displays basic data about the specified song.
* Remove Entry: Removes the song entry from the Music List.
* Trim Audio: Opens the window for trimming the song's audio. [More Here](Music-Downloader#Audio-Trimmer)
* Edit Search Data: Opens the window for revising the platform search parameters. [More Here](Music-Downloader#Search-Track-Data-Editor)
* Play Track Preview: Plays the track preview snippet.
* Download Track: Starts the download of the specified track.
* Track Artwork: Displays the track's album artwork.

More info:
### Platform Icons
Not only do these show the platforms for the track that Youtube Downloader has found, but they also act as links. For the Youtube icon, clicking this will open the video in your default web browser. The Spotify icon requires the Spotify desktop app. Clicking it will direct you to it in the desktop Spotify App.

Something to note: When searching for music, YoutubeDownloader will first try to find that track on youtube, then find the same track on youtube. This will aid in finding a version on youtube that doesn't contain any into/outro because it takes track duration into account as well as song title and artist. If you are having difficulty with trimming a track (See below) to find the Spotify track, try searching the song's name and artist, it could find a version of the song on youtube that doesn't contain that annoying stuff.

### Track Artwork
By right-clicking on the track artwork, you can paste an image over it. This is mainly useful for songs that aren't on Spotify, as it will use the pasted image as the result file's album artwork. For the "Paste Artwork" option to be available, you need to have an image in your clipboard. The "Remove pasted artwork" will remove previously pasted artwork.

![](https://i.ibb.co/4NBBrhn/image.png)

### Downloading
By default, the result file will be in mp3 format. You can choose to change this in the [Settings](https://github.com/ShimmyMySherbet/YoutubeDownloader/wiki/Settings) page. You can choose between MP3, FLAC, and WAV. Album artwork works for both Mp3 and Flac, however, it does not work for wav.

Most people will want mp3, it is typically 128kbps, radio quality. One thing to note though, the audio quality will be lower with mp3, but most people won't notice it. The typical file size for mp3 is 3 - 5 Mb. If you want the greatest audio quality, FLAC is recommended. The file size is significantly larger, but the audio quality is as well. Most people won't need WAV, but it can be useful as assets since it's easier to play in a programmatical environment.

### Trim Audio
This tool is mainly useful if the video on youtube contains and intro/outro. If you trim the audio, it will trim the audio during the download progress, so you can change the track's trim as many times as you want before downloading. Something else to note is trimming the track can also help find results on other platforms due to the validation checks Youtube Downloader makes.

### Failure to find Spotify Track.
if Youtube Downloader has not been able to confidently find the track on Spotify, the main data provider for Youtube Downloader, there will be a few changes in the UI, they are as follows
* The Spotify Icon will be missing from Platform icons.
* Track Data will be limited, restricted to only what Youtube Downloader could get out the video title.
* The Play Track Preview option will be unavailable.
* The Track Artwork will instead show the Youtube Thumbnail
* For downloading, there won't be any track data other than what Youtube Downloader could get out the video title, you can change this data through Edit Search Data

How can I fix this?

If the track is on Spotify but Youtube Downloader isn't finding it, here are a few things you can do.
* Trim the track audio using the Trim Audio tool to remove intros/outros.
* Edit the Search Data to be accurate. The auto-detection works well, but there are situations where it is not possible to auto-detect.
* Check the Max Track Difference in the Settings Menu. If this is too low, it will be extremely hard to find the track. The default for this value is 5000 (5 seconds)
* Search for the track instead. (See above)
* Find the song on Spotify, and drag it into YoutubeDownloader. This can work like the one above this one, but it can save hassle if YoutubeDownloader is finding a more popular song by the same name, instead of the song you want.

***

## Audio Trimmer
![](https://i.ibb.co/b3t62Dz/Audio-Trimmer-Diagram.png)

***
* Length After Trim: This displays how long (In Seconds) the track will be after the audio trim.
* Original Length: This displays low long the track normally is (In Seconds).
* Start Time Slider: This allows you to manipulate the start time with the user of a visual slider.
* Start Time Value: This allows you to directly manipulate the start time (In Seconds).
* End Time Slider: This allows you to manipulate the End time with the user of a visual slider.
* End Time Value: This allows you to directly manipulate the End time (In Seconds).
* Continue Button: This will submit the trim for when you download the track and close the dialog.
* Cancel Button: This will cancel any changes and close the dialog.

This tool can be used to cut off into/outros from a song on youtube. If you couldn't be bothered to do this, you can try just searching the track instead, as the application will try to find a copy on YouTube that does not contain any extras.

***

## Search Track Data Editor
![](https://i.ibb.co/JsZsP5m/Track-Data-Diagram.png)

***
* Track Name: Edits the search track name.
* Track Artist: Edits the search track artist.
* Submit Button: Rescanns platforms for the specified track using the newly edited data as an override from auto-detection. See [here](Music-Downloader#Failure-to-find-Spotify-Track)
* Cancel Button: Cancels the changes and closes the dialog.

This tool can be rather useful if the song from youtube you are trying to download contains a strange title/special characters. Here, you can see what YoutubeDownloader has attempted to get from the title and edit it. Then, rescan for music if it failed to properly detect that info previously.

## Music List Controls

### Music Interface Controls
In this collection, you have 3 buttons:
* Export list: Opens the save file dialog to save the current list with data such as custom track data and audio trim data.
* Load list: Opens a file generated by the export list function, or a custom list, see below.
* Clear List: This clears all the songs/videos currently on your view list.

### Custom Lists
This is a feature within the load list function mentioned above. It allows for a standard text file to be used as a list to import songs into your list. This has the same effect as searching for a song but in bulk. Each line of the text file will be searched for and added to the list. This will have the same effect as searching for a song using the search bar.
This is mainly useful for importing a playlist from an external source or to download songs in bulk. This feature goes will in conjunction with the "Download All" function.

***

What to read next: [Settings](Settings)
*Video downloader documentation coming soon...*