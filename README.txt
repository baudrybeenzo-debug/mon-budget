MON BUDGET — GUIDE DE L’APPLICATION
==================================

PRÉSENTATION
------------
Mon Budget est une application personnelle de suivi des finances. Elle permet de
saisir les mouvements d’argent, de suivre les dépenses par catégorie, de visualiser
le solde estimé et de piloter son épargne. L’interface est conçue pour être utilisée
sur téléphone, tablette et ordinateur.

ACCUEIL / BUDGET
----------------
• Consulte le résumé de la période : dépenses, revenus comptabilisés et solde estimé.
• Suis les dépenses de chaque catégorie et leur progression par rapport au budget.
• Consulte les informations de période et les indicateurs disponibles.
• Personnalise l’organisation de la page avec le petit engrenage : affiche ou masque
  les blocs et choisis leur ordre d’apparition.

OPÉRATIONS ET CATÉGORIES
-----------------------
• Ajoute et modifie des dépenses ou des entrées d’argent avec le bouton +.
• Classe les opérations dans des catégories personnalisables.
• Recherche et filtre les opérations pour retrouver un mouvement.
• Marque une dépense comme exceptionnelle lorsqu’elle ne doit pas être intégrée
  au budget courant.
• Pour une entrée d’argent, indique si elle doit être comptée dans les revenus.
• Enregistre les remboursements et les participations à des dépenses, avec la
  possibilité de les répartir entre plusieurs dépenses et de gérer les montants
  partiellement remboursés.
• Configure les opérations récurrentes et les dépenses prévues.
• Utilise le raccourci rapide depuis le formulaire d’ajout pour préremplir une
  opération courante ; son icône, son libellé, son montant et sa catégorie sont
  personnalisables dans les paramètres.

ÉPARGNE
-------
• Crée et suis plusieurs comptes d’épargne.
• Enregistre les versements et les retraits.
• Consulte l’avancement des objectifs d’épargne.

CALENDRIER ET PLANIFICATION
--------------------------
• Parcours les opérations par date dans le calendrier.
• Consulte les opérations récentes et les dépenses prévues.

ANALYSES
--------
• Consulte les récapitulatifs et les tendances disponibles pour comprendre
  l’évolution des dépenses et des entrées d’argent.
• Utilise les vues de synthèse pour comparer les périodes lorsque cette option
  est disponible dans l’application.

PARAMÈTRES ET PERSONNALISATION
------------------------------
• Configure les dates de début et de fin de la période budgétaire.
• Renseigne le solde bancaire de départ de la période.
• Ajuste les budgets des catégories, les préférences d’affichage et le thème.
• Personnalise chaque onglet depuis son engrenage : les cartes peuvent être
  affichées ou masquées et réordonnées. « Plus tôt » rapproche une carte du haut
  de la page ; « Plus tard » la déplace vers le bas. La position est indiquée
  sur chaque carte.
• Les préférences de personnalisation sont enregistrées automatiquement.

INSTALLATION SUR IPHONE ET IPAD
-------------------------------
Mon Budget peut être ajouté à l’écran d’accueil et s’ouvrir dans une fenêtre
autonome, sans les commandes habituelles de Safari :

1. Ouvre l’adresse GitHub Pages de Mon Budget dans Safari (pas dans un navigateur
   intégré à une autre application).
2. Appuie sur le bouton Partager.
3. Choisis « Sur l’écran d’accueil ».
4. Vérifie le nom « Mon Budget », puis appuie sur Ajouter.
5. Lance ensuite Mon Budget depuis sa nouvelle icône.

L’application utilise le mode autonome pris en charge par iOS, une icône adaptée
à l’écran d’accueil et un cache hors connexion pour les fichiers de l’interface.
Certaines fonctions natives d’iOS (par exemple les notifications push ou Face ID
comme verrouillage applicatif) ne sont pas garanties par cette version web.

SAUVEGARDE ET DONNÉES
--------------------
Les données sont enregistrées localement dans le navigateur de l’appareil, sous
la clé de stockage monBudgetDataV3. Elles ne sont pas synchronisées automatiquement
entre plusieurs appareils ou navigateurs.

Avant une mise à jour importante, exporte une sauvegarde JSON depuis les paramètres
et conserve le fichier dans un endroit sûr. Cette sauvegarde permet de restaurer
les données si nécessaire. Ne supprime pas les données du site ni le stockage Safari
pour résoudre un problème d’affichage : cela pourrait effacer les informations
locales qui ne sont pas sauvegardées ailleurs.

INSTALLATION ET MISE À JOUR SUR GITHUB PAGES
--------------------------------------------
1. Depuis l’application, exporte d’abord une sauvegarde JSON.
2. Télécharge puis décompresse l’archive de mise à jour.
3. Dans le dépôt GitHub Pages, remplace les six fichiers situés à la racine :
   index.html, app.js, sw.js, manifest.json, logo.png et README.txt.
4. Vérifie que les fichiers sont bien à la racine du dépôt et non dans un dossier
   supplémentaire.
5. Valide les changements avec Commit changes et attends la publication du site.
6. Ferme l’ancien onglet de l’application, rouvre l’adresse du site et actualise
   si nécessaire. Le service worker utilise un identifiant de cache renouvelé
   pour charger les fichiers de la mise à jour.

DÉPANNAGE
---------
• Si l’ancienne interface reste affichée, ferme l’onglet puis rouvre le site après
  la fin du déploiement GitHub Pages.
• Si une page blanche apparaît, ne supprime pas les données locales. Vérifie que
  les six fichiers ont bien été remplacés à la racine du dépôt et que le site
  GitHub Pages est publié.
• Si une modification de personnalisation ne semble pas visible, ferme puis
  rouvre l’application et vérifie que le bloc est bien activé dans le panneau
  de personnalisation de l’onglet concerné.
• En cas de restauration, utilise une sauvegarde JSON récente depuis les paramètres.

CONSEIL
-------
Exporte régulièrement une sauvegarde JSON, notamment avant de remplacer les
fichiers de l’application ou de changer d’appareil.
