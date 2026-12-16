# Chocodada – Fiche PDV

Application Android pour enregistrer les fiches de renseignement des points de vente Chocodada.

- Formulaire vide à chaque nouvelle fiche, champs obligatoires vérifiés
- Type Client : Produit pâtisserie, Supérette, Pâtisserie, École
- Position GPS en un bouton
- Liste des fiches : recherche, modification, suppression
- Export Excel (CSV) dans Téléchargements, ou partage (WhatsApp, Gmail…)
- Fonctionne sans internet (données gardées dans le téléphone)

## Télécharger l'APK

Onglet **Releases** → dernière version → `Chocodada.apk`.
Chaque modification poussée sur `main` reconstruit l'APK automatiquement (onglet **Actions**).

## Modifier les listes

Les choix des listes (VAN, Région, Panel…) sont dans `app/src/main/assets/index.html`, tableau `F` en haut du script.
