# Homelab - Docs - Base

Filename: `docker-compose.base.yml` and deploy via: `./deploy.sh base`.

This is a base stack that creates common services, such as Postgres, that are used by other stacks/services. Contains the following services:

## Service - Traefik

> Traefik serves as a reverse proxy that routes traffic from port 80 and port 443 (defined in `.env` file via `HTTP_PORT` and `HTTPS_PORT`) to the destination Docker container based on the URL rule. Traefik also provides a web dashboard accessible at `https://traefik.DOMAIN_NAME/dashboard/#/`.

* **Official website:** <https://containo.us/traefik/>
* **Web url:** `https://traefik.DOMAIN_NAME/dashboard/#/`
* **Web authentication:** Forward authetication via Authelia and LDAP. Your user must be added to the `cn=traefik` LDAP group.
* **Needs manual configuration:** No

## Service - Redis

> Redis is an open source (BSD licensed), in-memory data structure store, used as a database, cache and message broker.

* **Official website:** <https://redis.io/>
* **Homelab url:** None
* **Authentication:** None
* **Needs manual configuration:** No

## Service - Postgres

> PostgreSQL is a powerful, open source object-relational database.

* **Official website:** <https://www.postgresql.org/>
* **Web url:** None
* **Web authentication:** None
* **Needs manual configuration:** No

To log-in into the database via `psql` or Adminer web UI, use `postgres` as the username and the password is the `ADMIN_PASSWORD` from the `.env` file. The hostname is `postgres` (i.e. the Docker container network alias).

## Service - Mongo

> MongoDB is a general purpose, document-based, distributed database built for modern application developers and for the cloud era. 

* **Official website:** <https://www.mongodb.com/>
* **Web url:** None
* **Web authentication:** None
* **Needs manual configuration:** No

No internal authentication. Use `mongo` as the hostname when connecting to this database (i.e. the Docker container network alias).

This service also comes with `mongo-init-replica` which initializes the main `mongo` service as a replica. This is needed by the `Rocket.chat` service. This container automatically stops after the replica has been initialized.

## Service - Authelia

> The Single Sign-On Multi-Factor portal for web apps 

* **Official website:** <https://www.authelia.com/>
* **Web url:** `https://auth.DOMAIN_NAME/`
* **Web authentication:** Forward authetication via Authelia and LDAP. Your user must exist in the `ou=users` LDAP organization unit.
* **Needs manual configuration:** No

This service is used as a forward authentication for services that do not have their own authelication. This service combined with OpenLDAP servers works as a single-sign-on (SSO).

For example, the Traefik dashboard has no authentication, therefore it is behind Authelia. When you try to access that dashboard at `https://traefik.DOMAIN_NAME/dashboard/#/`, it will first redirect you to `https://auth.DOMAIN_NAME/` so you can log in with your credentials. Authelia will look-up your username from `ou=users` LDAP organization unit, then it will check based on Authelia's config that if you belong to group `cn=traefik,ou=groups`. If everything is OK, it will set cookies and redirect you back to the Traefik dashboard.

Some services, such as Gitea, NextCloud, Grafana, OpenProject, have their own internal authentication mechanism and support LDAP too. In this case, Authelia is not needed.

## Service - Static

Just a simple Nginx service that serves static files from `./data/static` at `https://static.DOMAIN_NAME/`.

## Service - OpenLDAP

> OpenLDAP Software is an open source implementation of the Lightweight Directory Access Protocol. 

* **Official website:** <https://www.openldap.org/>
* **Web url:** None
* **Web authentication:** None
* **Needs manual configuration:** Yes (see phpLdapAdmin)

This is just a LDAP server, no web UI. If you want to access this LDAP server, you will need to do that through the phpLdapAdmin. Use `cn=admin,${DOMAIN_COMPONENT}` as your username (for example: `dc=example,dc=com`, check your `DOMAIN_COMPONENT` from the `.env` file!) and the password is the `ADMIN_PASSWORD` from the `.env` file.

## Service - phpLdapAdmin

> phpLDAPadmin (also known as PLA) is a web-based LDAP client. It provides easy, anywhere-accessible, multi-language administration for your LDAP server. 

* **Official website:** <http://phpldapadmin.sourceforge.net/wiki/index.php/Main_Page>
* **Web url:** `https://ldap.DOMAIN_NAME/`
* **Web authentication:** LDAP admin credentials.
* **Needs manual configuration:** Yes, you need to add your users!

This is LDAP web UI for the LDAP server. Use `cn=admin,${DOMAIN_COMPONENT}` as your username (for example: `dc=example,dc=com`, check your `DOMAIN_COMPONENT` from the `.env` file!) and the password is the `ADMIN_PASSWORD` from the `.env` file.

You will need to add users! Read the **"User and group management"** section in [**maintenance.md**](maintenance.md) documentation.

## Service - Adminer

> Adminer (formerly phpMinAdmin) is a full-featured database management tool written in PHP

* **Official website:** <https://www.adminer.org/>
* **Web url:** `https://ldap.DOMAIN_NAME/`
* **Web authentication:** Database specific login.
* **Needs manual configuration:** No

If you are logging in into the Postgres, use `postgres` as the username and the password is the `ADMIN_PASSWORD` from the `.env` file, and use `postgres` as the hostname.

## Service - Portainer

> Portainer simplifies container management in Docker, Swarm, Kubernetes, ACI and EDGE environments.

* **Official website:** <https://www.portainer.io/>
* **Web url:** `https://portainer.DOMAIN_NAME/`
* **Web authentication:** Built-in admin authentication and optional LDAP.
* **Needs manual configuration:** Yes

When you first open the web URL of Portainer, you will be asked to create an admin account. The recommended way is to use `admin` as the username and password from the `ADMIN_PASSWORD` variable located in the `.env` file. Next, you may be asked to specify how to connect to the Docker daemon, use the local `/var/run/docker.sock` socket to do that.
