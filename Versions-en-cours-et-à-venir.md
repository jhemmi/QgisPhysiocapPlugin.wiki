La dernière version est décrite en haut du document. Sauf pour les versions Beta qui sont en cours de test , elle est déposée dans le dépôt standard de QGIS.

Évolutions de la **Version 1.8.2 ECART** (fin mars 2017)
* Ajout du nombre et des écart type mais aussi des médianes lors du calcul des moyennes d'INTER
* Traduction italienne
* Écartements hémisphère Sud compatibles

Évolutions de la **Version 1.7 CONSOLIDATION** (mars 2017)
* Choix d'un répertoire cible pour les données produites par l'extension (différent du répertoire des données brutes - MID)
* Consolidation de shapefiles modifiés puis fusionnés dans QGIS, pour une prise en compte dans Inter et Intra. Détails de cette option dans [ici](https://github.com/jhemmi/QgisPhysiocapPlugin/wiki/Doc-Utilisateur-avanc%C3%A9-:-Consolidation-de-plusieurs-shapefiles-pour-un-traitement-Inter-et-Intra-des-donn%C3%A9es-fusionn%C3%A9es)
* Possibilité de lire des shapefiles issus de Physiocap V8 (cf issu 38)
* Modification du nommage dans le panneau des couches (MOY et INTER apparaissent) 
* Amélioration des choix dans Affichage : Possibilité de nommer ses thématiques et nouveau mode de calcul du nombre d'isolignes à partir de l'écart entre lignes
* Traduction Italienne en relecture

______________________________________________________________________________________
Cette version 1.7 est testée sur deux plateformes Windows et trois plateformes Linux.
______________________________________________________________________________________
 
Évolutions de la **Version 1.5 Beta jusqu' 1.6.3** (janvier-février 2017)
* Consolidation des modifications de shapefiles pour fusion et prise en compte dans Inter et Intra
* Correction de l'issu 35 (sous linux,avec Gdal > 2.0.2, un algorithme avait changé d'interface).

Évolutions de la **Version 1.4.0 TIPS** (avril 2016)
* TIPS : aide contextuelle dans les écrans (issu 33)
* Création de l'ensemble des unités Physiocap dans Inter et Intra (issu 34)
* Corrections de la traduction anglaise
* Alerte GPS sur limite du calcul Intra
* Correction de l'issu 32 (Gestion du cas d'attribut Inter = Null)

Évolutions de la **Version 1.3.2** (févier 2016)
* Traduction anglaise
* Correction de l'ensemble des encodages de chaînes en Python
* Précisions des paramètres d'interpolation en L93 et GPS (issue [26](https://github.com/jhemmi/QgisPhysiocapPlugin/issues/26))
* Corrections bug mineurs (issues 18 25 30 [voir](https://github.com/jhemmi/QgisPhysiocapPlugin/issues) )
* Améliorations de la gestion des cas 28 29 - création de demande d'améliorations auprès de OSgeo et Qgis
* Liste des cépages allongés
* Précision dans le wiki du détail scientifique des mesures Physiocap

Pour la **Version 1.3.1 Intra**, intégration du calcul Intra parcellaire par 
interpolation :
Points majeurs : 
- Apparition d'un répertoire "raster" dans l'arbre d'un projet Physiocap
- Création d'un sous groupe pour les entités Intra parcellaires - Attribut 
(DIAM, SARM, BIOM)
- Affichage des vignettes Intra Parcellaire et de Isolignes pour chaque parcelle 
- Apparition de l'onglet Affichage pour le choix des entités affichées dans le 
panneau des couches. 
- Dans l'onglet Affichage, possibilité de choisir le répertoire des thématiques du 
plugin. Ainsi, chaque utilisateur pourra affiner et conserver ses propres thématiques. 
Points mineurs : 
- la couche Vitesse n'est plus affichée que si elle est demandé dans Affichage.

Pour la **Version 1.2.3 Inter**, une couche "moyennes d'une seule parcelle" n'est plus affiché.
Modification de forme pour la livraison du plugins dans le dépôt standard QGIS.

Pour la **Version 1.2.0 puis 1.2.2** (mi novembre), voici l'évolution majeure :
- Comparaison Inter parcellaire : extractions à partir d'un contour de parcelles des valeurs moyennes : sarment/m2, diamètre et biomasse. On extrait aussi les points de mesures contenus dans chaque parcelle.

Pour la **Version 1.1.5** (début novembre), voici les évolutions majeures :
- Recherche des MIDs dans l'ensemble de l'arborescence des données.
- Apparition dans la synthèse d'une liste détaillée des MIDs, avec la date début et l'heure de fin, le nombre de mesures brutes et la vitesse moyenne (afin d'identifier plus facilement des MID en doublons)
- Possibilité de créer des shapefiles en GPS plutôt qu'en L93.
- Dans le panneaux des couches, les shapefiles ​d'une itération sont regroupés ​dans un groupe portant le no​m​ de l'analyse Physiocap
- Cépage et mode de taille peut prendre la valeur "Inconnu"

Pour la **Version 1.1** (fin octobre), voici les évolutions majeures : 
* Création et affichage dans le plugin des histogrammes de sarment, diamètre brut et filtré.
* Affichage du fichier de synthèse dans le plugin
* Onglet de paramétrage unique

La **Version 1.0** est la version initiale : testé et distribuable. Elle permet de sauvegarder les paramètres utilisateurs. La gestion des cas erreurs est précise.

