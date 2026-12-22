# Other NAS and home servers

Every app is one [Docker](words.md#docker) container with a [Compose file](words.md#compose-file), so anything that can run a Compose
file can run them.

**With [SSH](words.md#ssh)** (QNAP, Unraid, TrueNAS SCALE, OpenMediaVault, Asustor, UGREEN, Proxmox in a
Debian VM or LXC): sign in ([how to open a terminal and connect](terminal.md)) and run the
installer, with `sudo` if your user can't use Docker.

```sh
curl -fsSL https://github.com/selfhostit/docs/releases/latest/download/install.sh | sudo sh
```

On Unraid it suggests `/mnt/user/appdata`; anywhere else, pick a folder on your data pool
so the apps' databases are part of your [NAS](words.md#nas) backups.

**Without SSH**, paste the app's Compose file into the NAS's Docker app:

| NAS or dashboard | Where |
|---|---|
| QNAP | Container Station > Applications > Create |
| TrueNAS SCALE | Apps > Discover Apps > Custom App (Install via YAML) |
| Unraid | the Compose Manager plugin from Community Applications |
| Portainer | Stacks > Add stack |
| CasaOS, ZimaOS | App Store > Custom Install > Import |

The Compose files are in each app's repository:
[Splitwiz](https://github.com/selfhostit/splitwiz/blob/main/docker-compose.yml),
[should-we](https://github.com/selfhostit/should-we/blob/main/docker-compose.yml),
[Flowy](https://github.com/selfhostit/flowy/blob/main/deploy/docker-compose.yml),
[Troye](https://github.com/selfhostit/troye/blob/main/deploy/docker-compose.yml),
[Shoppa](https://github.com/selfhostit/shoppa/blob/main/deploy/docker-compose.yml),
[Calio](https://github.com/selfhostit/calio/blob/main/deploy/docker-compose.yml),
[Reckon](https://github.com/selfhostit/reckon/blob/main/deploy/docker-compose.yml),
[Pusere](https://github.com/selfhostit/pusere/blob/main/deploy/docker-compose.yml).
Replace `./pb_data` with a full path on your pool, give each app its own [port](words.md#port) (Splitwiz
8090, should-we 8091, Flowy 8092, Troye 8093, Shoppa 8094, Calio 8095, Reckon 8096, Pusere 8097), and set your time zone in `TZ`.

Then follow [phones](phones.md) to reach them over [HTTPS](words.md#https).
