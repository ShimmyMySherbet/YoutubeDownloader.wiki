# Youtube Downloader Interface

***
## Main Interface

![](https://i.ibb.co/ftPNv35/image.png)

***
* Search Bar: Here you can input a video URL, Playlist URL or search term.
* Search Button: Alternative to pressing enter in the Search Bar.
* Open Folder Icon: Opens the output/music folder YoutubeDownloader is outputting to.
* Settings Icon: Opens the settings window.
* Download All: Triggers a download on all music in your Music List.
* Manage Music: Options to easily import/export/clear your Music List.
* Music List: This is where your music will show after searching.
***
## Music Interface

![](https://i.ibb.co/SmfjyH7/Music-Entry-Diagram.png)

***
Basic Rundown:
* Video Title: The title of the Youtube video.
* Youtube Channel: The title of the Youtube Channel the track is from.
* Platform icons: Displays the platforms YoutubeDownloader has found the specified song on.
* Track Data: Displays basic data about the specified song.
* Remove Entry: Removes the song entry from the Music List.
* Trim Audio: Opens the window for trimming the song's audio. [More Here](User-Interface#Track-Audio-Trimmer)
* Edit Search Data: Opens the window for revising the platform search parameters. [More Here](User-Interface#Search-Track Data-Editor)
* Play Track Preview: Plays the track preview snippet.
* Download Track: Starts the download of the specified track.
* Track Artwork: Displays the track's album artwork.

More info:
### Platform Icons
Not only do these show the platforms for the track that Youtube Downloader has found, but they also act as links. For the Youtube icon, clicking this will open the video in your default web browser. The Spotify icon requires the Spotify desktop app. Clicking it will direct you to it in the desktop Spotify App.

Something to note: Since the main search function at this point hinges primarily on Youtube, the Youtube icon will always show. If Youtube Downloader has failed to find the track on another platform, (e.g. Spotify) the Spotify icon will be missing. if this is the case, you can edit the search parameters (Artist and track title) by pressing the Edit Search Data button.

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

***

## Track Audio Trimmer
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
***

## Search Track Data Editor
![](https://i.ibb.co/JsZsP5m/Track-Data-Diagram.png)

***
* Track Name: Edits the search track name.
* Track Artist: Edits the search track artist.
* Submit Button: Rescanns platforms for the specified track using the newly edited data as an override from auto-detection. See [here](User_Interface#Failure-to-find-Spotify-Track)
* Cancel Button: Cancels the changes and closes the dialog.
***