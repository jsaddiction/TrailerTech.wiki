## How to add trailers to TMDB

Are your logs plagued with: 
 - `No local or downloadable trailers found for ...`
 - `Failed to download trailer for ...`

This script along with several others rely on info provided by [TMDB](https://www.themoviedb.org/). Being a community supported service, it is up to us to keep this data updated.  Generally speaking the two log entries above are a result of this data being either non existent or leads to videos no longer available.  In order to correct these issues follow the instructions below.  Keep in mind that edits to TMDB effect everyone and great care should be taken to ensure an accurate data capture.  In addition your efforts will help everyone else!

***

### First an intoduction to how links to videos are stored in TMDB:
Example Youtube link: `https://www.youtube.com/watch?v=tfpzNXsz6z0`

If you search YouTube for a specific trailer, you will notice something similar to the example link above.  Essentially you can think of this as being two separate parts.  The part we are interested in is the "Key" `tfpzNXsz6z0` this defines which video on YouTube.  Other parameters may be listed in the address bar of your browser which we can ignore.

TMDB stores these "Keys" along with other info in their database.  We will be extracting these keys from YouTube URLs and adding them to TMDB.

***
### Adding Trailers: How To

1. Looking at your log output from this script search YouTube for one of your missing trailers using something like `Radio 2003 Trailer` as a search parameter
2. Look through the results and find one you think is the most "Official" and best quality.  (click the gear icon to view current resolution)
3. Copy the "Key" as defined in the previous section
4. Login to [TMDB](https://www.themoviedb.org/) with your user credentials
5. Search for the movie in question
6. Select `Media>Videos>Trailers`
7. Click the `Edit Page` button
8. Click the `Add a Video` button
9. Ensure `Site` `Type` and `Quality` are selected appropriately (Standard = 360, HQ = 480)
10. Paste the "Key" you copied in step 3 and click `Save`
11. You will get a popup notification indicating success.

Once the database propagates your new data (can take up to 24hrs), this script will then use that info and download your new trailer.

***
## Removing Broken links: How To
In addition to adding new videos you can also remove videos that do not work.

1. Search TMDB for the movie reported by this script as `Failed to download trailer for ...`
2. Identify which video in TMDB matches the key reported in the log and click on the `Name` field.  This takes you to the YouTube page hosting the video.
3. If the video doesn't play, return to TMDB and delete it.  Then follow the steps above to add a new one.