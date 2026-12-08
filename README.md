# Unraid templates for Quven

[![Image](https://img.shields.io/badge/image-ghcr.io%2Fquventv%2Fquven-2496ED?logo=docker&logoColor=white)](https://github.com/users/quventv/packages/container/package/quven)
[![Unraid](https://img.shields.io/badge/Unraid-Community%20Applications-F15A2C?logo=unraid&logoColor=white)](https://forums.unraid.net/topic/200728-support-quven-server/)
![amd64 and arm64](https://img.shields.io/badge/platform-amd64%20%7C%20arm64-555555)
[![Last commit](https://img.shields.io/github/last-commit/quventv/quven-unraid-templates)](https://github.com/quventv/quven-unraid-templates/commits/main)

The Unraid template of [Quven](https://quven.tv), a self-hosted media server.

| Template | Installs |
|---|---|
| [`quven.xml`](quven.xml) | Quven Server, from `ghcr.io/quventv/quven:latest` |

The template runs the server as UID and GID 10001, so the appdata folder has to belong to that user before the first start:

```sh
mkdir -p /mnt/user/appdata/quven && chown -R 10001:10001 /mnt/user/appdata/quven
```

The server uses host networking and listens on port 5181. After the first start, link it to your Quven Account:

```sh
docker exec -it Quven /app/Quven.Local.Server account link
```

Hardware transcoding needs the Docker Compose files published on [quven.tv](https://quven.tv).

## Licence

The MIT licence in `LICENSE` covers the files of this repository. Quven itself is proprietary software under its own agreement.

## Support

Questions go to the [support thread](https://forums.unraid.net/topic/200728-support-quven-server/) on the Unraid forum, or to info@quven.tv.
