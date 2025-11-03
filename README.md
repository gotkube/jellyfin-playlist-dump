# gotkube's-real-hacky-jellyfin-playlist-json-data-blob-dump/restore script

aka '**dumpblob**' and '**restoreblob**'; 2 BASH scripts that use **sqlite3** to dump and restore the contents of Jellyfin's library.db JSON data blob containing playlist data 
and change the root path of playlist files within to a new path as designated in 'dumpblob'

NOTES: 
- This only works with Jellyfin library.db files that still contain a working playlist.
  If your playlist.xml file (under jellyfin/data/playlists/Your Playlist Name/playlist.xml) contains <PlaylistItem> blocks, you *should* be ok.

- **MAKE BACKUPS OF YOUR LIBRARY.DB AND playlist/ CONTENTS IN-CASE THIS GOES SIDEWAYS!**
- These scripts are written to expect the library.db file in the local directory by default as-is. Be careful running them from anywhere else!

Usage: 
- Place '**dumpblob**' in your **jellyfin/data** dir & cd to it
- Examine '**dumpblob**' for your **OLDPATHROOT** and **NEWPATHROOT** and change accordingly.
  - This script assumes your media files exist under some common root path
  - For example, my Music files existed under */data/volumes/Music/...*, but needed it changed to */data/hive/media/music/...*. This script will do that.
  - If you have more complex path locations than that, this can point you in the right direction but can't do it all for you. Sorry.
 
- Once you've addressed that, just call 'dumpblob' with the quoted playlist name and an output .json file as arguments:
  
> cd your/path/to/jellyfin/data

> ./dumpblob "My Playlist" ./my_playlist.json

- Copy your .json file(s) AND the 'restoreblob' script to the jellyfin/data path on your new Jellyfin install
- Call 'restoreblob' with the same quoted playlist name and .json file as argumnts:

> cd your/new/path/to/jellyfin/data

> ./restoreblob "My Playlist" ./my_playlist.json

- Restart your new Jellyfin server and your playlist *should* be listed with it's contents intact.

