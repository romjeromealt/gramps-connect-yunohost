[![Tests](https://github.com/romjeromealt/gramps-connect-yunohost/actions/workflows/test.yml/badge.svg?event=push)](https://github.com/romjeromealt/gramps-connect-yunohost/actions/workflows/test.yml)

# Statut : bac à sable vs production

> **Ce dépôt est un banc d'essai expérimental.** Pour une installation réelle,
> utilisez le paquet testé en production de dsblank :
>
> ```bash
> sudo yunohost app install https://github.com/dsblank/gramps_connect_ynh
> ```
>
| | ce dépôt | [dsblank/gramps_connect_ynh](https://github.com/dsblank/gramps_connect_ynh) |
| --- | --- | --- |
| Rôle | laboratoire : tester les idées, préparer la convergence | **production** : helpers 2.1, `docker run`, sauvegarde SQLite cohérente, `change_url`, hook pare-feu, docs complètes |
| Helpers | v2.0 (legacy) | v2.1 (style catalogue YunoHost 12) |
| Orientation | essais + comparaison Umbrel/officiel | candidature catalogue officielle |

## gramps-connect-yunohost
<img alt="Package logo" src="https://github.com/YunoHost/yunohost-artwork/blob/ff73c399615f9f97eb49c651e50a5332bfae0e4a/fun/yunohostpackagingopposum.png" width=80>

Paquet experimental de [gramps-connect](https://github.com/dsblank/gramps-connect) pour [YunoHost](https://doc.yunohost.org/dev/packaging/).

<img width="1489" height="704" alt="image" src="https://github.com/user-attachments/assets/1183bb72-520f-44fb-ace7-d88c84724697" />

Réflexions supplémentaires pour l'autre frontend du projet : [gramps-web](https://github.com/gramps-project/gramps-web).

| Élément | Ce qu'il faudrait changer |
| --- | --- |
| Image | `ghcr.io/gramps-project/grampsweb:__VERSION__` (tags datés, bien publiés — plus simples à suivre) |
| Environnement | `GRAMPSWEB_TREE` (arbre unique), `SECRET_KEY` (à stocker dans `data_dir` comme maintenant), `BASE_URL` |
| Redis/Valkey | Recommandé pour les tâches de fond (imports, exports, e-mails) — YunoHost a une ressource `[resources.redis]` qui fournit ça proprement ; en mode simple il est facultatif |
| nginx, permissions, data\_dir | **Identiques** — même API `/api`, même règle « domaine racine seulement », même volume `/data` |

![Screenshot of Gramps Web interface](https://github.com/gramps-project/gramps-web/blob/a0fd55aa280c8ba65473819a4b2590749555b610/screenshot.png)

# Exemples existants

| Umbrel | YunoHost |
| --- | --- |
| `umbrel-app.yml` | `manifest.toml` |
| `docker-compose.yml` | scripts `install` / `upgrade` + `conf/docker-compose.yml` + unité systemd |
| Traefik (reverse proxy, TLS) | nginx + certificat Let's Encrypt automatique |
| `exports/`, volumes | `/var/www/gramps-connect/` (réglages) + `/home/yunohost.app/gramps-connect/` (données) |
| port `3610` exposé en `http://…` | port local `5000` jamais exposé ; HTTPS seul, via nginx |
| comptes de l'app uniquement | idem, plus le contrôle d'accès YunoHost (permission « visitors ») |
| mises à jour via l'app store Umbrel | `yunohost app upgrade` (suffixe `~ynhX`) |
| `docker logs` | `journalctl -u gramps-connect` + rotation des logs (10 Mo × 2) |
| pas de sauvegarde intégrée | `yunohost backup create` / `restore` (données + réglages + conf web) |
| pare-feu Umbrel | nftables YunoHost + hook `post_nftables` (réseau Docker) |

Le paquet Umbrel utilise déjà l’image `tiny-host` (`ghcr.io/dsblank/gramps-connect:tiny-host-1.17.0`) : un conteneur unique avec SQLite, un worker de jobs intégré et des builds `amd64` et `arm64`. C’est donc la voie toute indiquée pour YunoHost : un seul service et un seul volume `/data`.

Le fichier Compose transmet `PUID`/`PGID` (valeur `1000`) et `GRAMPSWEB_BASE_URL`. Dans votre paquet, définissez `PUID`/`PGID` à partir de l’UID et du GID de l’utilisateur système créé par `[resources.system_user]`, et configurez `GRAMPSWEB_BASE_URL=https://$domain$path`. YunoHost fournit le HTTPS, contrairement à Umbrel, qui utilise `http://…:3610`.

## Première connexion

Le premier compte administrateur se crée lors de la première ouverture de l’application. Les comptes familiaux se gèrent dans **Administration → Utilisateurs**. C'est documenté dans `doc/POST_INSTALL.md` du paquet : c'est la première chose que l'utilisateur verra.

## Description courte

Le slogan Umbrel, « Your family tree in the browser, shared with your family », peut servir de description courte en français et en anglais, ou être repris dans la fiche du catalogue.

## Propositions ##

```text
gramps-connect-yunohost/        ← racine du dépôt
├── manifest.toml               ← packaging v2 : ressources, [install], [integration]
├── tests.toml                  ← scénarios de test (CI YunoHost)
├── config_panel.toml           ← panneau « version » et « inscription libre »
├── hooks/
│   └── post_nftables           ← redémarre Docker si le pare-feu a effacé ses règles NAT
├── conf/
│   ├── nginx.conf              ← le proxy_pass vers 127.0.0.1:__PORT__
│   ├── gramps-connect.service  (systemd, durci)
│   └── docker-compose.yml      ← le compose tiny-host (image, port, volume /data)
├── doc/
│   ├── PRE_INSTALL.md          ← prérequis (domaine dédié, RAM, disque)
│   ├── POST_INSTALL.md         ← « le premier compte admin se crée à la première ouverture »
│   └── ADMIN.md                ← fonctionnement global, grands public
└── scripts/
    ├── install                 ← version, garde Docker, compose, systemd, nginx
    ├── upgrade                 ← version lue dans les settings
    ├── change_url              ← régénère compose + nginx au changement de domaine
    ├── config                  ← panneau de configuration
    ├── remove
    ├── backup
    └── restore
```

Le lien entre chaque fichier template et le code qui l'utilise dans `scripts/install` :
```bash
# Garde Docker : installe docker.io/docker-compose-v2 seulement si absent
# (docker.io entre en conflit avec un docker-ce déjà présent)
if ! command -v docker >/dev/null 2>&1 || ! docker compose version >/dev/null 2>&1; then
    ynh_install_app_dependencies docker.io docker-compose-v2
fi
# Plus de ynh_setup_source : tout le code applicatif est dans l'image tiny-host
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

## Template de l’unité systemd

Ce fichier pilote votre application. YunoHost attend qu’il se trouve dans `conf/` — par exemple `conf/gramps-connect.service`. La ligne `ynh_add_systemd_config` du script `install` copie vers `/etc/systemd/system/gramps-connect.service`, en remplaçant `__INSTALL_DIR__` par le chemin réel.

Une unité systemd est un fichier de configuration qui indique au système comment démarrer, arrêter et surveiller un service. C’est comparable au rôle d’un fichier `docker-compose.yml` pour les conteneurs.

### Ce que fait chaque ligne

- **`[Unit]`** : définit les métadonnées et les dépendances. `Requires=docker.service` fait démarrer Docker avant le service.
- **`Type=oneshot` et `RemainAfterExit=yes`** : la commande de démarrage (`docker compose up -d`) se termine après avoir lancé les conteneurs en arrière-plan. Sans `RemainAfterExit=yes`, systemd considérerait le service comme terminé et inactif.
- **`WorkingDirectory=__INSTALL_DIR__`** : le chemin relatif `-f docker-compose.yml` est résolu dans `$install_dir`, où le script `install` a déposé le fichier Compose.
- **`ExecStart` et `ExecStop`** : indiquent les commandes exécutées par `systemctl start` et `systemctl stop`, par exemple lorsque YunoHost démarre, arrête ou redémarre le paquet pendant une installation, une mise à jour ou un redémarrage du serveur.
- **`ExecStartPre`** *(facultatif)* : télécharge la nouvelle image avant le démarrage. Cela simplifie la mise à niveau : changez `VERSION` dans le fichier Compose, puis lancez `ynh_systemd_action --action=restart`.
- **`[Install]`** : `WantedBy=multi-user.target` permet au service de démarrer au lancement du système, comme la plupart des services YunoHost.

### Flux de démarrage
```text
conf/gramps-connect.service
        -- ynh_add_systemd_config -->
/etc/systemd/system/gramps-connect.service
```
Ensuite, `ynh_systemd_action --service_name="$app" --action="start"` (où l’identifiant du paquet est `gramps-connect`) lance `systemctl start gramps-connect`. Celui-ci exécute `ExecStart`, qui démarre le conteneur `tiny-host`.

Les journaux de l’application restent consultables avec `journalctl -u gramps-connect` et dans l’interface d’administration Web de YunoHost, comme pour les autres paquets.

## Deux stratégies possibles

### Option 1 : encapsuler le docker-compose
*La plus fidèle au paquet Umbrel, et la plus rapide.*

Vous réutilisez `deploy/docker-compose.yml` presque tel quel :

- Docker n'est installé que s'il est absent (garde `command -v docker` + `docker compose version` dans `scripts/install`) : un serveur tournant déjà avec docker-ce est conservé tel quel, et `[resources.apt]` a été retiré du manifest.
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
- **`SECRET_KEY` :** dans l'image `tiny-host`, la clé est gérée dans `/data` et survit aux mises à jour — le paquet n'a pas besoin de `gramps.env`. (Pour la variante officielle `gramps-web`, en revanche, `GRAMPSWEB_SECRET_KEY` est à provisionner dans le `data_dir`.)
- **`GUNICORN_TIMEOUT` :** sa valeur par défaut est de 600 secondes pour permettre l’import de gros ZIP de médias (voir `.env.example`). Augmentez également `proxy_read_timeout` dans le modèle Nginx.
- Testez avec `package_check` et une VM de test (voir la documentation YunoHost).

## Il existe une troisième solution : extraire l’image sans lancer Docker

Un paquet peut utiliser une image Docker comme source. À l’installation, [YunoHost](https://yunohost.org/) télécharge les différentes couches de l’image et en extrait les fichiers dans le dossier de l’application. Il utilise pour cela un petit script, [`docker-image-extract`](https://doc.yunohost.org/en/dev/packaging/resources/#sources), sans avoir besoin du moteur Docker.

Certaines applications du catalogue fonctionnent déjà ainsi. Lemmy, par exemple, est classé au niveau 8 : ses trois composants — le serveur, l’interface web et le service d’images — proviennent d’images Docker, pour les architectures amd64 et arm64. KitchenOwl utilise la même méthode, puis lance le programme extrait comme un service système classique.

Cela pourrait permettre de réutiliser l’image prévue pour les petits serveurs : pas besoin d’installer Docker sur le serveur, et YunoHost continuerait de gérer nginx et les sauvegardes comme d’habitude. Ce serait aussi une voie réaliste pour intégrer l’application au catalogue officiel.

Il y a toutefois deux points à régler :

- La version de l’outil d’extraction fournie par YunoHost ne prend en charge que [Docker Hub](https://hub.docker.com/). L’adresse du registre est inscrite directement dans le code (`registry-1.docker.io`), donc l’outil ne peut pas télécharger notre image depuis [ghcr.io](https://ghcr.io/). Il faudrait soit publier aussi l’image sur Docker Hub, soit faire ajouter la prise en charge de ghcr.io à YunoHost.
- L'image contient un système Debian complet, pas seulement un programme. L’environnement Python qu’elle contient dépend de sa propre version de Python et de ses bibliothèques ; il pourrait donc ne pas fonctionner directement sur le Debian du serveur. Il faudrait peut-être lancer le programme depuis le dossier extrait, en l’utilisant comme racine du système (`RootDirectory=` dans [systemd](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)). C’est une hypothèse non testée.

**Mon conseil :** partir du mode `tiny-host`. Le dépôt le prévoit précisément pour ce type d’installation (NAS/Umbrel). Cela réduit le paquet YunoHost à un manifeste simple, un compose avec un seul service, un modèle Nginx et un script d’installation d’environ 20 lignes.


## Données à la désinstallation

La désinstallation conserve les données (`$data_dir` : arbres SQLite, médias, comptes, index, clé secrète). Réinstaller l'application retrouve l'état tel quel.

Pour tout supprimer : `yunohost app remove gramps-connect --purge`. Penser à une sauvegarde avant : `yunohost backup create --apps gramps-connect`.
