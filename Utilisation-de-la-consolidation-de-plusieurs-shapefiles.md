Voici la description pour utiliser la consolidation de plusieurs shapefiles dans l'**extension Physiocap pour QGIS**. 
Il s'agit de permettre : 
* des modifications de points dans les shapefile "Diametre mm"
* de les sauvegarder
* d'en faire un shapefile de consolidation global
* de réaliser des traitements inter et intra parcellaires sur la donnée modifiée.

Les modifications peuvent être par exemple : 
* des déplacements de points en cas de capture GPS médiocre, 
* des remplacements lors d'une nouvelle capture (la précédente s'avérant fausse)

à la fin de la procédure, l'organisation des shapefiles sera la suivante
![shapefiles](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/version_1_5/Capture%20du%202017-01-05%2014:01:12.png) 

## L'utilisation de l'extension est globalement inchangée
Après avoir traité et modifié vos données du "jour2", voici comment traiter les données du jour3
![Même usage pour filtrer vos données](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/version_1_5/Travail%20sur%20le%20donn%C3%A9es%20du%20troisieme%20jour.png)

## Entrez en mode édition du shapefile "jour3/Diamètre en mm"
Choisir dans le popup menu "Basculer en mode édition", puis utiliser les options de sélection (par exemple "Sélection des entités avec un polygone"). Dans le menu Editer, choisir "Déplacer l'entité" pour modifier la position des points sélectionnés ou "Supprimer les entités sélectionnées".
**_De nombreuses autres possibilités de modification sont offertes par QGIS_**.
A la fin de vos modifications, vous devez sauver votre travail. Vous allez déposer dans un nouveau shapefile dans un répertoire "Consolidation pour chaque jour". Ce répertoire doit être créé par vous même dans votre espace projet (au même niveau que chaque "journée" de traitement (dans notre exemple dans ~data/exemple)
![Sauver les modifications](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/version_1_5/Editer%20pour%20modifier%20Diametre%20du%20jour%203%20et%20enregistrer%20sous%20la%20selection.png)

## Fusionner les différents shapefiles modifiés en un seul
Il s'agit d'un traitment standard de QGIS.
![Fusionner](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/version_1_5/Menu%20Fussionner%20les%20shapefiles.png)

Précisez les répertoires et les nom de fichiers. Pensez à cocher le type "Point"
![Choix des répertoires pour la fusion](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/version_1_5/Choix%20des%20repertoires.png)
Le shapefile de consolidation global est créé.

## Préparer un groupe et déposer la CONSOLIDATION dans le groupe
Toujours des actions standard de QGIS, créez un groupe Consolidation
![créer un groupe](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/version_1_5/Ajouter%20un%20groupe%20et%20nommer%20consolidation.png)



## Conclusion
Voici l'organisation finale des données 
![A la fin](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/version_1_5/Organisation%20des%20donn%C3%A9es.png)

