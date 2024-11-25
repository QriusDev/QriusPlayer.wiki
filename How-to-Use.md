# Run from source (will be made easier at some point)
* pull down master branch
* install live server for visual studio code
* run live server from the index.html file

# Uploading a playlist
You need to upload a playlist before you can use the media player. Note: you only need to do this one time for a single playlist as it is cached on first load. Also, more control over playlist by editing the blob_* file that is generated, like order for now.
* put files in an /ignore folder at the root of the project
* click file input button and select those files in the /ignore folder
* then a second window will come up that's saving a file (matches blob_*). I can't find a better way to do it right now so: save that file to the root of the project. DO NOT CHANGE ITS NAME.
* the browser should refresh and the player should show the media (if the media type is supported. currently only video/mp4)

# Controls
* space: play/pause toggle
* s: shuffle toggle (default to off. see console on press)
* left/right arrow: prev/skip respectively