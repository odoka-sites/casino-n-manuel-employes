# Manuel du personnel, version neutre

Page unique, autonome, destinee aux employes. Aucun lien sortant.

| Fichier | Role |
|---|---|
| `index.html` | Le manuel du personnel, style embarque |
| `images/favicon.png` | Icone d'onglet |

Cette version ne contient aucun lien vers le guide de la direction et ne le mentionne
pas. C'est elle, et elle seule, qui se diffuse au personnel.

## Mise en ligne

1. Deposer le contenu de ce dossier a la racine du depot, `index.html` compris.
2. Settings > Pages.
3. Source : `Deploy from a branch`. Branche `main`, dossier `/ (root)`. Save.
4. L'adresse s'affiche en haut de Settings > Pages apres une a deux minutes.

## Quand le manuel change

Ce fichier est une copie de `manuel.html` du depot recrutement. Les deux doivent etre
modifies ensemble. Les quatre differences a reappliquer a chaque fois :

1. La navigation ne contient ni `Accueil` ni `Le guide`.
2. Les trois encadres `Direction : ...` qui renvoient au guide sont retires.
3. La section finale `Les deux documents` est remplacee par `Un dernier mot`.
4. Le pied de page dit `remis a chaque employe`.
