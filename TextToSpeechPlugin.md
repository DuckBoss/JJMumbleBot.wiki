<h2>Text-To-Speech Plugin</h2>
This is a built-in extension plugin that follows the plugin template system. <br>
This is a plugin that lets the bot speak to the user using a text-to-speech system. It has multiple voices available, 
and can even download and store voice clips.<br>
Full voice list can be found here: <a href="https://docs.aws.amazon.com/polly/latest/dg/voicelist.html">Amazon Polly - Voice List</a>

<h3>Usage:</h3>
<b>!tts 'voice_name' 'message'/!tts 'message'</b>: Plays a message with text to speech with a given voice.<br>
<b>!ttsvolume '0..1'</b>: Sets the text to speech audio volume.<br>
<b>!ttslist</b>: Displays all the available text to speech tracks in private messages.<br>
<b>!ttsvoices</b>: Displays all the available text to speech voices.<br>
<b>!ttslist_echo</b>: Displays all the available text to speech tracks in the channel chat.<br>
<b>!ttsstop</b>: Stops the currently playing text to speech track.<br>
<b>!ttsdownload 'clip_name' 'voice_name' 'message'</b>: Downloads and saves a text to speech clip with the given voice and message.<br>
<b>!ttsplay 'clip_name'</b>: Plays the given text to speech track from storage.<br>
<b>!ttsplayquiet 'clip_name'</b>: Plays the given text to speech track from storage but doesn't display any errors if encountered.<br>
<b>!ttsdelete 'clip_name.oga'</b>: Deletes a clip from the text to speech storage. Be sure to specify the .oga extension.
