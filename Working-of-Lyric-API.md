Since [Musixmatch](https://developer.musixmatch.com/) has started showing it's monopoly by providing limited usage of its lyric API through quota request. This becomes difficult for me to use Musixmatch API (_which is still the best_).

So I created LyricApi.java which is a hack based on [AZLyrics](https://www.azlyrics.com/) website. If you see a basic URL example for lyrics for a song [Stressed Out by Twenty One Pilots](https://www.youtube.com/watch?v=pXRviuL6vMY) (`https://www.azlyrics.com/lyrics/twentyonepilots/stressedout.html`) you'll notice that it goes by `/author/song_name.html`

Thus parsing the webpage using Jsoup or basic HttpHandler we can get the lyric text, this is a logic behind API. A basic excerpt of code is given below.

```java
new LyricsApi(context,title,author){
            @Override
            public void onLyricFound(Spanned data) {
                // Your lyric data is stored in data variable
                super.onLyricFound(data);
            }

            @Override
            public void onError(String error) {
                super.onError(error);
            }
        }
```  

_Note: Sometimes finding perfect title name and author name from a youtube video fails which generates **onError** method in API and hence you will find lyrics option in YTPlayer disabled._