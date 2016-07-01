The following describes what kind of applications you can build depending on the hardware components you have.

- **Camera** => See through application

- **Camera + Depth Camera** => Same as before, but touch and tactile interactions can be used (on a wall, floor, table...)

  go [here](https://github.com/potioc/Papart-examples/wiki/Hardware#a-camera)

- **Camera + Projector** => Applications using SAR (Spatial Augmented Reality) or Mapping (PaperScreen) are built here

  go [there](https://github.com/potioc/Papart-examples/wiki/Hardware#b-camera--depthcamera)

- Camera + DepthCamera + Projector = **Classic Papart Hardware** => Huge tactile screen, interactive mapping, computer human interactions
https://github.com/potioc/Papart-examples/wiki/Hardware#c-projection-2d
  check [here](https://github.com/potioc/Papart-examples/wiki/Hardware#d-papart-hardware)

##A. Camera
- 1 feuille, 1 affichage --- PaperApp2D -> [SeeThroughOnePaper](https://github.com/potioc/Papart-examples/tree/master/papart-examples/Camera/SeeThroughOnePaper)
- 3 feuilles, 1 affichage :  Solar system Example  -> [SolarSystem](https://github.com/potioc/Papart-examples/tree/master/apps/SolarSystem)

- sauvegarde et chargement d'une position 3D de feuille   -- to update [SaveLocation](https://github.com/potioc/Papart-examples/tree/master/papart-examples/Camera/SaveLocation)
- utilisation de sauvegardes inter appli-- --> LoadExternalLocation [LoadExternalLocation](https://github.com/potioc/Papart-examples/tree/master/papart-examples/Camera/LoadExternalLocation)
- utilisation de tracking basé Image (et pas marqueur) -> [ImageBasedTracking](https://github.com/potioc/Papart-examples/tree/master/papart-examples/Camera/ImageBasedTracking) **non fonctionnel**

- rendu des différentes tailles : qualité de projetction (DrawAroundPaper), de feuille en fonction de la qualité en pixels/mm (DrawOnPaper)  -> [RenderingQuality](https://github.com/potioc/Papart-examples/tree/master/papart-examples/Camera/RenderingQuality)

- deux types de rendus : 2 feuilles, 1 écran, 1 modèle 3D --- PaperApp3D   --> [SeeThroughWith3DObject](https://github.com/potioc/Papart-examples/tree/master/papart-examples/Camera/SeeThroughWith3DObject)

- Deux Rendus avec des éléments qui vont d'une feuille à l'autre. [RelativeLocations](https://github.com/potioc/Papart-examples/tree/master/papart-examples/Camera/RelativeLocations)


- utilitaire : photos de zones arbitraires pour tracking d'image. -- CaptureCustom -> [ExtractPlanarObjectForTracking](https://github.com/potioc/Papart-examples/tree/master/papart-examples/Camera/ExtractPlanarObjectForTracking)

- position manuelle des marqueurs (4 marqueurs en postés à des coins déifinissant une taille commune) -- -> [FindPlanarObjectLocation](https://github.com/potioc/Papart-examples/tree/master/papart-examples/Camera/FindPlanarObjectLocation)
- chargement de position manuelle des marqueurs -> [LoadKnownObjectLocation](https://github.com/potioc/Papart-examples/tree/master/papart-examples/Camera/LoadKnownObjectLocation) **à reprendre depuis LoadExternalLocation**

- exemple d'interface avec angles draggables définissant la position manuelle des marqueurs -> [GuiCorners](https://github.com/potioc/Papart-examples/tree/master/papart-examples/Camera/GuiCorners)

### Image Analysis Examples

CameraTest va dans Calibration, au lieu des exemples. 

- Processing -- extraction de zone : 1 feuille avec 1 zone de capture   --- Capture -> [ImageExtractionProcessingRendering](https://github.com/potioc/Papart-examples/tree/master/papart-examples/Camera/ImageExtractionProcessingRendering)

- See Through -- extraction de zone : 1 feuille avec 1 zone de capture   --- Capture -> [ImageExtractionSeeThroughRendering](https://github.com/potioc/Papart-examples/tree/master/papart-examples/Camera/ImageExtractionSeeThroughRendering)

 - analyse de petites zones : détection de couleurs / formes  --> [ColorDetectionExample](https://github.com/potioc/Papart-examples/tree/master/papart-examples/Camera/ColorDetectionExample)

- analyse de grandes zones : dessins  --> [StrokeDetection](https://github.com/potioc/Papart-examples/tree/master/papart-examples/Camera/StrokeDetection)

+ programme de calibration de caméra. 

### Intégration avec autres bibliothèques 
- leap + optitrack + Detection de texte
- Leap motion  [LeapMotionExample](https://github.com/potioc/Papart-examples/tree/master/apps/LeapMotionExample)
- interface GUI (Graphical User Interface)  [SeeThroughGUI](https://github.com/potioc/Papart-examples/tree/master/papart-examples/Camera/SeeThroughGUI)
- Graphophone

##B. Camera + DepthCamera

- exemple simple : feuille + touch (zone réactive)  -> [TouchScreenExample](https://github.com/potioc/Papart-examples/tree/master/papart-examples/DepthCamera/TouchScreenExample)
- Nuage de points pour les Touch [TouchPointCloud](https://github.com/potioc/Papart-examples/tree/master/papart-examples/DepthCamera/TouchPointCloud)
- affichage de nuage de points [DepthVisualization](https://github.com/potioc/Papart-examples/tree/master/papart-examples/DepthCamera/DepthVisualization)
- Changer le plan de référence (nouvelle fonctionnalité)  [PlaneSetCalibration](https://github.com/potioc/Papart-examples/tree/master/papart-examples/DepthCamera/PlaneSetCalibration)
- Afficher l'image de profondeur colorée  [AlignedDepth](https://github.com/potioc/Papart-examples/tree/master/papart-examples/DepthCamera/AlignedDepth)
- Exemple de GUI [KinectWithGUI](https://github.com/potioc/Papart-examples/tree/master/papart-examples/DepthCamera/KinectWithGUI)  (à approfondir)


- Démo Pong [Pong](https://github.com/potioc/Papart-examples/tree/master/papart-examples/DepthCamera/Pong)
- Démo Theremin
- Jouer des notes : PaperTouchScreen

### Intégration avec autres bibliothèques
- Skatolo pour le GUI (bouttons). 
- Démo Pong avec JBox2D. 
- extraction de zone + touch (lecture assistée : zoom, reconnaissance, TTS (Text-To-Speech), OCR (Optical Character Recognition), Pulse, reconnaissance d'images, etc., API Google Image ?)

##C. Projection 2D
VidéoProj interactif : Halloween, démo Multitouch, jeu Multitouch 3 (celui qui est trop bien), Simulation de particules...
+ programme de calibration de vidéoprojecteur !

- Exemple avec juste le multi-touch affiché [MultiTouch](https://github.com/potioc/Papart-examples/tree/master/papart-examples/Projection2D/MultiTouch)
- MultiTouch envoyé en TUIO [MultiTouchTUIO](https://github.com/potioc/Papart-examples/tree/master/papart-examples/Projection2D/MultiTouchTUIO)

- Application du Multitouch pour [Halloween](https://github.com/potioc/Papart-examples/tree/master/apps/Halloween)


##D. Papart Hardware
###Mini-Exemples (inspirés de Caen) : 
 - capture de couleur + reprojeté (vernis)
 - 3 zones de dessin : BD en fresque
- Démo Lapin. 
- Démo mapping.

###Animation 
 - reprojeter l'image précédente
 - faire des dessins partiels (image) : modifier seulement une partie d'un dessin
 - dessin multi échelle (image) : rajout d'infos sur des bouts d'image agrandis
 - transformer les images en vectoriel (cf imageMagique, Inkscape)

###Mapping
 - Planètes, Lego / Boite destinés à la projection, Modèles 3D imprimés = Objets Physiques
 - Tuto Mapping en 3D (placer les 4 coins, créer l'objet 3D et l'imprimer, mapper l'objet réel)
 - Teegi (poupée cérébrale)