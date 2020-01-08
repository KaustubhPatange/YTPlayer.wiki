**YTPlayer** doesn't actually have **API** in real sense, those are all classes which can be use for specific function.

_Check classes of YTPlayer API & their wiki page for more info._

So in this example I'll be using **YTMeta.java** api to retrieve data like YouTube video title, author name, thumbnail. 

_Okay now in your Android App project copy these class in your package. Create these function which gives you video ID from YouTube url (as you will need to pass video ID instead of URL)._
```java
 public static String getVideoID(String youtube_url) {
        if (youtube_url.contains("youtube.com")) {
            return youtube_url.split("=")[1];
        }else if (youtube_url.contains("youtu.be")) {
         return youtube_url.replace("https://youtu.be/","");
        }
        return null;
  }
```
_Now creating new instance of YTMeta class will get you all details of video._
```java
  YTMeta ytMeta = new YTMeta(videoID);
  if (ytMeta.getVideMeta() != null) {
        videoTitle = ytMeta.getVideMeta().getTitle();     // parsing title
        channelTitle = ytMeta.getVideMeta().getAuthor();  // parsing author
        imgUrl = ytMeta.getVideMeta().getImgUrl();        // parsing thumbnail url
  }
```

These method is common to all YTPlayer APIs.