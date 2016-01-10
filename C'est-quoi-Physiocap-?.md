### L'essentiel
Physiocap est un capteur laser qui géolocalise des mesures de diamètres et du nombre de sarments d'une vigne. Ces mesures permettent de comparer des potentiels parcellaires entre eux, mais aussi de cartographier la vigueur et l'expression végétative de la vigne. Les actions impactées par ces analyses concernent la taille de la vigne, la fertilisation, les conduites sous le rang ou inter rang et votre affectation parcellaire. 

Le concept a été défini par le CIVC et publié sous licence Common Creative CC-BY-NC-SA. 
Physiocap est breveté en 2013 par le CIVC.

**L'extension (plugin) Physiocap pour Qgis n'intéresse que le métier "Agronomie de la vigne". Pas contre, sa diffusion en temps que logiciel libre autorise à tous l'accés à ce savoir.**

Dans l'objectif de "Valoriser vos données", jhemmi.eu a pour axe stratégique la diffusion de cette technologie afin que tous accèdent librement au traitement de ses données géographiques. L'utilisation de QGIS autant que de l'extension Physiocap fait partie du projet que le CIVC a initié.

### Les atouts de la mesure Physiocap
Le capteur est embarqué sur m'importe quel engin agricole. La mesure est rapide, fidèle car directe est la plus précise aujourd'hui pour évaluer l'équilibre des vos vignes.

**Première mesure de la physiologie de la vigne, Physiocap par sa proximité et sa précision optique est répetable. La mesure est compréhensible par n'importe quel acteur au vignoble.** 

Les mesures annuelles permettront de valider l'adéquation du conseil et l'évolutioin de votre vignoble vers votre projet.

### Quelques détails sur le capteur
Le capteur laser est embarqué sur un portique. Il se compose de deux cellules (émettrice et réceptrice) qui traitent le rayon laser et réalise une mesure du diamètre des sarments. Il s'agit de mesures directes de la fréquence et du diamètre des sarments : indicateurs fidèles de l'expression végétative et de la vigueur de la vigne.
Chaque seconde, un GPS capture la position de chaque lot de mesures.
Les différents fichiers bruts (MID de 15 minutes de capture) sont récupérés sur une clé USB.

Le capteur peut fonctionner avec d'autres outils, par exemple lors du pré-taillage automnal.

Le capteur a été industrialisé par Ereca et s'appuie sur son robuste boitier Tiny.

### Quelques détails sur l'extension Physiocap dans sa version 1.3.1
L'extension Physiocap est dédié au métier "Agronomie de la vigne".

Elle permet de faire l'analyse des données brutes sous Qgis. Les paramètres précisent les seuils du filtre de données. Les résultats de chaque itération de calcul sont présentés sous forme de shapefiles thématisées. Une synthèse et des histogrammes permettent de valider la traitement des données brutes.

A partir de votre contour de parcelles de vigne, des **moyennes inter parcellaires** sont calculées et présentées sous Qgis. Ces extractions de moyennes et de points à la parcelle permettent comprendre les grandes différences entre parcelles.
Une interpolation des points de chaque parcelle dans une image **intra parcellaire** permet de détailler les différences à l'intérieur de la parcelle.
Ces différents résultats (inter ou intra) permettent de de réaliser une interprétation agronomique. Selon la problématique envisagée, nous conseillons l'appui d'un agronome ou d'un technicien vigne averti.

Le [manuel d'utilisation](https://github.com/jhemmi/QgisPhysiocapPlugin/wiki/QGIS-Physiocap-Plugin-usage-&-installation) détaille par l'exemple et des copies d'écran la simplicité d'utilisation.

### A venir
Un composeur d'impression sera inclus dans le plugin.