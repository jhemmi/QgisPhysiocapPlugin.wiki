### L'essentiel
Physiocap est un capteur qui géolocalise des mesures de diamètre des sarments d'une vigne.
**L'extension (plugin) Physiocap pour Qgis n'intéresse que le métier "Agronomie de la vigne"**. 

Le concept a été défini par le CIVC et industrialisé par Ereca qui s'appuie sur son boitier Tiny.
Physiocap est breveté en 2013 par le CIVC.

### Quelques détails sur le capteur
Le capteur est embarqué sur un portique qui porte deux cellules (émettrice et réceptrice) qui traitent un rayon laser et réalise une mesure du diamètre des sarments. Il s'agit de mesures directes de la fréquence et du diamètre des sarments : indicateurs fidèles de l'expression végétative et de la vigueur de la vigne.
Chaque seconde, un GPS capture la position de chaque lot de mesures.
Les différents fichiers bruts (MID de 15 minutes de capture) sont récupérés sur une clé USB.

Le capteur peut fonctionner avec d'autre outils, par exemple lors du pré-taillage automnal.

Le capteur a été industrialisé par Ereca.

### Quelques détails sur l'extension (plugin)
L'extension Physiocap est dédié au métier "Agronomie de la vigne".

Elle permet de faire l'analyse des données brutes sous Qgis. Les paramètres précisent les seuils du filtre de données. Les résultats de chaque itération de calcul sont présentés sous forme de shapefiles thématisées. Une synthèse et des histogrammes permettent de valider la traitement des données brutes.

A partir de votre contour de parcelles de vigne, des **moyennes inter parcellaires** sont calculées et présentées sous Qgis. Ces extractions de moyennes et de points à la parcelle permettent comprendre les grandes différences entre parcelles.
Une interpolation des points de chaque parcelle dans une image **intra parcellaire** permet de détailler les différences à l'intérieur de la parcelle.
Ces différents résultats (inter ou intra) permettent de de réaliser une interprétation agronomique. Selon la problématique envisagée, nous conseillons l'appui d'un agronome ou d'un technicien vigne averti.

### A venir
Un composeur d'impression sera inclus dans le plugin