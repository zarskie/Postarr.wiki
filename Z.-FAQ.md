# Help!
## Changes in settings are not working
In case you change something within the UI and it’s not working, for example the schedule.
You need to manually restart your container to have these being applied.

## Posters are not uploaded to Plex
In case you have an issue with posters not being uploaded in Plex, let’s start with Plex first.

This workaround will make your *arr trigger Plex to update the library, then Daps UI will normally be able to apply and upload the poster towards Plex.

### Plex
Check if `Settings` - `Library` - `Scan my library automatically` is enabled.  
This requires that your media setup can handle inotify, when your media is mounted with NFS, this will NOT work.  
You will also never immediately see media folders/files that are added/deleted/modified reflected in your media library.

### Daps UI
Make sure that in `Settings`, `Upload to Plex` is enabled.

### Workaround for seeing media changes in Plex through your *arrs.
1. Open your *arr
2. Go to `Settings`
3. Go to `Connect`
4. Click on `+`
5. Click on `Plex Media Server`
6. Leave the default notification triggers enabled
7. Host: `instance` or `ip`
8. Port: `port`
9. Auth Token: `Your Plex Token`
10. Leave `Update library` enabled
11. Click on `Test`
12. Click on `Save`

For more information visit [Servarr Wiki](https://wiki.servarr.com)