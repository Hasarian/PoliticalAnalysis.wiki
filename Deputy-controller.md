# [Deputy Controller](https://github.com/Hasarian/PoliticalAnalysis/blob/master/politicalAnalysisAPI/src/main/java/be/demoustiez/politicalAnalysisAPI/controller/DeputyController.java)

Il s'agit d'un controlleur qui renvoie des informations concernant les députés et les groupes du parlement.
Il retourne deux types d'objets : 
* [un DTO "résumé"](https://github.com/Hasarian/PoliticalAnalysis/blob/master/politicalAnalysisAPI/src/main/java/be/demoustiez/politicalAnalysisAPI/controller/dto/DeputyDTO.java) qui ne renvoie que l'identifiant, le nom/prénom et l'url de l'image
* [un DTO "complet"](https://github.com/Hasarian/PoliticalAnalysis/blob/master/politicalAnalysisAPI/src/main/java/be/demoustiez/politicalAnalysisAPI/controller/dto/DeputyFullDTO.java) qui renvoie divers informations en plus. Attention que certaines informations présentes dans le modèle ne sont pas envoyées avec le DTO, soit parce qu'elles n'étaient pas jugées "pertinentes" (le numéro de fax) ou parce que je n'avais pas envie de prendre la responsabilité de les diffuser (addresse exacte/numéro de téléphone)

## all
retourne le [DTO "résumé"](https://github.com/Hasarian/PoliticalAnalysis/blob/master/politicalAnalysisAPI/src/main/java/be/demoustiez/politicalAnalysisAPI/controller/dto/DeputyDTO.java) . Ne prend pas d'argument particulier

url : "{domaine}/deputies/all"

## single deputy
retourne le [DTO "complet"](https://github.com/Hasarian/PoliticalAnalysis/blob/master/politicalAnalysisAPI/src/main/java/be/demoustiez/politicalAnalysisAPI/controller/dto/DeputyFullDTO.java). 

url : "{domaine}/deputies/{id}", où "{id} est le numéro d'un député en particulier. Cet identifiant est attribué par le service informatique du parlement wallon. (le moyen le plus simple de l'obtenir est encore de faire une recherche)
exemple : truc.com/deputies/2

si le numéro du député n'est pas attribué, une erreur 404 est renvoyée avec un json simple: 
```json
{"message":"deputy was not found"}
```

## group composition
retourne une liste de [DTO "complet"](https://github.com/Hasarian/PoliticalAnalysis/blob/master/politicalAnalysisAPI/src/main/java/be/demoustiez/politicalAnalysisAPI/controller/dto/DeputyFullDTO.java). Il va renvoyer tous les députés affiliés au même groupe.

url : "{domaine}/deputies/group/{name}", où "{name}" est le nom du groupe. Le nom n'est pas sensible à la casse (vous pouvez utiliser "ps", "Ps","PS ou "pS" pour avoir le même résultat).
exemple : truc.com/deputies/group/CDH

si le groupe n'existe pas, une erreur 404 est renvoyée avec un json simple: 
```json
{"message":"group name was not found"}
```

## groups composition
retourne une liste qui se présente sous cette forme : 
![json returned by the controller. Find it in documentation/images](https://github.com/Hasarian/PoliticalAnalysis/blob/master/Documentation/images/groupsCompositionRetour.png)

url : "{domaine}/deputies/groupsComposition"

## recherche
Il existe plein de manières de chercher un député, mais je n'ai gardé que la recherche par nom. Elle retourne une liste de [DTO "résumé"](https://github.com/Hasarian/PoliticalAnalysis/blob/master/politicalAnalysisAPI/src/main/java/be/demoustiez/politicalAnalysisAPI/controller/dto/DeputyDTO.java). Il est possible que d'autres options de recherche arrivent par la suite. 

url : "{domaine}/deputies/search?[lastNameTerm][&firstNameTerm]". Aucun des arguments n'est obligatoire. Ne pas mettre d'argument résulte au renvoi de la liste de tous les députés. La recherche n'est pas sensible à la casse, et se contente de rechercher si le terme utilisé est présent dans le nom. Ainsi, rechercher "a" pour le prénom résultera sur une liste de tous les députés qui ont un "a" dans leur prénom, peut importe la place. 

exemples : 
* truc.com/deputies/search - renvoie tous les députés
* truc.com/deputies/search?firstNameTerm=a - renvoie tous les députés qui ont un "a" dans leur prénom
* truc.com/deputies/search?lastNameTerm=a - renvoie tous les députés qui ont un "a" dans leur nom de famille
* truc.com/deputies.search?firstNameTerm=a&lastNameTerm=a - renvoie tous les députés qui ont un "a" dans leur prénom _**et**_ un "a" dans leur nom de famille