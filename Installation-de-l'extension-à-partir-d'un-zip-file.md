
Vous pouvez utiliser cette démarche d'installation, si vous avez une bonne raison de ne pas [installer la version du dépôt standard Qgis](https://github.com/jhemmi/QgisPhysiocapPlugin/wiki/Qgis-Physiocap-Plugin-usage-&-installation).

**Ouvrir le fichier zip** envoyé par jhemmi.eu ou télécharger depuis gitHub.

**Extraire le répertoire contenu** dans "Qgis Physiocap Plugin zip" dans $HOME/.qgis2/python/plugins

Si vous n'avez jamais installé aucune extension sous Qgis, il faut créer le répertoire "plugins".
$HOME est le chemin à vos données utilisateur :
== sous Windows >= 7, il s'agit du chemin C:\Utilisateur\votre_propre_nom_utilisateur , par exemple pour l’utilisateur "toto" le chemin devient C:\Utilisateur\toto.qgis2\python\plugins
== sous Windows < 7, l'exemple devient C:\Documents and Settings\toto.qgis2\python\plugins
== sous Linux, l'exemple devient /home/toto/.qgis2/python/plugins

**Renommer le nouveau répertoire** "QgisPhysiocapPlugin-1.X.X" en "PhysiocapAnalyseur".

**Relancer Qgis**. Dans la barre d'outils, l'icone "Phy" permet de lancer Physiocap Analyseur. Dans le menu Extension, le menu Physiocap permet aussi d’accéder à Physiocap Analyseur.

Si vous n'avez jamais installé aucune extension sous Qgis, ouvrir le menu Extension, puis "Installer/Gérer les extensions" (onglet "Toutes") **retrouver l'extension Physiocap et la cocher** pour la rendre active.
Vérifier que c'est la bien la version du Zip File qui est active.