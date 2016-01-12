De fait, les mesures directes de Physiocap sont d'une rigueur peu connue dans le monde de la viticulture de précision. 
Le CIVC a défini trois entités qui décrivent les mesures Physiocap : nombre de sarments, diamètre et biomasse.
Ces noms et entités sont-ils entièrement rigoureux et scientifiques ?

Quelles sont les unités de ces mesures ? 

Comment se nomment-t-elles dans les attributs accessibles dans l'extension Physiocap ? 

* Nombre de sarments au m nommé **NBSARM** est une terminologie rigoureusement juste puisque le capteur comptabilise ses mesures et le logiciel Physiocap les divise par une vitesse d'avancement. C'est le nombre de sarments vu au mètre par le capteur.
Avec les informations d'écartements, le nombre de sarments devient **NBSARMM2**, exprimé nombre de sarments par m2 (division par l'interrang) ou en nombre de sarments par cep **NBSARCEP** (multiplication par l'intercep). La rigueur est tout a fait correcte. Espérons que les mesures d'écartements le soient autant.
* Section moyenne en mm nommée **DIAM** est une mesure optique de la section qui peut être considérée comme juste, l'outil propose à l'utilisateur de filtrer les sections aberrantes. Formellement, il s'agit d'une mesure de section et non d'un diamètre. Il a été jugé plus clair de parler de diamètre car l'approximation est faible (la majorité des sarments mesurés sont plutôt verticaux), mais surtout le terme diamètre est excessivement clair pour tous les utilisateurs. C'est un métrique légèrement discutable mais le plus clair !
* Biomasse est une entité qui demande une vraie discussion. Tout d'abord précisons que la biomasse est un terme généraliste qui n'est ni parfaitement défini ni parfaitement mesuré :  
 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Wikipédia(*) ou le Larousse distinguent une définition écologique "La biomasse est le terme qui, 
en écologie, désigne la masse totale d'organismes vivants dans un biotope déterminé 
à un moment donné". Mais c'est dans le domaine de l'énergie (renouvelable) 
que le terme est le plus utilisé "fraction biodégradable des produits, 
déchets et résidus provenant de l'agriculture" (**)
L'étymologie donnerait bio, issu du Grec Ancien "βίος", se prononçant "bios" 
et signifiant "vie" (***)
La "biomasse" signifiant alors "la masse totale d'êtres vivants présents sur Terre.

Dans le monde viti vinicole, on trouve fréquemment la biomasse pour décrire 
les populations microbiennes. Dans un article sur la réduction de dose (****) 
la biomasse est proposée comme futur indicateur de l'expression végétative à traiter.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Sans information sur les écartements et la densité des bois, Physiocap exprime la Biomasse de la vigne mesurée en mm²/m linéaire nommée **BIOM**, il s'agit des surfaces des disques de sarment ramenées au mètre (section permet PI*R2 puis multiplication du nombre de sarments au mètre).

Avec l'indication de l'écartement entre rang, la biomasse calculée devient un indicateur de surface de bois en mm²/m² nommé **BIOMM2**. Le nombre de sarments au mètre est extrapolé comme étant identique sur chaque rang ce qui n'est vrai que si l'on a mesuré suffisamment de rangs. Un rang sur deux ou 2000 points par hectare est le minimum.

Les notions de hauteur de feuillage mais surtout de densité moyenne des sarments permettent de définir une biomasse en g par m2 nommée **BIOMGM2** (=BIOM par densité et par hauteur) qui intéresserait une entreprise de récupération de bois de taille et qui s'approche de la biomasse en terme "énergie" produite par la vigne dans son expression végétale. 
_Souhaitons qu'une corrélation **BIOMGM2 et surface foliaire** soit un jour étudiée et publiée._

_N'imaginons pas qu'une prédiction de rendement pour N+1 ne soit aussi un jour corrélée à ce métrique._

La notion  d'intercep permet de revenir à la biomasse par pieds en multipliant biom par H, D et Intercep. Ce métrique se nomme **BIOMGCEP**. Il est exprimé en g par cep.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
La densité des bois n'a jamais été utilisé dans la méthodologie de mesures des bois 
de taille. Variant de 0,8 à 1,2 selon la climatologie récente, il est difficile 
d'en connaitre la vraie valeur. Le CIVC par mesure de densité a défini pour les 
bois de la région Champagne une moyenne de 0,90. 
C'est bien ce métrique indépendant de Physiocap lui même qui est le principal biais
 de la mesure Biomasse. Notre conseil est de modifier la densité proposée par 
Physiocap uniquement si vous avez réalisé vous même vos propres mesures.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

En conclusion, n'est-il pas rigoureux de rendre aux concepteurs de ces entités **Biomasse** un coup de chapeau, car l'entité est novatrice, exprime une "expression végétative" en un terme fort clair pour l'utilisateur et tout bien pesé, plutôt rigoureux. Souhaitons que tous les métriques de la planète soient au moins aussi rigoureux... et aussi ouvertement décrits.

Sources :
* [Wikipédia](https://fr.wikipedia.org/wiki/Biomasse_(%C3%A9cologie))

** [Wikipédia](https://fr.wikipedia.org/wiki/Biomasse_(%C3%A9nergie))

*** [Blog](http://pierre.parrillo.over-blog.fr/article-petite-definition-de-la-biomasse-43136349.html)

**** [Article IFV page 20 ](http://www.vignevin-sudouest.com/publications/itv-colloque/documents/COLLOQUE_reduction-maitrisee-doses-produits-phytosanitaires.pdf)

*****  [Sources extension Physiocap](https://github.com/jhemmi/QgisPhysiocapPlugin/blob/master/Physiocap_CIVC.py)