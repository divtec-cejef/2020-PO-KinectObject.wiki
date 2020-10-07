# Projet KinectObject (helloworld Kinect) : 

## Sommaire

- [Introduction](#introduction)
- [Description ](#description-de-lobjectif-%C3%A0-atteindre)
- [Pré-requis](#pr%C3%A9-requis)
- [Sources](#sources)

### Introduction

Une fois notre projet des Portes Ouvertes 2020 terminé, nous avons eu pour tâche de réaliser un projet de test utilisant la caméra Kinect. Point central d'un autre projet des Portes Ouvertes : le "BitRunner".

### Description de l'objectif à atteindre

Pouvoir lancer un programme qui utilise la caméra Kinect pour détecter le squelette de l'utilisateur en face de la caméra. Puis faire apparaître des boules à la place de ses mains et sa tête.

### Pré-requis

#### Installation d'Unity

La version d'Unity à installer est la 2020.1.4f1, trouvable dans la section Archive du site d'Unity [ici](https://unity3d.com/fr/get-unity/download/archive). Visual Studio 2019 devrait s'installer avec, mais il n'est pas nécessaire pour ce helloworld.


#### Installation package Kinect Unity

Pour pouvoir faire fonctionner la Kinect avec Unity, il faut utiliser le package *Kinect.2.0.1410.19000.unitypackage* fourni par Windows, vous pouvez le télécharger [ici](https://go.microsoft.com/fwlink/p/?LinkId=513177).


#### Installation de la Kinect v2

Pour connecter la Kinect v2 à un PC, il a fallu acheter un adaptateur qui est nécessaire pour l’utilisation sur PC. Il permet de compenser l'alimentation insuffisante en électricité du port USB 3.0 mais aussi de détecter le port Xbox One comme un port USB 3.0. La Kinect V2 sera posée à environ 72cm du sol.

<p align="center">
  <img src="https://m.media-amazon.com/images/I/31jjH9UDQ4L.jpg" alt="Alimentation de la caméra">
</p>


### Procédure
Procédure pour mettre en place le projet Unity (vous ne devez pas avoir de projet Unity déjà ouvert) :

1. Créer un nouveau projet 3D Unity
2. Décompresser les fichiers du package Unity (téléchargé [précédement](#Installation-package-Kinect-Unity)).
	1. Exécutez le fichier "Kinect.2.0.1410.19000.unitypackage".
	2. Choississez d'importez tous les packages.
	3. Copier les dossiers *GreenScreen* & *KinectView* dans le dossier *Assets* du projet (en les glissant).
3. Retournez dans Unity.
4. Créer un *GameObject*, et renommez le *BodySourceManager*.
5. Ajoutez le script *BodySourceManager* au nouvel objet (Onglet Inspector > Add Component).
6. Importer le script *DetectJoints.cs* (vous pouvez le trouver ici [/_docs/DetectJoints.cs](/_docs/DetectJoints.cs)).
7. Créer un nouvel objet 3D Cube.
8. Assigner le script *DetectJoint.cs* au cube.
	1. Pour option *Body src manager* : choisir le gameObject *BodySourceManager*.
	2. Pour l'option *tracked joint* : choisir *neck*, puis *Hand Right*, et *Hand Left*.
9. Refaire le point 8. 3 fois pour les mains et la tête (changer le paramètre *Tracked Joint* en fonction).


### Sources

- Documentation PDF du BitRunner
- StackOverFlow

<p align="center">[Haut de la page](https://github.com/divtec-cejef/2020-PO-KinectObject/wiki/Home/_edit#sommaire)</p>

