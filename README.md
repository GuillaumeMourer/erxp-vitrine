# ERxP — interrogez votre ERP en français

Posez une question métier, obtenez un tableau ou un graphique tiré de votre base, puis envoyez-le ou programmez-le en rapport.

> Ce dépôt présente le produit. Le code source n'est pas publié.

![Survol d'un code ERP](images/survol.jpg)

## Ce que fait ERxP

- **Questions en français** : pas de menu, pas de filtre à régler. Les questions fréquentes sont rangées par métier (direction, commercial, production, achats et stock) et se lancent d'un clic.
- **Requêtes enregistrées** : une question déjà posée est rejouée directement sur la base, sans appel au modèle. Les valeurs de la question (code article, client, mois, année, durée…) sont reconnues et remplacées dans la requête.
- **Tableaux et graphiques** : courbe, barres ou camembert, au choix, mémorisé par question.
- **Choix et ordre des colonnes** : on coche ce qu'on veut voir et on les range ; le choix est repris dans les PDF, les e-mails et les rapports.
- **Rapports composés** : plusieurs questions enregistrées assemblées en blocs, avec des périodes glissantes, un PDF et un envoi programmé.
- **PDF et e-mail** : chaque réponse s'exporte en PDF ou se programme (« Automatiser »), avec aperçu avant envoi.
- **Lecture d'abord** : la base est interrogée en lecture seule ; la modification de petits champs texte est désactivée par défaut et demande une confirmation.
- **Sur iPhone** : même application, adaptée à l'écran.

## Choisir ses colonnes

Au-delà de sept colonnes, les six premières sont affichées ; le bouton « Colonnes » permet de cocher, décocher et ordonner. Quand des colonnes sont masquées, les PDF et les rapports le mentionnent.

![Choix des colonnes](images/pc-colonnes.jpg)

## Composer un rapport

Chaque bloc reprend une question enregistrée : chiffre, liste ou graphique, largeur, période. Une période « glissante » met le rapport à jour à chaque envoi. Un rapport peut être enregistré, exporté en PDF ou programmé (chaque jour, semaine, mois, ou une fréquence personnalisée).

![Composer un rapport](images/pc-rapport.jpg)

Aperçu du rapport tel qu'il sera envoyé :

![Aperçu du rapport](images/pc-rapport-apercu.jpg)

## Modifier une donnée depuis le tableau

Lecture seule par défaut. Dans les réglages, on autorise colonne par colonne la modification de petits champs texte (libellés, notes, adresses). Chaque changement demande une confirmation.

![Réglages des colonnes modifiables](images/pc-reglages.jpg)
![Confirmation avant modification](images/pc-confirm.jpg)

## Tous les résultats

Quand la liste affichée est raccourcie, une fenêtre paginée donne accès à l'ensemble.

![Tous les résultats](images/pc-tous.jpg)

## Sur iPhone

<p>
  <img src="images/iphone-accueil.jpg" width="250" alt="Accueil sur iPhone">
  <img src="images/iphone-edition.jpg" width="250" alt="Modification d'une cellule sur iPhone">
  <img src="images/iphone-tous.jpg" width="250" alt="Tous les résultats sur iPhone">
</p>
<p>
  <img src="images/iphone-colonnes.jpg" width="250" alt="Choix des colonnes sur iPhone">
  <img src="images/iphone-rapport.jpg" width="250" alt="Composer un rapport sur iPhone">
  <img src="images/iphone-rapport-apercu.jpg" width="250" alt="Aperçu du rapport sur iPhone">
</p>

## Exemples de questions

- Chiffre d'affaires des douze derniers mois, mois par mois
- Qui paie bien au-delà du délai accordé ?
- Quels gros clients n'ont plus commandé depuis deux mois ?
- Quels composants manquants bloquent le plus d'ordres de fabrication ?
- Que nous coûte la non-qualité, par cause ?
- Stock dormant depuis plus de 6 mois et valeur immobilisée

## Principe

Question en français → recherche dans les requêtes enregistrées, ou génération SQL à partir du schéma → exécution sur la base → tableau, graphique, PDF ou rapport.

Le modèle peut tourner en local ; une API cloud est possible si la configuration l'autorise.

## État

- Aujourd'hui : questions en langage naturel, requêtes enregistrées à variables, graphiques, choix des colonnes, rapports composés et programmés, PDF ; modification de petits champs texte désactivée par défaut. Démonstration sur base SQLite.
- À valider avec un premier client : branchement sur une base réelle, envoi des e-mails.
- Feuille de route : préparation de devis, commandes et OF, avec validation humaine.

Les données et entreprises visibles dans les exemples sont fictives.

## Contact

gmourer@gmail.com

© 2026 Guillaume Mourer. Tous droits réservés.
