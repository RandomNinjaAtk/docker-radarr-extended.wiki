### Location:
/config/extended/scripts/PlexNotify.bash

### Schedule
Triggered when Radarr imports a download, using the Radarr connect "custom scripts" feature. The MovieExtras.bash script will also trigger this script after it completes processing Extras for a Movie.

### Log File Location
/config/logs/PlexNotify.txt (Viewable from within Radarr Web Interface, under "System" -> "Log Files")

### Purpose:
To notify Plex to scan the the imported Movie folder instead of the entire library, this greatly speeds up scanning by using a targeted scan.

