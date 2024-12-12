Welcome to the daps-ui wiki!
# Docker-compose
Compatible with docker-compose v2 schemas.

## Sample configuration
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