# ERxP — interrogez votre ERP en français

Posez une question métier, obtenez un tableau ou un graphique tiré de votre base.

> Ce dépôt présente le produit. Le code source n'est pas publié.

![Survol d'un code ERP](images/survol.jpg)

## Nouveautés

### Modifier une donnée depuis le tableau

Lecture seule par défaut. Dans les réglages, on autorise colonne par colonne la modification de petits champs texte (libellés, notes, adresses). Chaque changement demande une confirmation.

![Réglages des colonnes modifiables](images/pc-reglages.jpg)
![Confirmation avant modification](images/pc-confirm.jpg)

### Tous les résultats

Quand la liste affichée est raccourcie, une fenêtre paginée donne accès à l'ensemble.

![Tous les résultats, thème clair](images/pc-tous.jpg)

### Sur iPhone, en thème clair ou sombre

<p>
  <img src="images/iphone-accueil.jpg" width="250" alt="Accueil sur iPhone">
  <img src="images/iphone-edition.jpg" width="250" alt="Modification d'une cellule sur iPhone">
  <img src="images/iphone-tous.jpg" width="250" alt="Tous les résultats sur iPhone">
</p>

## Exemples de questions

- OF en cours : avancement par famille et retard accumulé
- Taux de service par client sur 6 mois
- Stock dormant depuis plus de 6 mois et valeur immobilisée

## Principe

Question en français → recherche dans le cache ou génération SQL à partir du schéma → exécution sur la base → tableau et graphique.

Le modèle peut tourner en local ; une API cloud est possible si la configuration l'autorise.

## État

- Aujourd'hui : questions en langage naturel ; modification de petits champs texte, désactivée par défaut (base SQLite).
- Feuille de route : préparation de devis, commandes et OF, avec validation humaine.

Les données et entreprises visibles dans les exemples sont fictives.

## Contact

gmourer@gmail.com

© 2026 Guillaume Mourer. Tous droits réservés.
