# Données du calculateur de prix de l'énergie

Ce dépôt ne contient que **les prix** affichés par le calculateur public
`https://fdssit.github.io/calculateur-energie/`.

Le code de l'outil est dans un autre dépôt, `calculateur-energie`.
Rien à y toucher pour une mise à jour mensuelle.

## Les deux fichiers

| Fichier | Rôle |
|---|---|
| `donnees.json` | Les prix lus par le calculateur. **C'est le seul fichier à remplacer chaque mois.** |
| `Modele-donnees-energie.xlsx` | Le classeur de travail, où l'on ajoute la ligne du mois. |

## Mettre à jour

1. Ajouter la ligne du mois dans le classeur Excel, au format `AAAA-MM` en colonne A.
2. Ouvrir `https://fdssit.github.io/calculateur-energie/encodage/` et y déposer le classeur.
3. Vérifier les signalements, corriger si nécessaire.
4. Cliquer sur **Télécharger donnees.json**.
5. Revenir ici : **Add file → Upload files**, déposer le fichier, puis **Commit changes**.
6. Après une minute, vérifier la date affichée en haut du calculateur.

La procédure détaillée pas à pas est distribuée séparément.

## Format du classeur

Une ligne par mois, dans cet ordre de colonnes :

| Colonne | Contenu | Unité |
|---|---|---|
| A | Mois | `AAAA-MM` |
| B | Mazout | € pour 1 545 L |
| C | Électricité, prix moyen commercial | c€/kWh |
| D | Électricité, tarif social mono-horaire | c€/kWh |
| E | Électricité, tarif social bi-horaire jour | c€/kWh |
| F | Électricité, tarif social bi-horaire nuit | c€/kWh |
| G | Gaz, prix moyen commercial | c€/kWh |
| H | Gaz, tarif social | c€/kWh |

Une cellule vide est admise : le mois est alors signalé comme non couvert
dans le calculateur. **Ne jamais mettre 0** à la place d'une valeur inconnue.

## À ne pas faire

- Ne déposer aucun autre fichier ici : le dépôt est public, et l'historique
  garde trace de tout, même après suppression.
- Ne pas modifier les noms ni l'ordre des colonnes du classeur.
