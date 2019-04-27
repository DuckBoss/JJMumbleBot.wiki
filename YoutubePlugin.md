<h2>Youtube Plugin</h2>
This is a built-in plugin that follows the plugin template system. <br>
This plugin allows users to search for youtube songs and play it in the channel. It has a built in queuing system so it can play multiple songs in order.

<h3>Usage:</h3>
<b>!youtube/!yt 'search_term'</b>: Searches youtube for a song/video.<br>
<b>!play/!p 'item_number' 'item_count'(optional)</b>: Plays the selected song from youtube.<br>
<b>!autoplay</b>: Toggles the youtube queue autoplay functionality<br>
<b>!link 'youtube_link'</b>: Streams the given youtube link.<br>
<b>!linkfront 'youtube_link'</b>: Priority inserts the given link to the front of the queue.<br>
<b>!stop</b>: Stops the currently playing track.<br>
<b>!shuffle</b>: Shuffles all the tracks in the queue.<br>
<b>!volume/!v '0..1'</b>: Sets the bot audio volume.<br>
<b>!replay/!rp</b>: Replays the last played audio track.<br>
<b>!next/!skip</b>: Goes to the next song in the queue.<br>
<b>!skipto 'number'</b>: Skips ahead in the queue by the provided number.<br>
<b>!remove 'number'</b>: Removes the track in the queue by the provided number.<br>
<b>!queue/!q</b>: Displays the youtube queue.<br>
<b>!song</b>: Shows currently playing track.<br>
<b>!clear</b>: Clears the current youtube queue.<br>

<h3> Quick Start: </h3>
<h4> Option 1: Search youtube and choose a video</h4>
<b> Use the !yt command to search youtube for a video: </b> <br>
- !yt video_name  (searches youtube for the video) <br>
<b> Choose one of the selections prompted with the !p command: </b> <br>
- !p 5  (plays the 5th video in the selection prompt) <br>
<h4> Option 2: Provide a direct youtube link </h4>
<b> Use the !link command to add a video to the queue: </b> <br>
- !link direct_link  (adds youtube video to the queue) <br>
<h4> Option 3: Provide a youtube playlist </h4>
<b> Use the !playlist command to add an entire playlist to the queue: </b> <br>
- !link playlist_link  (adds youtube playlist to the queue) <br>
Note: Playlists must be unlisted or public. Private playlists are not allowed.<br>

<br>
<b> Current Version: 2.0.0 </b>