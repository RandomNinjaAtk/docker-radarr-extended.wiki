### Location:
/config/extended/scripts/AutoConfig.bash

### Schedule
Runs 1 time after the container starts

### Log File Location
/config/logs/AutoConfig.txt (Viewable from within Radarr Web Interface, under "System" -> "Log Files")

### Purpose:
Configures various Radarr Settings automatically for an optimized configuration:
* Settings -> Media Management 
  * Movie Naming (based on best practices, trashguide)
  * File Management
  * File Permissions
* Settings -> Metadata
  * Enables kodi, images + nfo)
* Settings -> Connect
  * Adds MovieExtras.bash post processing script
  * Adds PlexNotify.bash post processing script

