### Location:
/config/extended/scripts/AutoExtras.bash

### Schedule
Runs after container start, and then every 24 hours...

### Log File Location
/config/logs/AutoExtras.txt (Viewable from within Radarr Web Interface, under "System" -> "Log Files")

### Purpose:

When "enableExtras" is enabled, this script will run in the background, processing all movies in Radarr. It basically loops the Radarr movie list and process them using the MovieExtras.bash script. So to get a complete view, review both AutoExtras.txt and MovieExtras.txt log files...