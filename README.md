# ERxP, l'assistant conversationnel de votre ERP

Posez une question métier en français. ERxP lit la base de votre ERP et répond par un tableau, un graphique ou un dossier de suivi. Il peut ensuite vous l'envoyer en rapport ou vous prévenir par WhatsApp quand un élément nouveau apparaît ou qu'un dossier important avance.

> Ce dépôt présente le produit. Le code source n'est pas publié.
> Toutes les captures viennent d'une base de démonstration : entreprises et chiffres sont fictifs.

![Une question, un tableau, un graphique](videos/question.gif)

**Sommaire** : [Pour qui](#pour-qui) · [Interroger](#interroger) · [Suivre un dossier](#suivre-un-dossier) · [Comprendre et comparer](#comprendre-et-comparer) · [Tableaux de bord et rapports](#tableaux-de-bord-et-rapports) · [Alertes WhatsApp](#alertes-whatsapp) · [Agents](#agents) · [Sur iPhone](#sur-iphone) · [Technique](#technique) · [Mon offre](#mon-offre)

## Pour qui

Les PME industrielles qui ont leurs données dans un ERP, mais attendent un export Excel ou un développement spécifique pour en tirer une réponse.

| Métier | Exemples de questions |
|---|---|
| Direction, finance | Qui nous doit le plus d'argent en retard ? Chiffre d'affaires des douze derniers mois ? |
| Commercial | Quels gros clients n'ont plus commandé ? Quels clients relancer ? |
| Production | Quels ordres de fabrication sont en retard ? Que nous coûte la non-qualité ? |
| Achats, stock | Quels fournisseurs sont en retard ? Combien d'argent dort en stock ? |

Les règles propres à l'entreprise (ce qu'est un retard, un stock dormant) sont définies avec elle.

## Interroger

- **En français**, sans menu ni filtre à régler. Une question peut compléter la précédente.
- **Demandes prêtes par métier**, lancées d'un clic.
- **Demandes enregistrées** : rejouées directement sur la base. Code article, client, mois ou durée sont reconnus et remplacés.
- **Tableaux et graphiques** : courbe, barres ou camembert.
- **Colonnes au choix**, y compris des colonnes d'autres tables liées, sans écrire de SQL.
- **Transparence** : les données lues et les filtres sont indiqués sous la réponse, la requête est consultable.
- **Export** PDF et CSV.

