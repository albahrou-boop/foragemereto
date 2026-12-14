# 💧 GESTEAU

Application web de gestion de l'eau : forages, compteurs, relevés, factures et paiements.

## Utilisation
- **Application** : https://TON-USERNAME.github.io/gesteau/
- **Backend** : Google Apps Script + Google Sheets (voir dossier Apps Script)
- **PWA** : installable sur Android/iOS (Menu navigateur → « Ajouter à l'écran d'accueil »)

## Comptes
| Rôle | Créé par | Accès |
|---|---|---|
| Admin Principal | Système (`admin`) | Tous les modules |
| Admin Secondaire | Admin Principal | Tous sauf création d'admins |
| Agent | Admin | Collectes + Factures |
| Propriétaire | Auto-inscription par téléphone | Son compteur uniquement |