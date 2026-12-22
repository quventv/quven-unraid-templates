# Unraid templates for Quven

[![Image](https://img.shields.io/badge/image-ghcr.io%2Fquventv%2Fquven-2496ED?logo=docker&logoColor=white)](https://github.com/users/quventv/packages/container/package/quven)
[![Unraid](https://img.shields.io/badge/Unraid-Community%20Applications-F15A2C?logo=unraid&logoColor=white)](https://forums.unraid.net/topic/200728-support-quven-server/)
![amd64 and arm64](https://img.shields.io/badge/platform-amd64%20%7C%20arm64-555555)
[![Last commit](https://img.shields.io/github/last-commit/quventv/quven-unraid-templates)](https://github.com/quventv/quven-unraid-templates/commits/main)

The Unraid template of [Quven](https://quven.tv), a self-hosted media server.

| Template | Installs |
|---|---|
| [`quven.xml`](quven.xml) | Quven Server, from `ghcr.io/quventv/quven:latest` |

The server runs as 99:100, the user Unraid gives to shares and to appdata, so no permission has to be changed before the first start. An installation made with the earlier template keeps the user 10001:10001 and its appdata folder: leave both as they are.

The server uses host networking and listens on port 5181. After the first start, open the console of the container, link the server to your Quven Account and create the libraries:

```sh
quven account link
quven library add /media
```

The first command prints an address: open it and approve the server. The second reads the names of your files, creates a library for each kind of media it recognises and starts the first scan. Libraries can also be added from the Quven application for Windows or macOS, where the share chosen as Media appears as `/media`, or from [app.quven.tv](https://app.quven.tv) with Pro.

Hardware transcoding needs the Docker Compose files published on [quven.tv](https://quven.tv).

## Licence

The MIT licence in `LICENSE` covers the files of this repository. Quven itself is proprietary software under its own agreement.

## Support

Questions go to the [support thread](https://forums.unraid.net/topic/200728-support-quven-server/) on the Unraid forum, or to info@quven.tv.
