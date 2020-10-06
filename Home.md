# Projet de test "KinectObject" : 

## Sommaire

- [Introduction](https://github.com/divtec-cejef/2020-PO-KinectObject/wiki/Home/#introduction)
- [Description de l'objectif à atteindre](https://github.com/divtec-cejef/2020-PO-KinectObject/wiki/Home/#description-de-lobjectif-%C3%A0-atteindre)
- [Tâches effectuées sur Unity](https://github.com/divtec-cejef/2020-PO-KinectObject/wiki/Home/#t%C3%A2ches-effectu%C3%A9es-sur-unity)
- [Sources](/#sources)

### Introduction

Une fois notre projet des Portes Ouvertes 2020 terminé, nous avons eu pour tâche de réaliser un projet de test utilisant la caméra Kinect. Point central d'un autre projet des Portes Ouvertes : le "BitRunner".

### Description de l'objectif à atteindre

Pouvoir lancer un programme qui utilise la caméra Kinect pour détecter le squelette de l'utilisateur en face de la caméra. Puis faire apparaître des boules à la place de ses mains et sa tête.

### Procédure

#### _Installation d'Unity_

La version d'Unity à installer est la 2020.1.4f1, trouvable dans la section Archive du site d'Unity [ici](https://unity3d.com/fr/get-unity/download/archive). Une fois installé, il suffit de créer un projet, puis de spécifier la version qui vient d'être installée. Ensuite, l'éditeur va se lancera.

#### _Installation de la Kinect V2_

Pour connecter la Kinect V2 à un PC, il a fallu acheter un adaptateur qui est nécessaire pour l’utilisation sur PC. Il permet de compenser l'alimentation insuffisante en électricité du port USB 3.0 mais aussi de détecter le port Xbox One comme un port USB 3.0. La Kinect V2 sera posée à environ 72cm du sol.

<p align="center">
  <img src="https://m.media-amazon.com/images/I/31jjH9UDQ4L.jpg" alt="Alimentation de la caméra">
</p>


### Tâches effectuées sur Unity

Créer un nouveau projet :
1. Télécharger les packages KinectForWindows_UnityPro_2.0.1410.
2. Décompresser les fichiers
3. Importer _Kinect.2.0.1410.19000 unity package_
4. Glisser les répertoire _GreenScreen_ et _KinectView_ dans l'_assets_ de projet en unity.
5. Dans Unity créer un nouveau _gameObject_ .
6. Dans l'inspector de ce gameObject, aller au "Add component" et ajouter le script"BodySource Manager.cs".
7. Créer un nouveau gameObject et y attacher le scripts _DetectJoints.cs_ .
8. Glisser l’objet qui vous avez créé dans _Body Src Manager_.
9. Choisissez l’élément qui correspond aux parti de corps depuis la liste déroulante de Tracked Joint.

### Sources

- Documentation PDF du BitRunner
- StackOverFlow

