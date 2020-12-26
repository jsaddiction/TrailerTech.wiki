Utilizing the CLI is a bit more powerful as it allows you to override certain functions of this script.

### Arguments
 - `-d` Required: Directory. Defines the directory to parse
 - `-r` Optional: Recursive.  Use this to scan an entire library
 - `-t` Optional: Title. Use this to force a title (Must be used with year)
 - `-y` Optional: Year. Use this to force a year (Must be used with title)
 - `-imdb` Optional: IMDB id. Use this to force an IMDBid
 - `-tmdb` Optional: TMDB id. Use this to force a TMDBid
 - `--use_threads` Optional: Threads. Use this with recursive mode to speed up processing time. (careful this can be resource intensive)

### Usage Examples

Get a trailer for a specific movie directory
 - `TrailerTech.py -d "/path/to/movieFolder"`

Get a trailer while ignoring some data found in the movie directory
- `TrailerTech.py -imdb 12345 -d "/path/to/movieFolder"`
- `TrailerTech.py -tmdb tt12345 -d "/path/to/movieFolder"`
- `TrailerTech.py -t MovieTitle -y 1999 -d "/path/to/movieFolder"`

Get a trailer for an entire library
- `TrailerTech.py -rd "/path/to"`
- `TrailerTech.py --use_threads -rd "/path/to"`
