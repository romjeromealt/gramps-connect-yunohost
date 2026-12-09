
## Données à la désinstallation

La désinstallation conserve les données (`$data_dir` : arbres SQLite, médias, comptes, index, clé secrète). Réinstaller l'application retrouve l'état tel quel.

Pour tout supprimer : `yunohost app remove gramps-connect --purge`. Penser à une sauvegarde avant : `yunohost backup create --apps gramps-connect`.
