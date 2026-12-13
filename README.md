# Flickr Photo Manager Utility

My current personal project: a SQLite/Python system, built with the help of Claude.ai, that uses the Flickr API to make batch edits to the titles, descriptions, and tags of my photos.

It isn't built as a public system. It's a personal tool that runs on my own computer. I started it to get back into photography, a hobby I had neglected.

## How it works

The system pairs a browser interface with PowerShell commands that run Python scripts. A local SQLite database holds my photo data, so I can query it and make batch edits far faster than working through Flickr one photo at a time.

### Interface and commands
The browser interface uses a two-frame layout. The left frame is the navigation panel, and the right frame is where each function page runs. Both frames also list the PowerShell commands used to run the Python scripts.

![Function and Command lists](Function%20and%20Command%20lists.png)

### Batch Editor
The Batch Editor runs a query against my local database and loads the results into Flickr's Organizr.

![Batch Editor Screen](Batch%20Editor%20Screen.png)

### SQL database backend
A SQL backend is what makes batch edits fast. This screenshot shows what the database looks like.

![Sample of the SQL Database](Sample%20of%20the%20SQL%20Database.png)

### Alphabetizing tags
One feature I wanted was alphabetized tags. This text-based review compares the new tag order to the tags being replaced.

![Sample output of reloading alphabetized tags..png](https://github.com/shawnlatta-lab/FlickrPhotoManagerUtility/blob/0ee6d75568bfabd6f80440da9f3204e8d465780c/Sample%20output%20of%20reloading%20alphabetized%20tags..png)

## Areas of focus (always in development)

- **Photo commands:** Photo data loads. The FastAPI server must be running.
- **Album commands:** Album data loads, pushes, and downloads.
- **Tag commands:** Tag data loads, rebuilds, and refreshes.
- **Push & sync commands (local → Flickr):** Push local edits to Flickr and keep the `*_synced` shadow tables accurate.
- **EXIF commands:** EXIF data loads. Flickr has no EXIF write API, so this is local awareness only.
- **Geo commands:** Geo data loads. Flickr has no geo write in this suite, so this is awareness only.
- **Maintenance & cleanup commands:** Deleted-photo detection, orphan cleanup, suspect-date finders, and file replacement.
- **Local file date & EXIF tools:** Work on photo files on disk. Most need `exiftool` on PATH (default `C:\exiftool\exiftool.exe` for `sync_exif_dates_local_disk.py`).
- **Local viewer / query server:** Reads the local SQLite database only. No Flickr credentials needed.
- **Data integrity commands:** Data cleanup.

Example: a PowerShell session running a Python script to download geotag data from Flickr.

![Pulling down the geotagging of photos](Pulling%20down%20the%20geotaging%20of%20photos.png)

## Tech stack
Python · SQLite · JavaScript · Flickr API · PowerShell
