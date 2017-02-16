Voici la description de la notion de consolidation de plusieurs shapefiles dans l'**extension Physiocap pour QGIS**. 
Il s'agit de permettre : s
* des modifications de points dans les shapefiles "Diamètre mm" (shapefile de données filtrées sans vitese nulle)
* d'enregistrer ces modifications par le menu "Sauvegarder sous"
* de les fusionner en un shapefile de consolidation global
* de réaliser des traitements Inter et Intra parcellaires sur cette nouvelle donnée consolidée et fusionnée.

Les modifications peuvent être par exemple : 
* des déplacements de points en cas de capture GPS médiocre (cas de rangs proches qui se superposent) 
* des remplacements de points lors d'une nouvelle capture (la précédente s'étant avérer fausse ou insuffisante)

> > > à la différence de l'extension Physiocap, ce module de Consolidation suppose des utilisateurs qui maîtrisent leurs actions sous QGIS.

A la fin de la procédure, l'organisation des répertoires pourra être la suivante
![shapefiles](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/CONSOLIDATION/Repertoire%20final.png) 

> > > Il est plus simple de mettre chaque modification dans un seul et même repertoire en vue de la fusion.
> > > Le seule contrainte pour retrouver ses données dans le mode Consolidation est que **le shapefile de fusion soit ouvert dans le projet QGIS et déposé dans un groupe CONSOLIDATION**.

L'utilisation de l'extension est globalement inchangée ; l'utilisateur doit savoir réaliser des opérations QGIS Standard (éditer un shapefile, sauver le shapefile modifié dans un répertoire spécifique, fusionner des shapefile créer un groupe, déposer un shapefile dans un groupe)

## Filtrer les données pour le jour3
Après avoir traité et modifié vos données du "jour2", voici comment traiter les données du jour3
![Même usage pour filtrer vos données](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/version_1_5/Travail%20sur%20le%20donn%C3%A9es%20du%20troisieme%20jour.png)
Rien n'a changé

## Passer en mode édition du shapefile "jour3/Diamètre en mm"
Choisir dans le popup menu "Basculer en mode édition", puis utiliser les options de sélection (par exemple "Sélection des entités avec un polygone"). Dans le menu Editer, choisir "Déplacer l'entité" pour modifier la position des points sélectionnés ou "Supprimer les entités sélectionnées".

**_De nombreuses autres possibilités (par exemple Ouvrir la table d'attributs pour retrouver une période de temps et la sélectionner pour le déplacer ou la détruire) sont offertes par QGIS_**.

A la fin de vos modifications, vous devez sauver votre travail. Vous allez déposer dans un nouveau shapefile dans un répertoire de votre choix. Ce répertoire doit être créé par vous même dans votre espace projet (au même niveau que chaque "journée" de traitement - dans notre exemple dans ~data/exemple)
![Sauver les modifications](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/version_1_5/Editer%20pour%20modifier%20Diametre%20du%20jour%203%20et%20enregistrer%20sous%20la%20selection.png)

## Fusionner les différents shapefiles modifiés en un seul nommé CONSOLIDATION
Il s'agit d'un traitement standard de QGIS qui additionne les données de tous les shapefile d'un répertoire dans un nouveau shapefile. 

**_Les shapefile de chaque jour doivent contenir les mêmes attributs, c'est à dire qu'ils ont été créé avec le même paramétrage de l'extension._**

![Fusionner](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/version_1_5/Menu%20Fussionner%20les%20shapefiles.png)
Vous avez réaliser et valider toutes vos modifications au jour le jour.
Préciser le répertoire "Consolidation chaque jour" et le nom du shapefile en sortie "Consolidation/CONSOLIDATION". Ce répertoire "Consolidation" doit être créé par vous même dans votre espace projet.

Penser à cocher le type de shapefile "Point"
![Choix des répertoires pour la fusion](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/version_1_5/Choix%20des%20repertoires.png)
Le shapefile CONSOLIDATION de consolidation globale est créé.

## Préparer un groupe CONSOLIDATION et déposer la donnée consolidée et fusionnée (ouvert dans QGIS) dans ce groupe.
Toujours des actions standard de QGIS, créez un groupe CONSOLIDATION (bouton droit dans la zone de gestion des couches)
![créer un groupe](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/version_1_5/Ajouter%20un%20groupe%20et%20nommer%20consolidation.png)

Déposer la donnée consolidée dans ce groupe CONSOLIDATION
![Glissez](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/version_1_5/Glissez%20votre%20shape%20CONSOLIDATION%20dans%20le%20%20groupe%20Consolidation.png)

## Activer les traitements Inter puis Intra pour la CONSOLIDATION
Passez dans l'onglet "Parcelles" et avant d'activer "Rafraîchir les données vecteurs", cocher "Uniquement Consolidation". Cette option peut être décochée pour sélectionner de nouveaux les diamètres issus de la filtration. 

![Choisir CONSOLIDATION](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/version_1_5/Coher%20%22option%20consolidation%22%20et%20Choisir%20CONSOLIDATION.png)
Choisir le bouton Inter puis Intra.

![Intra](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/version_1_5/Intra%20d%C3%A9roule%20aussi%20sur%20la%20consolidation.png)

## Conclusion
Voici pour exemple une organisation finale des données 
![A la fin](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/help/version_1_5/Organisation%20des%20donn%C3%A9es.png)

***

***
