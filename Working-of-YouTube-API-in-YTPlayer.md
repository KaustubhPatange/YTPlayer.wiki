So **YTPlayer** doesn't actually use **Spotify** Api in it's code. It won't even use **YouTube Data** Api in order to retrieve data from YouTube videos as they've reduced number of query request to 10k which is not sufficient for a high scale app.

So in this wiki, I'll be explaining how I manage to get YouTube videos data within app.

_Well if you see there is no actually YTPlayer API, I created number of classes for doing each specific information retrieving task._
* **utils > YTMeta.java**  --  Use oembed.org to retrieve information of given video ID as json. Returns Title, Author, Thumbnail url.
* **utils > YTStatistics.java** -- Retrieves data like Views, Like, Dislike count as String from video ID.
* **utils > YTLength.java** -- Retrieves length of video track in seconds of given video ID.
* **utils > YTSearch.java** -- Use to search query on youtube.com. Retrieves maximum 9 results containing video IDs.

So in all above classes there is one method used i.e Html parsing. Since Android provides flexibility data parsing I download the given youtube.com page of my need and with the help of Regex, I catch the data of my need.

_Below is code for download page as html._
```java
 try {
            String url = "url-here";
            URLConnection connection = (new URL(url)).openConnection();
            connection.connect();
            InputStream in = connection.getInputStream();
            BufferedReader reader = new BufferedReader(new InputStreamReader(in));

            String line = null;
            while((line = reader.readLine()) != null)
            {
                // Parsing code
            }
            in.close();

        } catch (MalformedURLException e) {
            Log.e(TAG, "MalformedURLException: " + e.getMessage());
        } catch (ProtocolException e) {
            Log.e(TAG, "ProtocolException: " + e.getMessage());
        } catch (IOException e) {
            Log.e(TAG, "IOException: " + e.getMessage());
        } catch (Exception e) {
            Log.e(TAG, "Exception: " + e.getMessage());
        }
```