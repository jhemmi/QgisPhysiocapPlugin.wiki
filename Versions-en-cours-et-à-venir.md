Dans les "issues" ces versions sont détaillées. Vous pouvez envoyer vos questions ou propositions dans gitHub.
 
La **Version 1.0** est la version initiale : testé et distribuable. Elle permet de sauvegarder les paramètres utilisateurs. La gestion des cas erreurs est précise.

Pour la **Version 1.1** (fin octobre), voici les évolutions majeures : 
* Création et affichage dans le plugin des histogrammes de sarment, diamètre brut et filtré.
* Affichage du fichier de synthèse dans le plugin
* Onglet de paramétrage unique

Pour la **Version 1.1.5** (début novembre), voici les évolutions majeures :
- Recherche des MIDs dans l'ensemble de l'arborescence des données.
- Apparition dans la synthèse d'une liste détaillée des MIDs, avec la date début et l'heure de fin, le nombre de mesures brutes et la vitesse moyenne (afin d'identifier plus facilement des MID en doublons)
- Possibilité de créer des shapefiles en GPS plutôt qu'en L93.
- Dans le panneaux des couches, les shapefiles ​d'une itération sont regroupés ​dans un groupe portant le no​m​ de l'analyse Physiocap
- Cépage et mode de taille peut prendre la valeur "Inconnu"

Pour la **Version 1.2.0 puis 1.2.2** (mi novembre), voici l'évolution majeure :
- Comparaison Inter parcellaire : extractions à partir d'un contour de parcelles des valeurs moyennes : sarment/m2, diamètre et biomasse. On extrait aussi les points de mesures contenus dans chaque parcelle.

Pour la **Version 1.2.3**, une couche "moyennes d'une seule parcelle" n'est plus affiché.
Modification de forme pour la livraison du plugins dans le dépot standard Qgis.

Pour la **Version 1.3.0 INTRA **, intégration du calcul Intra parcellaire. 
- Apparition d'un répertoire "raster" dans l'ardre d'un projet Physiocap
- Affichage des vignettes Intra Parcellaire dans le panneaux des couches dans un sous groupe vignette

Points mineurs : 
- La couche Vitesse n'est plus affichée lors du traitement initial.
- Choix optionnel dans inter de l'affichage des points d'une seule parcelle vignettes

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Évolutions prévues pour la **Version 1.5** (fin décembre 2015)
* Composeur de compte rendu pour l'inter et l'intra parcellaire.
* Carte de zones intra parcellaire. Il s'agit d’intégrer dans le plugin le processing Physiocap développé par le CIVC.

Évolutions non planifiées
* Liste paramétrable de cépage et des modes de conduites