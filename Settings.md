Upon first run a file named `settings.ini` is created and the script will exit.  Alternatively, you may create this file yourself. In any case it requires configuration before you can successfully run this script.  An example is provided here.

### TMDB API Key is a required setting
[Get Your TMDB API Key Here](https://developers.themoviedb.org/3/getting-started/introduction)

```
[LOGS]
log_level=info  # At which level to log info
log_to_file=false  # Should logs be saved to file named "TrailerTech.log"

[TMDB]
api_key=  # TMDB API key. This must be set for the application to run.

[TRAILERS]
min_resolution=480  # Minimum acceptable resolution
max_resolution=1080 # Maximum acceptable resolution
languages=en  # A comma separated list of iso_639_1 values indicating acceptable languages. Example: en,es 

[APPLE]
enabled=True  # Apple trailers enabled

[YOUTUBE]
enabled=true   # YouTube trailers enabled
```