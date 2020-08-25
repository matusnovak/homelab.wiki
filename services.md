# Homelab - Docs - Services

## 4. Services

All of the services are grouped into "stacks". Each stack can have one or more service. For example, the "base" stack contains Traefik, Potainer, LDAP server, etc. Each stack has its down `docker-compose` yml file. For example, the base stack is inside of `docker-compose.base.yml` file. You can deploy each stack by its stackname using the `deploy.sh` script, for example: `./deploy.sh haste` which will deploy the Haste service.

The section below contains a list of all stacks and their services. Additionally, it contains any additional manual steps you will need to take in order to install/configure the service.

* [Base](stack-base.md)
* [Aria2](stack-aria2.md)
* [CodeServer](stack-codeserver.md)
* [Drone CI](stack-drone.md)
* [FileBrowser](stack-filebrowser.md)
* [Gitea](stack-gitea.md)
* [Grafana](stack-grafana.md)
* [Haste](stack-haste.md)
* [Jellyfin](stack-jellyfin.md)
* [Matrix](stack-matrix.md)
* [MiniFlux](stack-miniflux.md)
* [NextCloud](stack-nextcloud.md)
* [OpenProject](stack-openproject.md)
* [Organizr](stack-organizr.md)
* [Pi-Hole](stack-pihole.md)
* [qBittorrent](stack-qbittorrent.md)
* [Rocket.chat](stack-rocket.md)
* [TvHeadend](stack-tvheadend.md)
* [VPN](stack-vpn.md)

