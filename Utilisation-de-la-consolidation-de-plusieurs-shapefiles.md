Voici la description pour utiliser la consolidation de plusieurs shapefiles dans l'**extension Physiocap pour QGIS**. 
Il s'agit de permet de faire : 
* des modifications de points dans les shapefile "Diametre mm"
* de les sauvegarder
* d'en faire un shapefile de consolidation global
* de réaliser des analyse inter et intra parcellaires sur la donnée modifiée.

Les modifications peuvent être par exemple : 
* des déplacements de points en cas de capture GPS médiocre, 
* des remplacements lors d'une nouvelle capture (la précédente s'avérant fausse)

## L'utilisation de l'extension est globalement inchangé
Après avoir traiter vos données du jour2, voici comment traite les données du jour3
![Même usage pour filtrer vos données](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/version_1_5/Travail%20sur%20le%20donn%C3%A9es%20du%20troisieme%20jour.png)

## Entrez en mode édition du shapefile jour3/Diametre en mm
Choisir dans le popup menu "Basculer en mode edition", puis utiliser les options de sélection (par exemple "Sélection des entités avec un polygone"). Dans le menu Editer, choisir "Déplacer l'entité" pour modifier la position des points sélectionnés ou "Supprimer les entités sélectionnées".
**_De nombreuses autres possibilités de modification sont offertes par QGIS_**.
A la fin de vos modifications, vous devez sauver votre travail. Vous allez déposer dans un nouveau shapefile dans un répertoire "Consolidation par jour". Ce répertoire doit être créé par vous même dans votre espace projet (au même niveau que chaque "journée" de traitement.
![Sauver les modifications](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/version_1_5/Editer%20pour%20modifier%20Diametre%20du%20jour%203%20et%20enregistrer%20sous%20la%20selection.png)


 


