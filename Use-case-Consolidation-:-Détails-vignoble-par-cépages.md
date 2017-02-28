Voici la description d'un cas d'usage de la Consolidation. Il a résolu une question qui n'était pas facile de traiter avec la version 1.4 de l'extension.

## Problématique 
Mon vignoble est constitué de 2 cépages dont les caractéristiques de vigueur sont clairement différentes. Historiquement, les plantations de C ont tenu compte de ce fait et ont été massivement en 1,10 * 0,90 pour chercher à augmenter la concurrence. Le cépage H est lui sur des écartements traditionnels de 1,50 par 1,20.
Les deux cépages n'ont en moyenne pas les même hauteurs de feuillage, mais sur le cépage H, certaines vignes (30 % de ma surface) a un palissage 20 cm plus bas que les autres 70%.
Du fait des écartements différents, les premières mesures Physiocap ont eu lieu en 2015, tous les 2 rangs pour C et tous les 3 rangs pour H. Mais l'interpolation de données nous est apparu parfois étonnante, nous avons choisi en 2016 de mesurer moins de vignes mais toutes tout les 2 rangs.

Globalement nous avons 35 % du vignoble cartographié par Physiocap dont 15 % avec 2 campagnes de mesures. L'objectif est de traiter en 2017 50 % des vignes avec 2 captures pour 35 à 40 % du vignoble. 

Comment gérer ces différents cas avec le plugin et faire une analyse à la fois rapide et précise de nos données?

## Différencier nos contours en trois cas 
Afin de permettre des traitements précis, les vignes des trois cas sont identifié par le champ Cépage qui est homogénéiser dans la table de tous nos contours. Un champ Hauteur de feuillage est renseigné à 110 cm pour tous les C et à 100 ou 85 pour les vignes H selon une mesure effectué en juillet 2016.
Les trois couches se nomment : CONTOUR_TOUS_C, CONTOUR_H_HAUT (les 105 cm et plus), CONTOUR_H_BAS (les vignes entre 85 et 100 cm). Toutes les autres vignes passent un COUCHE_AUTRES

## Organisation des données sources (MID)
Dans le répertoire DATA_PHY_BRUTES destinés à toutes nos captures Physiocap, nous organisons un répertoire par millésime en ne différenciant pas les cépages, mais chaque journée de captures de données.

## Utilisation de l'extension pour le filtrage des données
Pour éviter les mélanges et les erreurs, nous utilisons trois PC pour les traitements. L'extension conservent sur chacun ses paramètres.
Chaque PC traite l'ensemble des MID en pointant sur le même répertoire dans un disque partagé.
Par contre les 3 couches de contours et surtout les paramètres vignobles sont différents sur chaque PC... plus d'erreur et surtout plus de classement des données MID. L'extension fait le tri grace à notre découpage en fichier de contour différencié.
Depuis la version 1.6.3, nous utilisons le même process de filtrage sur tous nos millésimes. Chaque jour sans capture de données en 2017 sert à traiter les données 2016 ou 2015. Le répertoire Cible est pour nous l'évolution majeur de l'extension en 1.6.3. En effet, chaque machine crée des fichiers par cépages mais nous les rapprochons dans un répertoire partagé : 
DATA_PHY_FILTRES/MILLESIME/CEPAGE/HAUTEUR

## Inter Parcellaire
Ce traitement peut être réalisé plusieurs fois mais il traite les données de tous un millesime/cépage . La fusion des fichiers de points par cépages permet de faire un seul traitement.
Le principe de dépose du fichier fusionner dans un groupe de CONSOLIDATION est utilisé avant chaque traitement INTER.
Nous cherchons à réaliser un traitement INTER du millésimes 2016 ou 2015 au fur et à mesure de la disponibilité machine.  

## Rattrapage des données 2015
Pour permettre des interpolations 2015 comparables, nous avons testé la re-création de données 2015 dans les espaces manquants. Le principe est de combler les trous de 2015 avec la donnée 2016 si elle existe ou 2017 si elle n'existe pas. L'étude est en cours et utilise les possibilités de consolidation de l'extension.

## Comparaison de la qualités des captures 2016 et 2017
Les parcelles capturés en 2016 et 2017 sont comparés puisque notre processus au vignoble s’assure de passer dans les mêmes rangs en inter annuel.
Une chaîne de superposition des parcelles 2016 et 2017 nous permet de vérifier si le signal GPS est "mal" placé dans un des deux millésime. Nous avons observé que souvent le même déplacement de l'ensemble des points permet d'améliorer la superposition des mesures des deux millésimes. Le traitement de shift est réalisé en masse pour les captures GPS d'un même capteur par demi journée.
Ce travail est réalisé dans un projet QGIS spécifique avec des thématiques qui permettent de visualiser efficacement les écarts et les superpositions. Les modifications sont traités par lot dans un repertoire 
DATA_PHY_FILTRES_MODIFIES/MILLESIME/CEPAGE/HAUTEUR
Toutes les données non modifiées sont dupliquées dans cet espace. Chaque modification écrase le fichier initial.
La chaîne INTER est à rejouer.

## Intra Parcellaire
Ce traitement peut être réaliser par cépages en mélangeant les millésimes. Depuis notre travail d'amélioration des données en temps quasi réel, les INTER de chaque millesimes sont superposables. 
Pour cela nous avons utiliser un nommage de projet Physiocap qui identifie le millesime. L'extension crée des fichier de points qui conservent la notion de millesime.

Du fait du temps de traitement plutôt long, nous exécutons ce calcul la nuit.  