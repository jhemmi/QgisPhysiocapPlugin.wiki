QGIS Physiocap Extension installation & utilisation (version 1.7.0). La version de ce document en Anglais ou en Italien n'existe pas. Par contre, l'extension est traduite est Anglais (exception de plusieurs Tips) et en Italien.  
_Physiocap QGIS plugin installation & usage (1.7.0) is not translate in English nor in Italian. The plugin (except several Tips) is translate in English and in Italian._

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
L'extension est compatible avec les versions 2.4 à 2.18 de QGIS. Nous 
conseillons l'utilisation de QGIS 2.14 LTR.
Ne pas basculer vers QGIS 3 si vous voulez utiliser l'extension Physiocap
pour QGIS.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Voici la documentation de l'extension Physiocap pour QGIS qui permet de traiter les données brutes du [capteur Physiocap](https://github.com/jhemmi/QgisPhysiocapPlugin/wiki/C'est-quoi-Physiocap-%3F) et de visualiser les résultats filtrés sous QGIS. 

Pour mieux connaitre QGIS, vous pouvez consulter [une petite introduction sur les SIG](http://docs.qgis.org/2.14/fr/docs/gentle_gis_introduction/index.html) ou [le Manuel Utilisateur de QGIS](http://docs.qgis.org/2.14/fr/docs/user_manual/index.html). Sous Windows, QGIS est installé de préférence avec un "installateur indépendant" plutôt qu'avec la livraison OSGEO.

_Préambule : si vous manquez de données de test, un petit jeu fictif est disponible dans $HOME/.qgis2/python/plugins/PhysiocapAnalyseur/data (mais n'hésitez pas à acheter un capteur)._

Dans la suite de ce document les versions précisées concernent celles de l'extension.

## Comprendre l'extension en moins d'une minute

Pour aller vite car vous connaissez déjà Physiocap, QGIS et savez installer des extensions.
Trois phases pour utiliser l'extension : 
* Dans l'onglet "Params" vous précisez vos paramètres généraux (où sont vos données MID ?) et de filtration (diamètres à exclure). Vous filtrez avec le bouton "Filtrer les données brutes". Les résultats synthétiques du dernier filtre sont visualisés dans les onglets "Synthèse" et "Histo", mais aussi dans les couches QGIS (demandées dans Affichages : DIAMETRE ..)
* Dans l'onglet "Parcelles", vous retrouvez votre contour de parcelles (qui doit être préalablement ouvert dans QGIS) avec le bouton "Rafraîchir les listes de vecteurs". Vous choisissez une des vos itérations de données filtrées. Vous obtenez les moyennes inter parcellaire avec le bouton "Moyennes Inter parcellaire".
* Toujours dans l'onglet "Parcelles", vous enchaînez des interpolations de données pour créer des images intra parcellaire avec le bouton "Image Intra parcellaire".

Retrouvez tous les choix d'affichages dans l'onglet "Affichage" et la possibilité de contribuer dans le menu "A propos".

## Installation de l'extension (plugin) 

L'extension s'installe depuis le dépôt standard de QGIS (version >= 2.4).
L'[outils d'installation des extensions](http://docs.qgis.org/2.14/fr/docs/user_manual/plugins/plugins.html) est accessible depuis le menu Extension, sous menu "Installer/Gérer les extensions"

_Réalisez simplement une mise à jour si une version précédente est déjà installée._

Trouvez dans les extensions non installés, celle de Physiocap. Sélectionnez-là et cliquez sur le bouton Installer (en bas à droite).
![Extensions non installées](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/DOC_USER/Physiocap%20Non%20Installe.png)

Dans la fenêtre des extensions installées, vérifiez que la version est bien 1.7.0 (et non 1.3.1 comme sur la copie d'écran ci dessous).
![version](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/DOC_USER/Plugin%20Physiocap%20Version.png) 

Dans la barre d'outils, l'icone !["Phy"](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/icon.png) permet de lancer Physiocap Analyseur. Dans le menu Extension, le menu Physiocap permet aussi d’accéder à Physiocap Analyseur.

Si vous n'avez jamais installé aucune extension sous QGIS, ouvrir le menu Extension, puis "Installer/Gérer les extensions" (onglet "Paramètres") et vérifiez que vous pointer vers le dépôt standard de QGIS.
![dépôt standard de QGIS.](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/DOC_USER/Ecran%20Parametres%20Extensions.png)

Il est nécessaire d'installer le plugin Processing (qui est installé par défaut avec QGIS). Si vous avez un menu "Traitement", Processing est installé. Sinon installez ou cochez le plugin Processing (même démarche que pour le plugin Physiocap).
 
Note : Aucune installation de librairie Python n'est requise. Celles présentent dans QGIS 2 sont suffisantes (ogr, csv, numpy, mapplotlib, shutil, qgis, saga et pyQT4). 

## Utilisation

### Vos repères et outils
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Une aide contextuelle (TIPS) est disponible.
En caractère noir, elle concerne les onglets et les boutons.
En vert, il s'agit d'une aide sur un écran de saisie que vous pointez.
En vert, les "TIPS" concernent une zone de saisie. En vert italique, il s'agit 
d'astuces contextuelles. Enfin, dans les zones des écrans le nécessitant, 
un bouton "Qu'est-ce que c'est" détaille cette partie de l'écran.
A tout moment vous pouvez accéder aux boutons : 
* "Aide" pour retrouver les liens vers la documentation de l'extension Physiocap. Ces liens 
se trouvent aussi dans l'onglet "A propos".
* "Fermer" pour quitter l'extension.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Dans les journaux (la log) QGIS, deux onglets (Physiocap Information - visible au tiers haut dans la copie d'écran de l'onglet Paramètres et Physiocap Erreurs) permettent de suivre le déroulement du traitement et d'éventuelles erreurs). La Log QGIS peut être visualisée en appuyant sur l'icone !["Log"](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/DOC_USER/Icone_log.png) à bas à droite ou par le menu Vues => Panneaux => Journal des messages. 

Pour activer Physiocap Analyseur,ouvrir QGIS & activer l'icone Physiocap (en haut à gauche sur la copie d'écran de l'onglet Paramètres). Vous pouvez aussi utiliser le menu Extension et le sous menu Physiocap. Dans le dialogue Physiocap, vous pouvez accéder aux onglets Params, Synthèse, Histos, Parcelles, Affichage, A propos.

### Onglet Params
![Onglet Params](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/DOC_USER/Filtrer%20les%20donn%C3%A9es.png)

Dans l'onglet Params (visible à droite dans la copie d'écran ci dessus), vous pouvez préciser vos paramètres  pour les calculs : 
- Le Répertoire des données brutes (MIDs bruts issus du capteur).
- En option, vous pouvez choisir de chercher les MIDs dans les sous répertoires.
- Le Répertoire des données cibles (fichier et sous répertoires créés par l'extension (par défaut, ce repertoire est le même que celui des données brutes)
- Le nom de votre projet Physiocap _(un projet Physiocap est une session de calcul qui est décrit par un paramétrage de filtration)_ qui sert de répertoire de base pour le stockage des résultats, de préfixe pour les fichiers générées et pour nommer le groupe dans le panneau de couches QGIS. ***Un nom concis et un préfixe "PHY_" est conseillé***.
- Choisir votre projection en L93 ou en GPS. Tous les shapefiles générés sont nommés en finissant par "_PROJECTION.shp" (par exemple _L93.shp).
- Les cartes de points et polygones sont générées au format shapefile uniquement.
- Les filtres permettant de nettoyer les données brutes. Utilisez les TIPS pour préciser chaque champ.
- Calculs détaillés : précisez si les informations du vignoble doivent être prises en compte pour un calcul détaillé (ce choix est optionnel).

La sauvegarde des derniers paramètres saisies est effectuée à chaque exécution du calcul.

**_Pour activer les calculs, cliquez sur le bouton "Filtrer les données brutes"_**

_La barre d'avancement indique 100 % à la fin des traitements._

### Organisation des fichiers
Cette description n'est pas à connaitre, car vous retrouvez l'ensemble de ces données directement dans QGIS. Durant l'exécution, l'extension crée le répertoire "Nom projet Physiocap" (en cas d'existence du répertoire, il est créé un répertoire Nom projet Physiocap (puis Nom projet Physiocap(1), le plus haut chiffre est la dernière itération de calcul).
Dans cette racine, l'extension crée les répertoires et les fichiers suivants (même organisation et nommage que l'outil PHYSIOCAP_V8 du CIVC):
![Arbre de données](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/DOC_USER/Organisation%20cible.png)

A la racine des données créées, vous trouvez le fichier de synthèse du traitement : nom-projet-physiocap_resulat.txt (en bleu dans la copie d'écran ci dessus).
- "fichier_sources" contient la copie des données sources brutes (fichiers MID) et une version en csv "nom-projet-physiocap_RAW.cvs" qui contient les mesures brutes (copie de tous les MIDs).
- "fichier_textes" contient deux cvs "nom-projet-physiocap_OUT.cvs" données filtrées et moyennées et "nom-projet-physiocap_OUT0.cvs" même données filtrées **et aussi ** les points sans mesure de diamètre (ou sans sarment - les points à vitesses nulles sont conservées). Les autres cvs sont utiles pour le calcul des histogrammes ("nbsarm*" et "diam*" tous les nombres de sarments et les diamètres bruts et filtrés). "Erreur.cvs" contient la trace des erreurs que vous pouvez aussi retrouver dans la log Physiocap Erreur.
- "histogrammes" contient les fichiers image des histogrammes des sarments, des diamètres bruts et des diamètres filtrés.
- "shapefile" contient les deux fichiers shapefiles résultants du filtrage des données brutes (avec ou sans 0).
Ce répertoire contient un sous répertoire INTER_PARCELLAIRE qui contient les shapefile de moyennes et de points de chaque parcelle.
- un répertoire "INTRA_PARCELLAIRE" contient les rasters et le shapefile d'isoligne de chaque parcelle.

_Dans le cas où vous choisissez un répertoire cible spécifique, toutes les données décrites ci dessus se trouvent dans ce répertoire cible._

**Dans panneaux de couches de QGIS, les shapefiles créés sont dans un groupe qui porte le nom du projet Physiocap**. L'organisation est semblable à celle des fichiers.

Trois thématiques sont ouvertes dans QGIS et sont mises en forme avec les styles qui se trouvent dans $HOME/.qgis2/python/plugins/physiocap_analyseur/modeleQgis. Le détail des thématiques utilisées est décrit dans l'onglet Affichage.

### Onglet Synthèse
Dans l'onglet Synthèse, vous pouvez consulter le "résultat" du dernier traitement effectué.
![Onglet Synthèse](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/DOC_USER/Synthese.png)
La synthèse commence par une liste des MIDs pris en compte. Cette liste peut vous permettre d'identifier des doublons car pour chaque MID, il est présenté date et heure de début et fin de capture, moyenne de vitesse et sarment. Lorsque ces informations sont identiques, il s'agit de MID en doublons.

### Onglet Histogrammes
Dans l'onglet Histogrammes, vous devez demander la création des histogrammes avant de lancer le traitement. Les derniers histogrammes sont affichés.
![Onglet Histogrammes](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/DOC_USER/Histogrammes.png)

### Onglet Parcelles (partie Inter)
Dans l'onglet Parcelles, vous devez rafraîchir la liste avant de demander le calcul des moyennes Inter parcellaire ou Intra Parcellaire à partir d'un contour des parcelles qui vous intéressent et d'un jeu de mesures à comparer.
***Le shapefile de Contour doit être ouvert dans QGIS - Menu Couche => Ajouter un vecteur et donnez le nom de votre shapefile de contour***. Choisissez un contour avec la même projection que celle demandée lors des traitements initiaux.
Vous pouvez efficacement, vous appuyer sur le couche Vitesse pour dessiner vos contours. Une photo aérienne (accessible par l'extension "OpenLayers Plugin") est le meilleur support pour être précis au rang.
![Onglet Parcelle avant](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/DOC_USER/Rafraichir%20les%20parcelles.png)

Le bouton "Rafraîchir la liste des vecteurs" permet de lister les polygones de contours disponibles dans votre projet QGIS mais aussi le jeu de mesures à comparer (shapefiles de points) qui serviront de  base au calcul des moyennes. Le jeu de données de point est identifié par le nom du projet Physiocap.

Le champ de la moyenne Inter parcellaire est le champ de votre contour qui désigne le mieux vos données et que vous désirerez voir avec vos moyennes. Il sera affichable dans vos thématiques ou compte rendu dans l'attribut NOM_PHY.

_Depuis la version 1.7.0, la case à cocher "Uniquement CONSOLIDATION" permet de retrouver des données consolidées (modifiées car la donnée brute était en erreur). Vous pouvez trouvez toutes les explications de cette notion de consolidation dans [ce document spécifique](https://github.com/jhemmi/QgisPhysiocapPlugin/wiki/Doc-Utilisateur-avanc%C3%A9-:-Consolidation-de-plusieurs-shapefiles-pour-un-traitement-Inter-et-Intra-des-donn%C3%A9es-fusionn%C3%A9es). L'utilisation de la CONSOLIDATION est destinée aux utilisateurs avancés. Elle nécessite quelques connaissances QGIS et surtout d'être sûr de la pertinence des corrections sur les données brutes._

Après le choix du contour et du jeu de mesures, vous lancez le traitement par le bouton "Moyennes Inter Parcellaire". 

![Onglet Parcelles après](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/DOC_USER/Moyenne%20Inter.png)

Dans panneaux de couches de QGIS :  
* dans le groupe du projet Physiocap, il est ajouté un shapefile des points de mesures incluses chaque parcelle. 
* en haut du panneaux de couche, un shapefile PROJET_PHYSIOCAP_MOYENNE_INTER_nom_contour permet de montrer les étiquettes des moyennes spécifiques de chaque parcelle.

Dans l'onglet Parcelles de l'extension Physiocap, le bouton "Images Intra Parcellaire" est devenu accessible.

### Onglet Parcelles (partie Intra)
Dans l'onglet Parcelles et seulement après le calcul de "Moyenne Inter Parcellaire", la zone Intra parcellaire devient accessible. 
**L'analyse Intra parcellaire doit être utilisé par quelqu'un d'averti sur les risques d'interpoler des données. L'analyse agronomique qui en résultera doit être pratiquée par une agronome ou un technicien averti.**

Il vous reste à choisir le champ à interpoler. Dans cet exemple, vous interpolez les données de diamètre.
 
Pour le rayon des mesures que vous voulez interpoler : plus vos captures sont proches (tous les rangs) et plus ce rayon pourra être réduit pour avoir une interpolation proche du réel. A l'inverse si vous êtes passés tout les 4 rangs, ouvrez le rayon d'interpolation à 20 m pour lisser l'information.
 
La taille du pixel règle le grain de l'image interpolée. 1 mètre en Lambert 93 est l'optimum.

Le paramétrage des isolignes tient compte des min et max de vos données. Choisissez un nombre d'isolignes (4 ou 5 est le bon compromis). L'extension calcule la distance optimale entre les interlignes.
Depuis la version 1.7, vous pouvez choisir aussi que ce soit l'écartement entre isolignes qui détermine la nombre des isolignes. 
_Vous pouvez préciser les min et max proposés pour "centrer" vos isolignes sur votre cœur de données._

![Onglet Parcelle après Intra Diamètre](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/DOC_USER/Intra%20Parcelles.png)

Pour voir les différences Intra parcellaire, vous pouvez ouvrir les "Propriétés" du raster (bouton droit sur l'entités dans le Panneau des Couches). "Charger" les min et max de cette image (bouton en bas à droite de la copie d'écran). Choisissez "Discret" dans le choix "interpolation des couleurs" (en haut à gauche). Conservez le mode "Intervalles égaux" et 4 ou 5 classes (en haut à droite). Rafraîchir l'affichage par le bouton "Classer" puis "Appliquer". L'affichage deviendra optimal pour comprendre les différences dans cette parcelle.

![Propriétés raster](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/DOC_USER/Rafraichir%20Thematiques.png)

_Pour comparer plusieurs intra parcellaire entre elles, utilisez la même démarche pour un intra global de l'ensemble de vos parcelles et appliquez cette nouvelle propriété aux raster de chaque parcelle._ 

Réitérez votre interpolation pour les sarments ou la biomasse (choisir le champ à interpoler).
Dans le panneaux des couches affichez l'ensemble de vos calcul Intra Parcelaire regroupé par thèmes.

![Pour les sarments](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/DOC_USER/Intra%20Parcelles%20Sarments.png)

Dans chaque cas, les isolignes spécifiques sont calculées. Ces shapefiles sont dans le groupe PROJET_CHAMP_INTRA.

### Onglet Affichages
Cet onglet vous permet de choisir les couches à afficher en fin des traitements. Il est organisé pour les 4 cas suivants :
* calculs initiaux et filtrage 
* résultats des moyennes Inter parcellaire
* détail pour chaque parcelle
* images Intra parcellaire

Dans cet onglet et à droite de chaque affichage, vous trouvez le noms des thématiques (styles et libellés) utilisés par l'extension pour décorer vos couches.  
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Depuis la version 1.6, si vous choisissez de prendre en main vos propres 
thématiques, le nom des thématiques devient modifiable. Attention, ce 
changement est destiné aux utilisateurs avancés de QGIS.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Vos choix d'affichages seront activés lors du prochain calcul.

![Onglet Affichage](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/DOC_USER/Choix%20affichages.png)

##  Organiser votre projet QGIS
Le "projet QGIS" n'est pas sauvé, mais vous pouvez le faire vous même (à vous de gérer la conservation des répertoires de calcul et des shapefile utilisés). Nous conseillons de déposer votre projet sur répertoire cible de votre projet Physiocap.

##  Vos retours et votre contribution
L'extension Physiocap pour QGIS est Open Source. Il est important de faire vos retours de tests ou propositions d'améliorations directement [sur les issues sur GitHub](https://github.com/jhemmi/QgisPhysiocapPlugin/issues). N'oubliez pas de [contribuer (coordonnées pour un virement à jhemmi.eu)](https://sites.google.com/a/jhemmi.eu/objectifs/tarifs) si l'extension vous est utile. Vous pourrez ainsi apparaître dans l'onglet "A propos".
Enfin vous pouvez "liker" [l'extension Physiocap dans QGIS.](http://plugins.qgis.org/plugins/PhysiocapAnalyseur/)