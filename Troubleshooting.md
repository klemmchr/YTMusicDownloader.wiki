# Troubleshooting

## Bugs after updating the application
**Updating the downloader to a newer version can always cause bugs or errors.**  
This could happen because the format of the workspace was changed or even the whole process of saving the workspace settings was overhauled.

If you updated to a newer version a cleanup is always recommended incase you experience any errors or bugs. This is necessary to ensure that the failure you discovered is not caused by an old workspace.

#### Performing a clean install

> Always backup your settings!

Navigate to `%localappdata%\YTMusicDownloader` (Windows Key + R for the "Run" dialog) and remove the content of this folder.  
Afterwards navigate to all of your workspaces and remove the `.workspace` folder. Make sure that hidden folders are displayed. You can set this behaviour in the Windows Folder Options.

## Some songs are not downloaded
It's quite common that some songs can't be downloaded. This only applies to a quite minority of songs and can be caused by a bunch of issues:
- **Your internet connection is interrupted**  
Quite common and silly that it is explained here but this is the first thing you should check.
- **The song is not available or is set private**  
Normally these songs are excluded from being fetched automaticially. However, the fetching process is performed by an API located in the UK. If you're located for instance in Germany songs which are blocked by country restrictions are fetched but can't be downloaded.  
Currently there is no inbuild solution planned for this case but it can be bypassed by using a system wide proxy or VPN (which I recommend at all, just for privacy issues)
- **The song is not downloadable**  
This occurs in rarely situations but it is possible that your song can't be downloaded at all. The programm fetches the download url with an external library. This library parses the YouTube video for available download links. In some cases there are just download links for the video itself but not for plain audio.  
This issue can't be resolved at the moment and I believe that it can't be resolved at all. This depends to the devs of this library and - of course - to YouTube itself. They are not providing an API for fetching a direct download.

## My song has no metadata or no cover
Some songs were not published or they are compositions made by artists who don't want them to be published. If so, there is no possiblity to fetch their metadata because there is no public resource for them.  
Some songs have no cover artwork. This is less intended but more forced because the metadata fetching process fetches two seperate provider for fetching the data. If none of them provides a cover no cover will be set of course.

## If the bug still persists

don't hesitate to report it [here](https://github.com/chris579/YTMusicDownloader/issues). I'm  thankful for everybody contributing in any kind. If the application crashed it is not necessary to report this crash - they are reported automaticially to GitHub if you have a working internet connection.  

If you have questions of any kind feel free to join our Gitter chat. The link is in the Readme.
