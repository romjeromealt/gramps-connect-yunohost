Le premier compte administrateur se crée à la première ouverture de l'application.

## Inscription libre

Le panneau de configuration « Inscription libre » contrôle `GRAMPSWEB_REGISTRATION_DISABLED` : par défaut, l'inscription est désactivée.

Attention : même activée, l'inscription ne fonctionne réellement que si un serveur SMTP est configuré pour Gramps Web (l'inscription envoie un e-mail de confirmation à la personne et une notification au propriétaire). Sans SMTP, les comptes auto-inscrits restent bloqués en « unconfirmed ». La configuration e-mail (GRAMPSWEB_EMAIL_HOST, etc.) n'est pas gérée par ce paquet ; en attendant, les comptes peuvent être créés par l'administrateur dans l'interface « User administration » de l'application.
