Welcome to the Papart-examples wiki!

Hardware
- Camera => See through
- Camera + Depth Camera => See through + touch
- Camera + Projector => Spatial Augmented Reality SAR, Mapping (PaperScreen)
- Camera + DepthCamera + Projector (Papart Hardware) => Grand écran tactile, Mapping interactif

Ecran : 2D
VideoProj : 3D

Fonctionnalités

- Camera :
 - tracking (3D) grâce à des marqueurs ou des formes naturelles
 - extraction de zone : animation et détection de couleurs

- DepthCamera : 
 - plan de la table (donne la hauteur d'un objet)
 - Touch2D (donne la liste de pointeurs 2D d'objets sur la table)

Ce qu'on connait sur les objets Pointeur :
- Position vue par la DepthCam (en mm)
- Nuage de points vus par la DepthCam (en mm)
- Position dans le repère écran de la table (normalisé)
- Position dans la feuille de papier (en mm)
- Changement de repère : 
 - DepthCamera <=> VidéoProj (plein écran, déformé par la projection)
 - DepthCamera <=> Feuille de papier (limité au repère de la feuille, normalisé, déformation de la projection corrigée)
 - DepthCamera <=> Ecran
- Position précédente
- Identifiant
- Objet
