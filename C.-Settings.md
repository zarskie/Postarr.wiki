# Instances
Fill in your instance information.

## URL
This can be the designated container name or ip address with the port you’ve assigned.

## API
Get the API key from your *arr.   
For more information visit [Servarr Wiki](https://wiki.servarr.com).  

## Test button
The `Test` button should become green, if not, the container is unable to connect with that specific instance.

## + Add instance button
Click this button to add a new instance for uhd/anime/.. instances

## Log levels
Select the appropriate log level, by default `info`.  
In case of issues enable `Debug` now we can do troubleshooting.

# Unmatched assets settings
## Schedule
Configure a schedule for when the unmatched assets should be run.  
Possible options:  

*   `cron(30 22,10 * * *)`
*   `hourly(30)`
*   `daily(22:30|13:30)`
*   `weekly(sunday@12:00)`
*   `monthly(13@05:00)`

## Show all unmatched
When enabled, this will show all assets that are unmatched, including future releases that are not available yet but are existing in your *arr’s.
When disabled, you will only get unmatched assets that are existing, available and released.

## Hide collections
When enabled, this will hide the collections from unmatched assets.   
When disabled, you will get to see the collection in unmatched assets.

# Poster renamerr settings
## Schedule
Configure a schedule for when the unmatched assets should be run.  
Possible options:  

*   `cron(30 22,10 * * *)`
*   `hourly(30)`
*   `daily(22:30|13:30)`
*   `weekly(sunday@12:00)`
*   `monthly(13@05:00)`

## Target path
*DISCLAIMER: If you use Kometa overlays, make sure that this path is mapped to the asset folder from Kometa!*

The path where to store the finished assets in, by default `/assets`.  

## Source directories
*Disclaimer: Priority is from TOP to BOTTOM (DESC).*

Fill in all the paths you want to use (See “+ Add source dir” for additional paths), by default `/posters/xyz`.  
You can change priority by dragging the hamburger icon.

## Library names
Fill in all the libraries from your Plex instance(s) (See “+ Add library” for additional libraries), by default `Movies`, `TV Shows`.  

## Instances
Fill in all the instances to use (See “+ Add instance” for additional instances), default instance names: `radarr1`, `sonarr1`, `plex`.  

## Options
### Asset folders
Check this if you (want to) use folders for your assets, instead of a flat file structure.

### Border replacer
*DISCLAIMER: Currently only able to remove the white border.*

Run border replacerr after matching assets.

### Unmatched assets
Run unmatched assets when poster_renamerr has ran.

### Single run on new item
Run poster_renamerr when a new item is added in one of your arr’s.

#### Webhook configuration in *arr’s
##### *arr
1. Open your *arr
2. Go to `Settings`
3. Go to `Connect`
4. Click on `+`
5. Name: `Daps-UI`
6. Select ONLY 1 the following     
    6.1 `On File Import` (recommended for Radarr)     
    6.2 `On Import Complete` (recommended for Sonarr)     
    6.3 `On Grab` (not recommended)          
    6.4 `On “x” Add` (not recommended, mainly used for testing)      
7. Webhook URL: `http://instance or ip:port/arr-webhook`
8. Method: `POST`
9. Click on `Test`
10. Click on `Save`

For more information visit [Servarr Wiki](https://wiki.servarr.com)

### Upload to Plex
Directly upload assets to Plex, without the use of Kometa

### Reapply posters
Force upload of all posters to Plex for that specific run (webhook items will only force upload the items available in the webhook), this will remove Kometa overlays when applicable!

## + Add source dir  
Add an extra source directory for posters.

## + Add library  
Add an extra Plex library.

## + Add instance  
Add an extra instance.
