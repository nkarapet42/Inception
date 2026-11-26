# Inception

A small web infrastructure built with Docker Compose as part of the 42 curriculum. Every service runs from its own Dockerfile based on Debian; no ready-made application images are used.

## Services

| Service | Role |
|---|---|
| nginx | Only entry point, HTTPS on port 443, TLS 1.2 / 1.3 only |
| wordpress | WordPress with php-fpm, installed and configured by script on first start |
| mariadb | Database for WordPress |
| redis | Object cache for WordPress (bonus) |
| ftp | vsftpd server pointing at the WordPress volume (bonus) |
| adminer | Web UI for the database (bonus) |

Containers share a private bridge network. WordPress files and the database live in named volumes bound to `/home/$USER/data`, so data survives container rebuilds.

## Run

```sh
make            # creates srcs/.env from srcs/.env.example if needed, then builds and starts
make down       # stop
make fclean     # stop, remove volumes, data and images
```

Edit `srcs/.env` before the first run and set your own passwords. The real `.env` is ignored by git.
