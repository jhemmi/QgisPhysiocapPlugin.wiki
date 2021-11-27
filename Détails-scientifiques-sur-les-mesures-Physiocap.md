Dans le monde de la viticulture de précision, les métriques sont le plus souvent indirectes car elles nécessitent une traduction. Aussi, les mesures directes de Physiocap sont d'une rigueur rare en viticulture de précision. Le CIVC a défini trois entités qui décrivent les mesures Physiocap : nombre de sarments, diamètre et biomasse.

Ces noms et entités sont-ils entièrement rigoureux et scientifiques ? Correspondent-elles à des entités mesurées sur la vigne ? Quelles sont les unités de ces mesures ? Comment se nomment-t-elles dans les attributs accessibles dans l'extension Physiocap ? 

* Nombre de sarments au mètre linéaire nommé **NBSARM** est une terminologie rigoureusement juste puisque le capteur comptabilise le nombre de sarments et le logiciel Physiocap divise le résultat obtenu par la distance parcourue. C'est le nombre de sarments vu au mètre par le capteur.
Avec les informations d'écartements, le nombre de sarments devient **NBSARMM2**, exprimé en nombre de sarments par m² (division par la distance interrang) ou en nombre de sarments par cep **NBSARCEP** (multiplication de NBSARM par la distance intercep). La rigueur est tout à fait correcte. Espérons que les mesures d'écartements le soient autant.
* Section moyenne en mm nommée **DIAM** est une mesure optique de la section qui peut être considérée comme juste, l'outil propose à l'utilisateur de filtrer les sections aberrantes. Formellement, il s'agit d'une mesure de section et non d'un diamètre. Il a été jugé plus clair de parler de diamètre car l'approximation est faible (la majorité des sarments mesurés sont plutôt verticaux), mais surtout le terme diamètre est compréhensible par tous les utilisateurs. C'est un métrique légèrement discutable mais fort clair !
Dans le cas de sarments couchés, il peut devenir un abus de langage. 
* L'indice de Biomasse est une entité qui demande une vraie discussion. Tout d'abord précisons que la biomasse est un terme généraliste qui n'est ni parfaitement défini ni parfaitement mesuré :  
 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Wikipédia [1] ou le Larousse distinguent une définition écologique "La biomasse est 
le terme qui, en écologie, désigne la masse totale d'organismes vivants dans un
biotope déterminé à un moment donné". Mais c'est dans le domaine de l'énergie 
renouvelable que le terme est le plus utilisé "fraction biodégradable des produits, 
déchets et résidus provenant de l'agriculture" [2]
L'étymologie donnerait bio, issu du Grec Ancien "βίος", se prononçant "bios" 
et signifiant "vie" [3]
La "biomasse" signifiant alors "la masse totale d'êtres vivants présents sur Terre".

Dans le monde viticole, on trouve fréquemment la biomasse pour décrire 
les populations microbiennes. Dans un article sur la réduction de dose [4] 
la biomasse est proposée comme futur indicateur de l'expression végétative 
à traiter.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Sans information sur les écartements et la densité des bois, Physiocap exprime la Biomasse de la vigne mesurée en mm²/m linéaire nommée **BIOM**, il s'agit des surfaces des disques de sarment ramenées au mètre (somme des sections au mètre linéaire).

Avec l'indication de l'écartement entre rang, la biomasse calculée devient un indicateur de surface de bois en mm²/m² nommé **BIOMM2**. Une mesure un rang sur deux ou d'au moins 2000 points par hectare semble être le minimum pour que ce métrique soit représentatif.

Les notions de hauteur de feuillage et de densité moyenne des sarments permettent de définir une biomasse en g par m² nommée **BIOMGM2** (=BIOM x densité x hauteur de feuillage) qui intéresserait une entreprise de récupération de bois de taille et qui s'approche de la biomasse en terme "énergie" produite par la vigne dans son expression végétale. 
_Souhaitons qu'une corrélation **BIOMGM2 et surface foliaire** soit un jour étudiée et publiée._

La notion  d'intercep permet de revenir à la biomasse par pieds en multipliant biom par H, D et Intercep. Ce métrique se nomme **BIOMGCEP**. Il est exprimé en g par cep.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
La densité des bois n'a jamais été utilisée dans la méthodologie de pesés des bois 
de taille. Variant de 0,8 à 1,2 [6] selon la climatologie récente, il est difficile
d'en connaître la vraie valeur. 
Suite à des mesures de densité, le CIVC a défini pour les bois de la région 
Champagne une moyenne de 0,90. Ce travail est à réaliser par région et cépage 
avant d'extrapoler les surfaces de bois en masse.
C'est bien ce métrique de densité indépendant de Physiocap lui-même qui est le 
principal biais de la mesure Biomasse. 
Notre conseil est de modifier la densité proposée par Physiocap uniquement 
si vous avez réalisé vous-même vos propres mesures.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

En conclusion, n'est-il pas rigoureux de rendre aux concepteurs de ces entités **Biomasse** 
un coup de chapeau ? L’innovation réside dans le moyen de mesure, mais **l'expression végétative**
est dorénavant mesurable et tout bien pesé, en un terme fort clair pour l'utilisateur. 
Souhaitons que tous les métriques de la planète soient au moins aussi rigoureux... et 
aussi ouvertement décrits.

Sources : 

[1] [Wikipédia Biomasse écologie](https://fr.wikipedia.org/wiki/Biomasse_(%C3%A9cologie))

[2] [Wikipédia Biomasse énergie](https://fr.wikipedia.org/wiki/Biomasse_(%C3%A9nergie))

[3] [Blog biomasse](http://pierre.parrillo.over-blog.fr/article-petite-definition-de-la-biomasse-43136349.html)

[4] [Article IFV page 20 ](http://www.vignevin-sudouest.com/publications/itv-colloque/documents/COLLOQUE_reduction-maitrisee-doses-produits-phytosanitaires.pdf)

[5]  [Sources extension Physiocap](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/Physiocap_CIVC.py)

[6] [Article Matevi](https://www.matevi-france.com/uploads/tx_matevibase/Physiocap_outil_de_mesure_de_la_biomasse_des_bois_de_vigne-IFV_Matevi_2016.pdf)