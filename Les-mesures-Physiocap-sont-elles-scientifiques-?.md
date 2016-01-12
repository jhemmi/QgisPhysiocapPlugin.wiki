Petite discussion et précisions sur les mesures Physiocap.

De fait les mesures directes de Physiocap sont du rigueur peu connu dans le monde de la viticuture de précision. 
Le CIVC a défini trois entités qui décrivent les mesures Physiocap : nombre de sarments, diamètre et biomasse.
Ces noms et entités sont-ils entièrement rigoureux et scientifiques ?
Quelles sont les unités de ces mesures ? Comment se nomment-t-elles dans les attributs accessibles par l'extension Physiocap. 

* Nombre de sarments au m nommé "NBSARM" est une terminologie rigoureusement juste puisque le capteur comptabilise ses mesures et le logiciel Physiocap les divise par une vitesse d'avancement. C'est le nombre de sarments vu au mètre par le capteur.
Avec les informations d'écartements, le nombre de sarments devient "NBSARMM2", exprimé nombre de sarments par m2 (division par l'interrang) ou en nombre de sarments par cep "NBSARCEP" (multiplication par l'intercep). La rigueur est tout a fait correcte. Espérons que les mesures d'écartements le soient autant.
* Section moyenne nommée "DIAM" est une mesure optique de la section qui peut être considéré comme juste, l'outil propose à l'utilisateur de filtrer les sections aberrantes. Formellement, il s'agit d'une mesure de section et non d'un diamètre. Il a été jugé plus clair de parler de diamètre car l'approximation est faible (la majorité des sarments mesurés sont verticaux ou presque), mais surtout le terme diamètre est excessivement clair pour tous les utilisateurs. C'est le métrique le plus discutable mais le plus clair !
* Biomasse est une entité qui demande une vraie discussion. Tout d'abord précisons que la biomasse est un terme généraliste qui n'est ni parfaitement défini ni parfaitement mesuré  

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Wikipédia* distingue une définition écologique "La biomasse est le terme qui, 
en écologie, désigne la masse totale d'organismes vivants dans un biotope déterminé 
à un moment donné". Mais c'est dans le domaine de l'énergie (renouvelable) 
que le terme est le plus utilisé "fraction biodégradable des produits, 
déchets et résidus provenant de l'agriculture" (**)
L'étymologie donnerait bio, issu du Grec Ancien "βίος", se prononçant "bios" 
et signifiant "vie" (***)
La "biomasse" signifiant alors "la masse totale d'êtres vivants présents sur Terre.

Dans le monde viti vinicole, on trouve fréquemment la biomasse pour décrire 
les populations microbienne. Dans un article sur la réduction de dose 
(****) la biomasse est proposée comme futur indicateur de l'expression végétative à traiter.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Sans information sur les écartements et la densité des bois, **Physiocap exprime la Biomasse** de la vigne mesurée en mm²/m linéaire, il s'agit donc des surfaces des disque de sarment ramené au mètre (par multiplication du nombre de sarment au mètre).

Avec l'indication de l'écartement entre rang, la biomasse calculée devient un indicateur de surface de bois en mm²/m². Le nombre de sarments au mètre est extrapolé comme étant identique sur chaque rang ce qui n'est vrai que si l'on a mesuré tous les rangs. Néanmoins,  
Biomasse en gramme/m²

En conclusion, n'est-il pas rigoureux de rendre aux concepteurs de cette entité Biomasse un coup de chapeau, car l'entité est novatrice, exprime une "expression végétative" en un terme Biomasse qui est de nouveau fort clair pour l'utilisateur et plutôt rigoureux.

Souhaitons que tous les métriques de la planète soient au moins aussi rigoureux... et aussi ouvertement décrits.
 


Sources :
* [Wikipédia](https://fr.wikipedia.org/wiki/Biomasse_(%C3%A9cologie))
** [Wikipédia](https://fr.wikipedia.org/wiki/Biomasse_(%C3%A9nergie))
*** [Blog](http://pierre.parrillo.over-blog.fr/article-petite-definition-de-la-biomasse-43136349.html)
**** [Article IFV page 20 ](http://www.vignevin-sudouest.com/publications/itv-colloque/documents/COLLOQUE_reduction-maitrisee-doses-produits-phytosanitaires.pdf)