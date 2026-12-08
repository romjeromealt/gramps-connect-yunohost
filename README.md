# gramps-connect-yunohost
paquet experimental de gramps-connect pour [YunoHost](https://doc.yunohost.org/dev/packaging/)

| Umbrel | YunoHost |
| --- | --- |
| `umbrel-app.yml` | `manifest.toml` |
| `docker-compose.yml` | scripts `install` / `upgrade` + service systemd (ou compose) |
| Traefik (reverse proxy) | nginx + SSO YunoHost |
| `exports/`, volumes | `/var/www/gramps/` + `/home/yunohost.app/gramps/` |

Le paquet Umbrel utilise déjà l’image `tiny-host` (`ghcr.io/dsblank/gramps-connect:tiny-host-1.17.0`) : un conteneur unique avec SQLite, un worker de jobs intégré et des builds `amd64` et `arm64`. C’est donc la voie toute indiquée pour YunoHost : un seul service et un seul volume `/data`.

Le fichier Compose transmet `PUID`/`PGID` (valeur `1000`) et `GRAMPSWEB_BASE_URL`. Dans votre paquet, définissez `PUID`/`PGID` à partir de l’UID et du GID de l’utilisateur système créé par `[resources.system_user]`, et configurez `GRAMPSWEB_BASE_URL=https://$domain$path`. YunoHost fournit le HTTPS, contrairement à Umbrel, qui utilise `http://…:3610`.

## Première connexion

Le premier compte administrateur se crée lors de la première ouverture de l’application. Les comptes familiaux se gèrent dans **Administration → Utilisateurs**. Reprenez cette information dans votre `post_install.md` YunoHost : c’est la première chose que l’utilisateur verra.

## Description courte

Le slogan Umbrel, « Your family tree in the browser, shared with your family », peut servir de description courte en français et en anglais, ou être repris dans la fiche du catalogue.

## Propositions ##

```text
gramps_ynh/                     ← racine du dépôt (votre repo GitHub)
├── manifest.toml
├── tests.toml                  ← scénarios de test pour package_check
├── hooks/                      (optionnel)
├── conf/                       ← tous les templates, copiés lors de l'installation
│   ├── nginx.conf              ← le proxy_pass vers 127.0.0.1:__PORT__
│   ├── grams.service           (systemd)
│   ├── docker-compose.yml      ← le compose tiny-host (image, ports, volume /data)
│   └── grams.env               (config secrète : SECRET_KEY, etc.)
├── doc/
│   ├── description.md          ← texte de la fiche catalogue
│   └── post_install.md         ← « le premier compte admin se crée à la première ouverture »
└── scripts/                    ← les scripts bash exécutés par YunoHost
    ├── install                 ← crée le .env, copie les templates, démarre le service
    ├── upgrade
    ├── remove
    ├── backup
    └── restore
```

Le lien entre chaque fichier template et le code qui l'utilise dans `scripts/install` :
```bash
ynh_setup_source --dest_dir="$install_dir"                          # tarball GitHub
ynh_add_config --template="docker-compose.yml" \
               --destination="$install_dir/docker-compose.yml"      # conf/docker-compose.yml
ynh_add_systemd_config                                              # conf/gramps-connect.service
ynh_add_nginx_config                                                # conf/nginx.conf
```
## Deux règles à connaître sur ces templates

- Les variables `__INSTALL_DIR__`, `__PORT__`, `__DOMAIN__`, `__PATH__`, `__DATA_DIR__` — ainsi que toute variable Bash définie dans le script, comme `__VERSION__` ou `__PUID__` — sont remplacées automatiquement lors de la copie.
- `ynh_add_config` et `ynh_store_file_checksum` gardent une trace du contenu. Lors d’une mise à niveau, YunoHost ne remplace pas un fichier modifié manuellement sur le serveur et peut vous le signaler.

Une fois le dépôt complet, lancez l’installation de test directement depuis l’URL :

```bash
yunohost app install https://github.com/romjeromealt/gramps-connect-yunohost --debug
```
Ou en local :

```bash
yunohost app install /chemin/vers/gramps-connect-yunohost --debug
```
Ajoutez `--force` si l’application n’est pas encore validée.

## Deux stratégies possibles

### Option 1 : encapsuler le docker-compose
*La plus fidèle au paquet Umbrel, et la plus rapide.*

Vous réutilisez `deploy/docker-compose.yml` presque tel quel :

- `[resources.apt]` installe `docker.io`, `docker-compose-v2` (ou le helper d’installation Docker).
- Le script d’installation copie le compose dans `$install_dir`, puis écrit un fichier `.env` à partir de `deploy/.env.example`, avec les valeurs YunoHost : `BASE_URL=https://$domain`, le port choisi par `ynh_find_port`, `SECRET_KEY` généré par `ynh_string_random` et les identifiants PostgreSQL.
- Lancez `docker compose up -d` au lieu d’utiliser un service systemd. Mieux encore : créez une unité systemd qui exécute `docker compose up` et gère proprement le cycle de vie (`restart`, `journalctl`).
- Nginx, dans `$path`, fait un simple `proxy_pass http://127.0.0.1:$port` et remplace Caddy, puisque YunoHost assure la terminaison TLS.
- Les volumes Docker résident sous `/home/yunohost.app/$app/` afin d’être inclus dans les sauvegardes YunoHost.

**Avantage :** vous suivez les mises à jour amont en changeant simplement le tag de l’image. **Inconvénient :** l’approche est proche du « Docker dans Docker », déconseillé par YunoHost pour les paquets du catalogue officiel, mais acceptable pour un dépôt personnel (installation via `yunohost app install https://github.com/vous/gramps-connect_ynh`).

### Option 2 : la variante « tiny-host »
*La plus adaptée à YunoHost.*

C’est le point clé du dépôt : `deploy/Dockerfile.tiny-host` fournit une image tout-en-un, avec un seul conteneur et un seul volume `/data`. Elle utilise SQLite (mode WAL) au lieu de PostgreSQL, sans Redis ni Caddy séparés. Pour un serveur familial YunoHost, c’est l’équivalent naturel du mode NAS/Umbrel visé par le paquet Umbrel.

Le paquet devient alors trivial :

- Une seule image Docker (ou un seul service, si vous nativisez l’application).
- Un volume unique à sauvegarder.
- Pas de base PostgreSQL à provisionner via `[resources.database]`.

### Détails concrets à ne pas oublier

- Le `docker-entrypoint.sh` amont attend PostgreSQL via `GRAMPSWEB_POSTGRES_HOST`. En mode `tiny-host`, ce bloc est inactif. Si vous conservez l’option PostgreSQL, provisionnez la base avec `[resources.database] type = "postgresql"`.
- **`SECRET_KEY` :** stockez-la dans `conf/gramps.env` via `ynh_store_file_checksum` afin que les mises à jour la préservent.
- **`GUNICORN_TIMEOUT` :** sa valeur par défaut est de 600 secondes pour permettre l’import de gros ZIP de médias (voir `.env.example`). Augmentez également `proxy_read_timeout` dans le modèle Nginx.
- Testez avec `package_check` et une VM de test (voir la documentation YunoHost).

**Mon conseil :** partez du mode `tiny-host`. Le dépôt le prévoit précisément pour ce type d’installation (NAS/Umbrel). Cela réduit le paquet YunoHost à un manifeste simple, un compose avec un seul service, un modèle Nginx et un script d’installation d’environ 20 lignes.

