Welcome to the daps-ui wiki!
# Installation guidance
## Docker-compose
Compatible with docker-compose v2 schemas.

### Sample configuration
```yaml
version: "2.1"

services:
  daps-ui:
    container_name: daps-ui
    image: monster117/daps-ui:develop
    environment:
      - APP_MODE=WEB
      - TZ=Europe/Brussels
      - PUID=1000
      - PGID=1000
    ports:
      - "8000:8000"
    volumes:
      - local path to config directory:/config
      - local path to poster source folders:/posters
      - local path to kometa asset folder:/assets
```

## Configuration
### First run
Use:  
```docker-compose up -d daps-ui```

### Configure UI
Launch http://ip:port in your webbrowser.  
Example: http://192.168.1.250:8000

#### Settings
##### Instances
Fill in your instance information, this can be the designated container name or ip address.  

###### Test button
The `Test` button should become green, if not, the container is unable to connect with that specific instance.

###### + Add instance button
Click this button to add a new instance for uhd/anime/.. instances

##### Log levels
Select the appropriate log level, by default `info`.  
In case of issues enable `Debug` now we can do troubleshooting.

##### Unmatched assets
###### Schedule
Configure a schedule for when the unmatched assets should be run.  
Possible options:  
```
  weekly(sunday@12:00)
  hourly(30)
  monthly(13@05:00)
  cron(0 */3 * * *)
```

##### Poster renamerr
###### Schedule
Configure a schedule for when the unmatched assets should be run.  
Possible options:  
```
  weekly(sunday@12:00)
  hourly(30)
  monthly(13@05:00)
  cron(0 */3 * * *)
```

###### Target path
The path where to store the finished assets in, by default `/assets`.  

###### Source directories
Disclaimer: Priority is from TOP to BOTTOM (DESC). 

Fill in all the paths (See “+ Add source dir” for additional paths), by default `/posters/xyz`.  

###### Library names
Fill in all the libraries from your Plex instance(s) (See “+ Add library” for additional libraries), by default `Movies`, `TV Shows`.  

###### Instances
Fill in all the instances to use (See “+ Add instance” for additional instances), default instance names: `radarr1`, `sonarr1`, `plex`.  

###### Options
Some buttons..

###### + Add source dir  
Add an extra source directory for posters.

###### + Add library  
Add an extra Plex library.

###### + Add instance  
Add an extra instance.

#### Poster Renamerr
TBD

##### Unmatched assets
Disclaimer: First time the unmatched assets will be at 100%, Poster Renamerr needs to run first!