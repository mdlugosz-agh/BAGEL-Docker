# BAGEL-Docker
Dockerize BAGEL ros2 bag file viewer

# START
```bash
docker compose up --build                    # http://localhost:5173
BAGEL_PORT=8080 docker compose up --build    # http://localhost:8080
```

# Configure
W pliku `.env` konfigurujemy:
* `BAGEL_PORT` - port na jakim BAGEL jest dostępny
* `BAGEL_REPO_URL` - adres repozytorium BAGEL
* `BAGEL_REPO_REF` - opcjonalnie branch repozytoium BAGEL
i pozostałe parametry