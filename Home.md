Welcome to the TrailerTech wiki!
## What is it
This script is your answer to curating locally stored trailers for your movie library.  TrailerTech can be called from the CLI using arguments or directly from [Radarr](https://github.com/Radarr/Radarr) as a post processing script leveraging the environment variables set during a download event.

## Why do I need it
Currently [Radarr](https://github.com/Radarr/Radarr) does not support downloading trailers. It does however, write links into movie NFO files in a way that [Kodi](https://kodi.tv/) can use with its [YouTube Plugin](https://github.com/anxdpanic/plugin.video.youtube) plugin.  Streaming these hosted trailers may or may not work with all media applications and occasionally YouTube removes these videos.  In addition, locally stored trailers load quickly and reliably without much complication.

***

Many thanks to David and his work on [Trailer-Downloader](https://github.com/airship-david/Trailer-Downloader) where the core functionality of this script originates from.