![Ajouter des colonnes d'autres tables](images/pc-colonnes-liees.jpg)

## Suivre un dossier

« Où en est l'OF OF000083 ? » : ERxP remonte la chaîne (commande, composants, achats, stock), signale ce qui bloque et propose la prochaine étape. Le même suivi existe pour les commandes clients, les commandes fournisseurs et les factures. Un OF ou une commande client peut aussi être [surveillé par WhatsApp](#alertes-whatsapp).

![Suivi d'un ordre de fabrication](videos/suivi-of.gif)

## Comprendre et comparer

**« Analyser »** résume un résultat en quelques phrases : ce qu'il faut retenir et quoi traiter en premier. Les totaux et les parts sont calculés par le code, le modèle les rédige, et toute phrase citant un nombre absent des données est retirée. Les chiffres utilisés restent consultables ; le conseil reste à vérifier.

![Analyser un résultat](videos/analyse.gif)

**Comparer deux périodes** : exercice précédent, six ou douze mois glissants, ou dates libres.

![Comparaison de périodes](images/pc-comparaison.jpg)

## Tableaux de bord et rapports

**Tableaux de bord par métier**, actualisés d'un clic, en plein écran si besoin, en clair ou en sombre.

![Tableaux de bord](videos/tableau-de-bord.gif)

**Rapports composés** : on glisse des demandes enregistrées sur la page, la mise en page se dessine seule. Le rapport s'exporte en PDF ou part par e-mail à la fréquence choisie.

![Composer un rapport](videos/rapport.gif)

<p>
  <img src="images/pc-sombre.jpg" width="49%" alt="Tableau de bord en mode sombre">
  <img src="images/pc-rapport-apercu.jpg" width="49%" alt="Aperçu d'un rapport avant envoi">
</p>

## Alertes WhatsApp

**Un dossier, une commande, un ordre de fabrication est particulièrement important pour vous ? Soyez alerté en temps réel de son avancement.**

### Alerte sur un dossier

Depuis le suivi d'une commande client, d'un OF ou d'une offre, « Surveiller » envoie un message WhatsApp quand le dossier change :

- **toute l'évolution** : changement de statut, date prévue déplacée, avancement de la fabrication, livraison, facture ;
- ou **seulement les blocages** (retard, composant manquant, facture échue), et leur levée ; pour une offre, aussi son issue ;
- en option, **l'alerte d'immobilité** : rien n'a bougé depuis 3, 5, 10, 15 ou 30 jours.

![Surveiller un ordre de fabrication](videos/surveillance-dossier.gif)

### Alerte sur une demande

Sur une réponse en tableau, « Surveiller » signale chaque **nouvel élément** : une commande en retard de plus, un OF qui dérape.

Dans les deux cas, ERxP relit la base au rythme choisi, de toutes les 5 minutes à une fois par jour, et n'envoie rien s'il n'y a rien à signaler.

![Activer une alerte](videos/alerte-whatsapp.gif)

Le numéro se règle dans l'application, avec un envoi de test. Les alertes se gèrent aujourd'hui depuis un iPhone ou un Mac.

![Réglage du numéro](images/pc-reglages-alertes.jpg)

## Agents

ERxP embarque **OpenClaw**, installé vierge et séparé de tout le reste. Il transporte les alertes WhatsApp et héberge les agents.

**Le socle est prêt pour déployer des agents autonomes : il reste à définir vos besoins.** Chaque agent reçoit seulement les outils utiles à sa mission.

| Agent | Ce qu'il fait | Ses limites |
|---|---|---|
| MailWatcher | Lit une boîte mail (Gmail, Yahoo, iCloud, Outlook / Microsoft 365, IMAP) et résume les messages et leurs PDF joints | Lecture seule : il ne peut ni envoyer, ni supprimer, ni marquer comme lu |
| Calendar | Tient l'agenda des relances (clients, fournisseurs, offres, commandes, OF) et résume la journée ou la semaine : rendez-vous, chevauchements, créneaux libres | N'envoie rien et ne modifie rien dans l'ERP ; c'est vous qui enregistrez l'événement dans votre agenda |

Les deux sont à configurer sur vos comptes et à éprouver avec vous avant la mise en service.

## Sur iPhone

La même application, adaptée à l'écran.

<p>
  <img src="images/iphone-resultat.jpg" width="24%" alt="Résultat d'une question">
  <img src="images/iphone-suivi.jpg" width="24%" alt="Suivi d'un ordre de fabrication">
  <img src="images/iphone-tableau.jpg" width="24%" alt="Tableau de bord">
  <img src="images/iphone-alerte.jpg" width="24%" alt="Activer une alerte">
</p>

## Technique

```
Question en français
   → recherche parmi les demandes enregistrées
   → sinon, requête SQL écrite par un modèle à partir du schéma utile
   → exécution en lecture sur la base
   → tableau, graphique, dossier, PDF, rapport ou alerte
```

| Élément | Choix |
|---|---|
| Interface | React, Vite, Tailwind |
| Serveur | Node.js, Express |
| Recherche des demandes et du schéma | Python, ChromaDB |
| Bases | SQLite (démonstration), SAP SQL Anywhere 17 (ODBC) |
| Modèle | Service cloud au choix, via une API (Claude aujourd'hui) |
| Envois | E-mail (SMTP), WhatsApp (OpenClaw) |
| Agents | OpenClaw embarqué : MailWatcher, Calendar |

### Vos données

- La base reste chez vous ; ERxP y lit.
- La modification de petits champs texte (libellés, notes, adresses) est **désactivée par défaut**, autorisée colonne par colonne, avec confirmation.
- Le modèle reçoit la question et la partie utile du schéma. Il reçoit aussi des résultats, noms et montants compris, quand vous cliquez sur « Analyser », pour la phrase de commentaire (désactivable) et pour les questions qui en suivent une autre.
- Les agents envoient au modèle ce qu'ils lisent pour vous répondre : messages, PDF joints, titres d'événements.
- Comptes utilisateurs et connexion obligatoire possibles.

## Où en est le produit

- **Fonctionne sur la base de démonstration** : tout ce qui est montré ci-dessus.
- **À valider avec un premier client** : le branchement sur sa base réelle et ses règles métier.
- **Prêt à adapter** : le socle d'agents, MailWatcher et Calendar, selon vos besoins.
- **Prévu** : un modèle exécuté en local pour les entreprises qui ne veulent aucun service cloud.

## Mon offre

Je suis Guillaume Mourer, développeur polyvalent installé à Strasbourg (GM IA Solutions).

- **8 ans chez OC2I, éditeur d'ERP** : je connais de l'intérieur les données, les processus et les utilisateurs d'un ERP industriel.
- **3 ans de tierce maintenance applicative** en .NET et Java.
- **5 ans dans la presse** : développeur PHP et JavaScript sur des sites à haute disponibilité, puis chef de projet, notamment de l'équipe du Point chez SdV Plurimédia.
- **Intelligence artificielle** : ces dernières années, veille et autoformation, en particulier appliquées à l'ERP, le domaine que je connais le mieux.

Mes prestations ne se limitent pas à ERxP :

- **Conseil et cadrage** : repérer les tâches où l'IA apporte un vrai gain, choisir les outils et les modèles en tenant compte du coût et de la confidentialité.
- **Accompagnement des équipes au quotidien** : intégrer les outils d'IA dans le travail réel de chacun, pour gagner en productivité et en confort.
- **Systèmes agentiques sur mesure** : des agents aux droits limités, avec une validation humaine quand une action engage l'entreprise.
- **Intégration et développement** : questions en langage naturel sur vos données, recherche dans vos documents, rapports et alertes automatiques, applications web.

ERxP en est la démonstration. Pour le mettre en place chez vous, je le déploie moi-même : cadrage des questions et des règles métier, branchement sur votre base, demandes et rapports par métier, prise en main.

## Contact

gmourer@gmail.com

© 2026 Guillaume Mourer. Tous droits réservés.
