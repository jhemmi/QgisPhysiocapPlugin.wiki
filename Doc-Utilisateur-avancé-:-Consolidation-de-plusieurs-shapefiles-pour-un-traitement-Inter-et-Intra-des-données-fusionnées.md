Voici la description de la notion de consolidation de plusieurs shapefiles dans l'**extension Physiocap pour QGIS**. 
Il s'agit d'ouvrir l'extension à des shapefiles de données choisis par l'utilisateurs pour le traitement Inter puis Intra. Différents cas sont ouverts avec la notion de consolidation :
* importer des shapefiles de points issus de Physiocap V8
* utiliser des shapefiles contenant des modifications de l'utilisateur : ces modifications peuvent concerner des points dans les shapefiles "Diamètre mm" (shapefile de données filtrées). 
* accéder au shapefile (avec 0), c'est à dire avec les données filtrées **et** des points sans mesure.
* créer des compilations de shapefiles au fil des traitements de données brutes.

Ce document décrit comment l'utilisateur peut préparer ces modifications :
* en choisissant la donnée de base à modifier
* d'enregistrer ces modifications par le menu "Sauvegarder sous"
* de fusionner toutes ces données modifiées en un shapefile de consolidation global
* de réaliser des traitements Inter et Intra parcellaires sur cette nouvelle donnée consolidée et fusionnée.

Les modifications peuvent être par exemple : 
* des déplacements de points en cas de capture GPS médiocre (cas de rangs proches qui se superposent) 
* des remplacements de points lors d'une nouvelle capture (la précédente s'étant avérer fausse ou insuffisante)

_De nombreux cas de modifications sont possibles. Ils ne peuvent être décrits tous dans ce document qui doit être compris comme un exemple parmi d'autres usages._

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Note : Pour simplifier la fusion, il est nécessaire de déposer chaque modification
dans un seul et même repertoire. Pour retrouver ses données dans le mode 
Consolidation il faut que le shapefile de fusion soit ouvert dans le 
projet QGIS et déposé dans un groupe CONSOLIDATION.

A la différence de l'extension Physiocap, ce module de Consolidation suppose
des utilisateurs qui maîtrisent leurs actions sous QGIS. L'utilisation de 
l'extension est globalement inchangée ; l'utilisateur doit savoir réaliser 
des opérations QGIS Standard (éditer un shapefile, sauver le shapefile 
modifié dans un répertoire spécifique, fusionner des shapefiles, créer un 
groupe, déposer un shapefile dans ce groupe)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


## Filtrer les données capturées pour les deux JOUR_1 et JOUR_2 
Aucun changement dans l'utilisation du module de filtration, voici les données brutes des deux journées.
Dans notre exemple, nous allons travailler sur le JOUR_1 puis sur le JOUR_2, mais de nombreuses autres séquence de modifications sont possibles.
 
## Passer en mode édition du shapefile "JOUR_1/Diamètre en mm"
Choisir dans le popup menu "Basculer en mode édition"

![Même usage pour filtrer vos données](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/CONSOLIDATION/Fin%20Filtration.png)

Puis utiliser les options de sélection (par exemple "Sélection des entités avec un polygone").

![Selection poly](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/CONSOLIDATION/Selection%20Polygone.png)
Dans le menu Editer, on aurait pu choisir de "Déplacer l'entité" pour modifier la position des points sélectionnés ou comme dans notre exemple "Supprimer les entités sélectionnées" après avoir éditer la table d'attributs.

![Supprimer selection](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/CONSOLIDATION/Supprimer%20selection.png)

A la fin de vos modifications, vous devez sauver votre travail. Vous allez déposer dans un nouveau shapefile dans un répertoire de votre choix. Ce répertoire doit être créé par vous même dans votre espace projet (au même niveau que chaque "journée" de traitement - dans notre exemple dans "~data/cible/POUR FUSION")

![Sauver les modifications](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/CONSOLIDATION/Enregistre%20sous%20pour%20fusion.png)

## Passer en mode édition du shapefile "JOUR_2/Diamètre en mm"
Choisir dans le popup menu "Basculer en mode édition", rechercher les heures des captures convenables à conserver. Pour cet exemple, nous ouvrons les Propriétés et définissons une étiquette qui montre l'heure de chaque point.

![Afficher les heures](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/CONSOLIDATION/Afficher%20les%20heures.png)

Sélectionner dans la table d'attributs la séquence des horaires qui conviennent.
![Selection des heures](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/CONSOLIDATION/Selectionner%20les%20heures.png)

Penser à sauver les éléments sélectionnés (les horaires que l'on veut conserver).
![Sauver la sélection](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/CONSOLIDATION/Enregistrer%20sous%20selection%20pour%20fusion.png)

## Fusionner les différents shapefiles modifiés en un seul nommé CONSOLIDATION
Il s'agit d'un traitement standard de QGIS qui additionne les données de **tous les shapefiles d'un répertoire** dans un nouveau shapefile. 

**_Les shapefiles de chaque jour doivent contenir les mêmes attributs, c'est à dire qu'ils ont été créés avec le même paramétrage de l'extension._**

![Fusionner](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/CONSOLIDATION/Menu%20fusionner.png)
Vous avez réaliser et valider toutes vos modifications au jour le jour.

![Choix des répertoires pour la fusion](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/CONSOLIDATION/Choix%20fusion.png)

Penser à cocher le type de shapefile "Point"
Préciser le répertoire "Cible/POUR FUSION" et le nom du shapefile en sortie "Cible/CONSOLIDATION/CONSOLIDE_DEUX_JOURS". Ce répertoire "CONSOLIDATION" doit être créé par vous même dans votre espace projet.
Le shapefile CONSOLIDE_DEUX_JOURS de consolidation globale est créé.

## Préparer un groupe CONSOLIDATION et déposer la donnée consolidée et fusionnée (ouvert dans QGIS) dans ce groupe.
Toujours des actions standards de QGIS, créez un groupe (bouton droit dans la zone de gestion des couches) puis nommez le CONSOLIDATION
![créer un groupe](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/CONSOLIDATION/Ajouter%20groupe.png)

Déposer la donnée consolidée dans ce groupe CONSOLIDATION
![Glissez](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/CONSOLIDATION/Glisser%20votre%20shape.png)

## Activer les traitements Inter puis Intra pour la CONSOLIDATION
Passez dans l'onglet "Parcelles" et avant d'activer "Rafraîchir les données vecteurs", cocher "Uniquement Consolidation". Cette option peut être décochée pour sélectionner de nouveaux les diamètres issus de la filtration initiale. 

![Choisir CONSOLIDATION](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/CONSOLIDATION/Cocher%20option%20consolidation.png)
Choisir le bouton Inter puis Intra.

![Intra](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/CONSOLIDATION/Intra%20sur%20consolidation.png)

## Conclusion
Voici pour exemple, l'organisation finale des données 

![A la fin](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/CONSOLIDATION/Organisation%20repertoire.png)