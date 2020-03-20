# Modèle

Cette section présentera la première version de la couche modèle utilisée dans l'API.
Vous pourrez trouver le [schéma UML](https://github.com/Hasarian/PoliticalAnalysis/blob/master/Documentation/UML-model/model.pdf) correspondant dans la section documentation.

![_image non chargée_](https://github.com/Hasarian/PoliticalAnalysis/blob/master/Documentation/images/modelV1.png)


## Event

Cette [classe](https://github.com/Hasarian/PoliticalAnalysis/blob/master/politicalAnalysisAPI/src/main/java/be/demoustiez/politicalAnalysisAPI/model/Event.java) sert à stocker les informations relatives aux différents "événements" organisés par le parlement wallon. (exemples : séance plénière, réunion de commission). Entre autres informations, un booléen nous informe si un podcast est disponible ou pas. Un événement peut avoir accès à une commission et à une liste de publications.

## Publication

Cette [classe](https://github.com/Hasarian/PoliticalAnalysis/blob/master/politicalAnalysisAPI/src/main/java/be/demoustiez/politicalAnalysisAPI/model/Publication.java) sert à stocker les informations relatives à une publication. Entre autres informations, elle détient une URL vers la publication concernée. À noter qu'une liste des types de publication est disponible dans ce [wiki](https://github.com/Hasarian/PoliticalAnalysis/wiki/API-parlemant-wallon-(constantes)#types-de-publications). Elle a un accès à une commission, une législature (qui est une référence maître dans l'association) et une session.

## Commission

Cette [classe](https://github.com/Hasarian/PoliticalAnalysis/blob/master/politicalAnalysisAPI/src/main/java/be/demoustiez/politicalAnalysisAPI/model/Commission.java) sert à stocker des informations relative à une commission. Elle a accès à une législature, qui est une référence maître dans l'association. De plus, elle peut fournir des informations sur les députés qui la composent.
* président : une référence vers le.a député.e président.e de la commission
* vice-présidents : une liste de références vers les député.e.s occupant la position de vice-président.e.s de la commission
* effectifs : une liste de références vers les député.e.s effectif.ve.s qui composent la commission
* suppléants : une liste de références vers les député.e.s suppléant.e.s de la commission

À noter qu'un.e député.e ne peut pas se trouver dans plusieurs listes. 

## Legislature et Session

Ces classes ([Législature](https://github.com/Hasarian/PoliticalAnalysis/blob/master/politicalAnalysisAPI/src/main/java/be/demoustiez/politicalAnalysisAPI/model/Legislature.java) et [Session](https://github.com/Hasarian/PoliticalAnalysis/blob/master/politicalAnalysisAPI/src/main/java/be/demoustiez/politicalAnalysisAPI/model/Session.java) ) contiennent toutes deux un identifiant et un nom. La classe "session" n'est reliée qu'à la classe "publication", mais n'a pour l'instant pas de référence vers cette classe (relation à sens unique Publication -> session). La classe "législation" contient en plus de cela deux listes (vers commission et publication), mais n'a pas la maîtrise de leur lien (une publication ou une commission est ajoutée à la liste lorsqu'elle indique qu'elle a une référence vers la législation et en sort lorsqu'elle change cette référence).

## Députés

Cette [classe](https://github.com/Hasarian/PoliticalAnalysis/blob/master/politicalAnalysisAPI/src/main/java/be/demoustiez/politicalAnalysisAPI/model/Deputy.java) contient des informations relatives à un député. Entre autres informations, elle contient plusieurs liens (optionnels, en fonction de si le député à fourni cette information ou non) : 
* une url vers un site internet
* une url vers une page twitter
* une url vers une page facebook
* une adresse mail
* une adresse physique
* un numéro de fax
* un lien vers une photo du député

De plus, cette classe contient deux classes internes : 
* une pour stocker l'adresse physique
* une pour stocker les informations de position par rapport à l'un des trois "bureaux" du parlement

Ces bureaux sont : 
* le bureau
* le bureau étendu
* la conférence de presse