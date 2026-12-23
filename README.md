# iptv-infos

Page web publique de mon application IPTV, exigée par Google.

## Pourquoi ce dépôt existe

L'application (dépôt privé `iptv`) peut enregistrer la progression de lecture et les favoris dans le Google Drive de chacun. Pour que la connexion Google soit publiée « en production », Google exige deux adresses web publiques :

- une page d'accueil : https://marcbat.github.io/iptv-infos/
- des règles de confidentialité : https://marcbat.github.io/iptv-infos/confidentialite.html

Sans elles, l'application reste en mode test et il faut se reconnecter tous les 7 jours sur chaque appareil.

## À savoir

- **Ne pas supprimer ce dépôt ni le rendre privé** : les deux adresses cesseraient de marcher.
- Ces adresses sont indiquées dans la console Google Cloud, projet « IPTV », Google Auth Platform, page « Branding ».
- Le site est hébergé par GitHub Pages, depuis la branche `main`. Une modification est en ligne après quelques minutes.
- Si l'application utilise de nouvelles données Google, mettre à jour `confidentialite.html`.
- Ce dépôt est public : n'y mettre ni code de l'application, ni mot de passe, ni identifiant.
