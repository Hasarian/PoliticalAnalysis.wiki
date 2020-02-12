# API parlement wallon (appels)

Cette page sert à recenser les points d'accès de l'API du parlement wallon. 

## URL de base

### http://www.parlement-wallonie.be/opendata/...?f=json

## Liste des députés

### /composition_dep_od.php

#### paramètres facultatifs : 
* pa = nom du groupe (trouvable dans les informations sur les députés, il s'agit de l'abréviation du parti (ps/mr/...), ne fait pas de différence maj/minuscule )
* circ = nom de la circonscription ([liste](https://github.com/Hasarian/PoliticalAnalysis/wiki/API-parlemant-wallon-(constantes)))

## Liste des commissions

### /commissions_od.php

#### pas de paramètres

## Liste des législatures

### /legislatures_od.php

#### pas de paramètres

## Liste des sessions parlementaires 

### /sessions_od.php

#### pas de paramètres

## Publications 

### /publications_od.php

#### paramètres obligatoires
* idleg = identifiant de la législature (appel API)

#### paramètres facultatifs
* idses = identifiant de la session parlementaire (appel API)
* annee
* mois
* type = type de document ([liste](https://github.com/Hasarian/PoliticalAnalysis/wiki/API-parlemant-wallon-(constantes)) )
* num = numéro de publication (appel API)
* date (JJ/MM/AAAA)
* idcom = identifiant de la commission (appel API)

## Agenda

### /agenda_od.php?cal=recherche

#### paramètres obligatoires

* idleg = identifiant de la législature (appel API)

#### paramètres facultatifs 

* idses = identifiant de la session (appel API)
* annee 
* mois
* type = type de document ([liste](https://github.com/Hasarian/PoliticalAnalysis/wiki/API-parlemant-wallon-(constantes)))
* idag = identifiant de l'événement 
* date (JJ/MM/AAAA) 
* idcom = identifiant de la commission (appel api)

## Composition des commissions

### /composition_com_od.php

#### paramètres obligatoires : 
* id = identifiant de la commission (appel api)