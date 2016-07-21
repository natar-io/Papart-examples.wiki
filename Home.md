#Welcome to the Papart-examples wiki!

#How to install and launch the PapARt hardware? [go here!](https://github.com/potioc/Papart-examples/wiki/PapARt-installation)

#Want to see more examples and possibilities? [go there!](https://github.com/potioc/Papart-examples)

#How-To Guides [here](https://github.com/potioc/Papart-examples/wiki/How-To)
#TODO 
- donner des exemples de hardware, ce que chaque appareil reçoit comme données et quelles sont les infos sortantes
- indiquer ce que sont les PaperScreen et PaperTouchScreen
- indiquer ce qu'on entend par 'Projection 2D, 3D' ou par 'Position 3D'...
- indiquer ce que sont les marqueurs (image)3
- Ecran : 2D VS VideoProj : 3D ?
- expliquer la qualité (pixel/mm, etc.)


#1. Hardware
Check [here](https://github.com/potioc/Papart-examples/wiki/Hardware) to see what applications you can create depending on the physical components you have (camera, projector...).

#2. Fonctionnalités

##A. Camera
 - tracking (3D) grâce à des marqueurs ou des formes naturelles
 - extraction de zone : animation et détection de couleurs

##B. DepthCamera
 - plan de la table (donne la hauteur d'un objet)
 - Touch2D (donne la liste de pointeurs 2D d'objets sur la table)

###Ce qu'on connait sur les objets Pointeur
Ils correspondent à un objet perçu par les caméras (une main, une feuille, une boîte...)
- Position vue par la DepthCam (en mm)
- Nuage de points vus par la DepthCam (en mm)
- Position dans le repère écran de la table (normalisé)
- Position dans la feuille de papier (en mm)
- Position précédente
- Identifiant
- Objet

On peut également procéder à des changements de repère : 
 - DepthCamera <=> VidéoProj (plein écran, déformé par la projection)
 - DepthCamera <=> Feuille de papier (limité au repère de la feuille, normalisé, déformation de la projection corrigée)
 - DepthCamera <=> Ecran

#3. Types de rendus proposés
- See Through (apparaît à l'écran ce qui est filmé + les rajouts de l'appli)
- Ecran Tactile (on projete une image déformée, qui prend tout l'espace disponible : classique)
- Projector (l'affichage est renormalisé et la déformation est corrigée)
- Debug : sans aucune camera, simule le touch + la cam
 - DrawOnPaper : écran 2D, 210mm * 297mm => 420 * 600 pixels (soit 2 mm/pixel)
 - DrawAroundPaper : Mapping

#4. Types de tracking (d'objets trackés)
- marqueurs
- images
- position manuelle des marqueurs (4 marqueurs en postés à des coins déifinissant une taille commune)

#5. Exemples atomiques et détaillés - Démos

Dans chaque type de rendus -> Faire un exemple de rendu manuel. 

