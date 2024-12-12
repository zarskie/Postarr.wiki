# Welcome to the daps-ui wiki!

## Installation guidance

### Docker-compose

Compatible with docker-compose v2 schemas.

#### Sample configuration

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

### Configuration

#### First run

Use:  
```docker-compose up -d daps-ui```

#### Configure UI

Launch http://ip:port in your webbrowser.  
Example: http://192.168.1.250:8000

##### Settings

###### Instances

Fill in your instance information, this can be the designated container name or ip address.  

####### Test button
The `Test` button should become green, if not, the container is unable to connect with that specific instance.


##### Poster Renamerr

###### Unmatched assets

Disclaimer: First time the unmatched assets will be at 100%, Poster Renamerr needs to run first!