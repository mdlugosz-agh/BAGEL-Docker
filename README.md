# BAGEL-Docker
Dockerize BAGEL ros2 bag file viewer

# START
Build and start with default settings of port
```bash
docker compose up --build                    # http://localhost:5173
```
Build and start on speciefied port
```bash 
BAGEL_PORT=8080 docker compose up --build    # http://localhost:8080
```
Only start, omit `--build` options

# Configure
W pliku `.env` konfigurujemy:
* `BAGEL_PORT` - port na jakim BAGEL jest dostępny
* `BAGEL_REPO_URL` - adres repozytorium BAGEL
* `BAGEL_REPO_REF` - opcjonalnie branch repozytoium BAGEL
i pozostałe parametry
