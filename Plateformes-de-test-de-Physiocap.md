La méthode des tests mais tout d'abord les plateformes de tests : 
Toutes les installations Qgis sont en natif. Une version installée par OSGeo 2.12 a été testée, mais n'est pas 
décrite dans les plateformes de tests.

### Liste des systèmes d'exploitation de tests du projet
    QGIS_________________Processing__SAGA____GDAL_____Postgres__Test Code_____Test Vx Plugin
* Windows 8 (64 bits)    
    2.12-Lyon (64 bits)__2.10.99                  2.1.2    1.11.3   -             -    jhemi.eu   
    2.10-Wien (64 bits)                  -        -        -             -             jhemi.eu   
* Windows 7 (32 bits)
    2.6.1 (Brighton) 32 bits____________________________________jhemmi.eu_____1.x, 1.2.x
* Fedora 20 (Heisenbug)   
    2.8.1 (Wien)_____________________ 2.0.8__1.10.1__9.3.6______jhemmi.eu_____1.2.x 1.3.x
    2.6 (Brighton)______________________________________________jhemmi.eu_____1.x, 1.2.x STOP
* Fedora 23 - 64 bits     
    2.10.1(Pisa)________2.10.99__ ____2.2.2__2.0.1___-__________jhemmi.eu_____1.3.0
* Ubuntu  14.04. LTS (Trusty) - 64 bits    
    2.8 (Wien)                           2.0.8    1.10.1   -             jhemmi.eu     jhemmi.eu

Vous voulez proposer une machine de test : jean@jhemmi.eu

### Jeux de test du code
make test lève les problèmes de codages et ouvre les chemin OK et close.
Todo : environnement pour faire un Inter et Intra automatiquement