Avant d'installer Gramps Connect, vérifiez que :

- **L'application a un domaine (ou sous-domaine) dédié**, par ex. `gramps.mondomaine.tld` — elle ne fonctionne pas dans un sous-dossier comme `mondomaine.tld/gramps` ;
- **Le serveur dispose d'au moins 768 Mo de RAM** (1 Go recommandé ; mesuré : environ 400 Mo au repos, 700 Mo en pointe lors de l'import d'un grand arbre) ;
- **Environ 1 Go d'espace disque** est disponible pour l'image de l'application (environ 650 Mo), auxquels s'ajoutent vos arbres et photos ;
- **Docker sera installé automatiquement** si nécessaire — si votre serveur fait déjà tourner Docker (par ex. docker-ce), il sera conservé tel quel.

La famille se connecte ensuite avec ses propres comptes Gramps Connect : les membres n'ont pas besoin d'un compte YunoHost.
