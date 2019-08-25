So basically **YTPlayer** doesn't use official Spotify API to get request as they are deprecated and has limited usage in terms of implementation.

So in this wiki you will see how Spotify API i.e it's parsing audio from Spotify url works.

_Well below are the two classes dedicated for Spotify queries._
* **utils > SpotifyTrack.java** -- Retrieves data like Title, Author, Image url & YouTube video url of given Spotify music ID.
* **utils > SpotifyPlaylist.java** -- Retrieves list of Spotify music ID from playlist url. Max list supported is 30.

So from above classes you may've gotten glimpse on how this API works. Well it first gets Spotify Track Title and Author name from Spotify url, then using **YTSearch.java** it finds the first match of video from query title & author. Thus it retrieves Title, Author, Image i.e Thumbnail url & YouTube video url of Spotify music.

In short there is no Spotify API, it just searches the music on youtube.com and shows you the result. Check both the classes on their implementation.