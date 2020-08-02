## Requirements

#### Base Requirements
- <a href="https://www.python.org/downloads/">Python 3.7+</a>
- <a href="https://www.videolan.org/vlc/">VLC must be installed on your system
- You must have libopus installed and installation varies by operating system.

#### Dependencies (Can be installed with pip)

- <a href="https://pypi.org/project/pymumble/">pymumble</a>
    - Core python wrapper for mumble interaction.
- <a href="https://pypi.org/project/beautifulsoup4/">beautifulsoup4</a>
    - Used to extract data from web pages and format urls.
- <a href="https://pypi.org/project/requests/">requests</a>
    - Used for http requests to get information from web pages.
- <a href="https://github.com/ytdl-org/youtube-dl#installation">youtube-dl</a> (This is updated often, so the requirements.txt might be outdated)
    - Used for playing audio from youtube, etc.
- <a href="https://pypi.org/project/Pillow/">pillow</a>
    - Used for image processing to support displaying images.
- <a href="https://pypi.org/project/fuzzywuzzy/">fuzzywuzzy</a>
    - Used to provide better searching by a method called "fuzzy searching".
- <a href="https://pypi.org/project/python-Levenshtein/">python-Levenshtein</a> 
    - Speeds up fuzzy searching processing by a large amount.

#### Additional Dependencies (Required if the Web Interface is enabled)</b></br>
- <a href="https://pypi.org/project/websockets/">websockets</a></li>
    - Provides continuous data to the web interface.
- <a href="https://pypi.org/project/Flask/">Flask</a></li>
    - Internal framework for the web interface.
- <a href="https://pypi.org/project/gevent/">gevent</a></li>
    - Production web server for the web interface.

<b>Note: Some third-party plugins may require additional dependencies</b><br>
<b>Note: This information is valid for JJMumbleBot v4.0+</b>

 ### Dependency Installation
- Download and install python 3.7+
    - Linux: Depends on the distribution.
    - Mac OSX: <a href="https://www.python.org/downloads/mac-osx/">Mac OSX Python Downloads</a>
    - Windows: <a href="https://www.python.org/downloads/windows/">Windows Python Downloads</a>
- Install project dependencies
    - `pip install -r requirements.txt`
    - <b>Note: You must have libopus installed and installation varies by operating system.</b>
