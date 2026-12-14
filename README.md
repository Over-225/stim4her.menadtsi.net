# stim4her

## Deploiement LWS

Le workflow [deploy.yml](.github/workflows/deploy.yml) s'execute lors d'un push
sur `main`, ou manuellement depuis GitHub Actions.

- Source : dossier `htdocs/` de ce depot GitHub.
- Destination FTP : `/htdocs/stim4her.menadtsi.net/`, selon la configuration
  actuelle du compte FTP.
- Secrets GitHub Actions requis : `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD`.
- Protocole : FTPS.

Les fichiers du site actuellement sur LWS doivent d'abord etre ajoutes dans
`htdocs/` dans ce depot. GitHub Actions ne les recupere pas depuis le serveur.
Si ce dossier est absent ou vide, le workflow echoue explicitement avant
toute publication FTP et laisse le site heberge inchange.

Ne pas ajouter de mots de passe, de configurations contenant des secrets,
de donnees privees ou l'archive `passation-sige.zip` dans `htdocs/`.
Seul `htdocs/` est envoye, avec exclusion des fichiers `.env`, des metadonnees
Git, de `node_modules/` et de `passation-sige.zip`.
## Verification FTPS en lecture seule

Le workflow [inspect-lws.yml](.github/workflows/inspect-lws.yml) se lance
uniquement manuellement. Il verifie TLS, l'authentification et les deux chemins
`/htdocs/stim4her.menadtsi.net/` et `/htdocs/`. Il ne fournit que des comptages
et la presence d'un fichier index, sans contenu de fichier ni identifiant.
Il n'effectue aucun transfert de fichier ni aucune modification sur LWS.
`FTP_SERVER` doit contenir uniquement l'hote FTP fourni par LWS, sans
protocole, port, chemin ni espaces. Une valeur invalide bloque la consultation
avant toute connexion. Les valeurs des secrets existants ne sont pas relues.
