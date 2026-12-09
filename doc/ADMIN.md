# Gramps Connect : comment ça fonctionne sur votre serveur YunoHost

## L'idée générale

Gramps Connect est une application qui tourne dans une **« boîte » autonome** (un conteneur Docker) : à l'intérieur, tout le logiciel est préassemblé — le moteur généalogique Gramps, le serveur web, l'interface. YunoHost ne fabrique pas cette boîte : il la **télécharge, la démarre, et joue le rôle de réceptionniste** entre les visiteurs et l'application.

## À l'installation

YunoHost enchaîne une série de préparatifs, un peu comme un déménagement organisé :

1. **Il réserve une identité** : un compte technique dédié sur le serveur (invisible pour vous), « propriétaire » des fichiers de l'application. Personne ne se connecte avec ce compte — c'est une mesure de sécurité.
2. **Il aménage deux espaces de rangement** :
   - un dossier pour les **réglages** (le petit fichier de configuration : quelle image utiliser, sur quel port, etc.) ;
   - un dossier pour les **données** : vos arbres généalogiques, les comptes des membres de la famille, les photos, l'index de recherche. C'est le seul endroit que vous ne devez jamais perdre.
3. **Il télécharge la boîte Gramps Connect** (l'image, environ 650 Mo) et la démarre.
4. **Il installe le réceptionniste** : le serveur web du serveur (nginx) transmet à la boîte Gramps Connect les visites de `https://votre-domaine.tld` — sans jamais l'exposer directement à Internet.
5. **Il enregistre l'application comme service** du serveur : elle redémarre toute seule après une coupure de courant ou un redémarrage.

## Au quotidien

- **La famille se connecte** avec son navigateur sur votre domaine. Chacun crée son compte directement dans Gramps Connect (par défaut, l'inscription libre est fermée — l'administrateur active les comptes).
- **Tout ce que la famille fait** (modifier l'arbre, ajouter des photos) est écrit dans le dossier de données du serveur, à l'extérieur de la boîte. On peut donc mettre à jour l'application sans jamais toucher aux souvenirs de famille.
- **Le pare-feu de YunoHost** protège le tout : seule la porte web (443) est ouverte, la boîte Gramps Connect n'écoute que localement.

## Les opérations courantes

- **Mise à jour** : YunoHost télécharge la nouvelle version de la boîte et la remplace — vos données restent en place, comme changer le moteur sans toucher au coffre-fort.
- **Sauvegarde** : YunoHost photographie l'ensemble (données + réglages + configuration web) dans une archive restaurable. C'est votre filet de sécurité.
- **Suppression** : YunoHost arrête et retire la boîte, nettoie sa configuration. Les données ne sont effacées que si vous le demandez explicitement (option « purger »).

## Les deux points de vigilance

1. **L'application doit avoir sa propre adresse** (par ex. `gramps.mondomaine.tld`) : elle ne sait pas fonctionner dans un sous-dossier comme `mondomaine.tld/gramps` — c'est une limite technique de l'application elle-même.
2. **Un redémarrage du pare-feu du serveur peut couper le réseau interne de la boîte** sans message d'erreur visible. Le hook `post_nftables` installé avec ce paquet redémarre automatiquement Docker dans ce cas.
