Cette section présente les différents composants qu'il vous est possible d'utiliser dans le projet. La plupart des capteurs et actionneurs présentés ci-dessous ont une fiche technique. Vous pouvez facilement la trouver en recherchant le numéro de pièce dans un moteur de recherche avec le mot « datasheet », ou encore « application note ». Assurez-vous de bien la comprendre, car on y trouve une grande quantité d’informations permettant de faire fonctionner les dispositifs, et aussi certaines spécifications importantes qui peuvent nous aider à prévoir certains problèmes. 

## Les connecteurs Grove

La carte [Arduino-X](https://github.com/UdeS-GRO/LibRobus/wiki/Carte-Arduino-mega-2560-et-Arduino-X) est équipée de nombreux connecteurs Grove. Connecter un senseur qui comporte un connecteur Grove est donc très facile. Cependant il est quand même possible de connecter un senseur/actionneur qui ne comporte pas de connecteur Grove s'il n'a besoin que d'une alimentation +5V max et de deux lignes pour communiquer, qu'elles soient numériques ou analogiques. C'est le cas de pratiquement tout ce qui communique part port I2C, port sériel (UART), qui retourne 1 ou 2 bits ou 1 ou 2 tensions analogiques.

Vous n'avez qu'à vous fabriquer un [fil d'interface dédié](https://github.com/UdeS-GRO/LibRobUS/wiki/Fils-Grove) à votre senseur/actionneur.

## Senseurs, actionneurs et interfaces populaires

Capteurs : 
* [Encodeur](#encodeur)
* [Capteur de distance GP2D12/GP2Y0A21YK0F](#capteur-de-distance-gp2d12-et-gp2y0a21yk0f)
* [Sonar SRF04](#sonar-srf04)
* [Pare-choc interrupteur](#pare-choc-interrupteur)
* [Senseur de couleur](#senseur-de-couleur)
* [Suiveur de ligne](#suiveur-de-ligne)
* [Senseur pyroélectrique](#senseur-pyroélectrique)
* [Compas électronique](#compas-électronique)
* [Senseur de flexion](#senseur-de-flexion)
* [Accéléromètre](#accéléromètre)
* [Photorésistance](#photorésistance)
* [Senseur de position de machine à boule](#senseur-de-position-de-machine-à-boule)
* [Lecteur RFID](#lecteur-rfid)
* [IMU](#imu)
* [Encodeur Vex](#encodeur-vex)
* [Détecteur de sifflet](#détecteur-de-sifflet)

Actionneurs : 
* [Servomoteur](#servomoteur)
* [Moteur DC](#moteur-dc)
* [Piston électrique](#piston-électrique)
* [Diode électroluminescente (DEL)](#diode-électroluminescente)
* [Matrice de DEL](#matrice-de-del)
* [Haut-parleur](#haut-parleur)

Interfaces:
* [Lecteur mp3](#lecteur-mp3)
* [Bluetooth](#bluetooth)
* [Écran LCD](#ecran-lcd)
* [Écran LCD 20x4 lignes I2C](#ecran-lcd-I2C)
* [Clavier matriciel](#clavier-matriciel)
* [Convertisseur numérique à analogique](#convertisseur-numérique-à-analogique)

## Capteurs
### Encodeur

Les moteurs de Robus comportent des encodeurs en quadrature intégrés qui permettent de connaître le sens de la rotation et la distance parcourue par les roues. La carte Arduino-X est équipée de circuits intégrés qui sont des compteurs d'impulsions. Les [fonctions d'encodeurs](https://github.com/UdeS-GRO/LibRobus/wiki/Librairie-libRobus#contr%C3%B4le-des-encodeurs-des-moteurs) de LibRobUS permettent de lire ces compteurs.

### Capteur de distance GP2D12 et GP2Y0A21YK0F

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/GP2.jpg" width="200">

Le [GP2D12](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/GP2D12.pdf) / [GP2Y0A21YK0F](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/GP2Y0A21YK0F.pdf) est un télémètre infrarouge qui possède une portée de 10 cm à 80 cm. Une del infrarouge situé sur le GP2 envoie une onde infrarouge qui sera captée par une rangée de capteurs lors de son retour. La distance est déterminée en fonction de l'angle d'incidence. Le capteur du GP2 génère une tension en fonction de l'angle d'incidence de l'onde qui revient. Cette tension est lue par l'Arduino pour définir une distance. 

Pour utiliser un GP2, vous n'avez qu'à le connecter dans l'un des ports IR0 à IR3 (J9 à J12) de la carte en demi-lune de RobUS et d'utiliser les fonctions [ROBUS_ReadIR()](https://github.com/UdeS-GRO/LibRobus/wiki/Librairie-libRobus#uint16_t-robus_readiruint8_t-id) ou ANALOG_read().

### Sonar SRF04

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/SRF04.jpg" width="200">

Un sonar émet une impulsion sonore qui sera captée après avoir rebondi sur un objet. Le temps écoulé entre l'émission et la capture détermine la distance. Le sonar disponible pour votre plateforme est le sonar [SRF04](https://www.robotshop.com/ca/fr/module-sonar-srf04-devantech.html) de Devantech. Ce Sonar a une porté de 3cm à 3m et les fonctions pour l'utiliser sont disponible dans [LibRobUS](https://github.com/UdeS-GRO/LibRobus/wiki/Librairie-libRobus#commandes-sonar). Il est d'ailleurs important de noter que ce Sonar consomme un peu plus d'énergie que le GP2.

Pour des informations supplémentaires, n’hésitez pas à consulter le site http://www.robot-electronics.co.uk/htm/srf04tech.htm.

![SRF04pinout](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/Srf04pinout.jpg)

### Pare-choc interrupteur

Votre plateforme robotique possède quatre pare-choc interrupteur (avant, arrière, droit et gauche). Ce sont des interrupteurs reliés à une source 5v et qui sont directement connectés dans un port digital de l'Arduino. Ces interrupteurs permettent de savoir si le robot est en contact avec un obstacle. Pour les utiliser, référez-vous à la section [Commandes des périphériques sur l'Arduino X](https://github.com/UdeS-GRO/LibRobUS/wiki/Librairie-libRobus#commandes-des-périphériques-sur-larduino-x).

***

### Senseur de couleur

Permet de déterminer la couleur d'une surface placée devant ce capteur. Il est à noter que le point focal du senseur n'est que de quelques millimètres et que la luminosité changeante affecte la couleur. Il faut donc bien contrôler l'éclairage de la surface mesurée.

#### ISL29125

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/ISL29125-1.jpg" width="200">
<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/ISL29125-2.jpg" width="200">

Le [ISL29125](https://www.robotshop.com/ca/fr/platine-deploiement-capteur-lumiere-rgb-isl29125.html) de Sparkfun se connecte sur le port I2C 3.3Volts (J8/J9) du Arduino-X. Notez que ce senseur ne comporte pas de DEL pour éclairer la surface que l'on mesure. Vous devrez implémenter votre éclairage vous-même.

[Schéma électrique du capteur ISL29125](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/ISL29125_Breakout-v10.pdf).<br>
[Fiche technique du ISL29125](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/ISL29125_datasheet.pdf).<br>
La librairie Github pour l'utiliser se trouve [ICI](https://github.com/sparkfun/SparkFun_ISL29125_Breakout_Arduino_Library). 

#### ADJD-S371

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/ADJD-S371-1.png" width="200">
<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/ADJD-S371-2.png" width="200">

**Le PCB du ADJD-S371 peut être rouge ou vert**. Il se connecte dans le port I2C 3.3Volts (J8/J9) du Arduino-X. La broche de la DEL doit être branchée dans une des sortie numériques du Arduino.

[Schéma électrique du capteur ADJD-S371](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/S371_sfe_schema.pdf).<br>
[Fiche technique du capteur ADJD-S371](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/S371_datasheet.pdf).<br>
[Note d'application du capteur ADJD-S371](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/S311_S371_app_note.pdf).<br>
[Librairie pour Arduino](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/code/ADJDS311.zip). Un exemple d'utilisation de la librairie se trouve à la fin du .h.

#### ADJD-S311

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/ADJD-S311-1.jpg" width="200">
<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/ADJD-S311-2.jpg" width="200">

Le ADJD-S311 de Sparkfun se connecte dans le port I2C 3.3Volts (J8/J9) du Arduino-X. La broche de la DEL doit être branchée dans une des sortie numériques du Arduino.

[Schéma électrique du capteur ADJD-S311](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/S311_sfe_schema.pdf)<br>
[Fiche technique du capteur ADJD-S311](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/S311_datasheet.pdf)<br>
[Note d'application du capteur ADJD-S311](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/S311_S371_app_note.pdf).<br>
[Librairie pour Arduino](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/code/ADJDS311.zip). Un exemple d'utilisation de la librairie se trouve à la fin du .h.

#### Grove - Senseur de couleur I2C V2

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/Grove-I2C-Color-Sensor.png" width="200">

Le [Grove - Senseur de couleur I2C V2](https://www.robotshop.com/ca/fr/capteur-couleur-i2c-v2-grove.html) de [Seeedstudio](http://wiki.seeedstudio.com/Grove-I2C_Color_Sensor/) se connecte dans l'un des quatre ports I2C (J8 à J11) du Arduino-X. La DEL intégrée s'allume et s’éteint via un petit interrupteur monté sur le PCB.

La librairie Github pour l'utiliser se trouve [ICI](https://github.com/Seeed-Studio/Grove_I2C_Color_Sensor_TCS3472).

***

### Suiveur de ligne

Un suiveur de ligne est composé d'une rangée d'opto-réflecteurs qui détectent les contrastes sur le plancher. Grâce à ce capteur il est possible de suivre une ligne noire sur un plancher clair.

#### Suiveur de ligne APP3GEGI et APP5GRO

Voici le schéma des PCB. Vous devez souder les résistances et capteurs. Par la suite, vous pouvez lire les valeurs de sorties des capteurs à l'aide de trois entrées analogiques ou fabriquer une système de trois comparateurs qui permettront d'utiliser des entrées numériques. 

<img width="500" height="300" alt="PCB" src="https://github.com/user-attachments/assets/822d62e8-1953-4722-a0c6-0120520a77df" />

Voir la documentation sur les pages des APP concernés.

Fichier STL pour impression et SLDPART Solidworks
[Support Suiveur Ligne.zip](https://github.com/user-attachments/files/22951391/Support.Suiveur.Ligne.zip)

#### Suiveur de ligne QTR-8A de Pololu

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/QTR-8A_back.jpg" width="400"><br>
<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/QTR-8A_front.jpg" width="400">

Le suiveur de ligne [QTR-8A](https://www.robotshop.com/ca/fr/mosaique-capteurs-infrarouges-qtr-8a-pololu.html) de Pololu comporte une rangée de 8 opto-réflecteurs infrarouges qui retournent des niveaux analogiques. On peut brancher ces signaux sur des entrées analogiques ou digitales du Arduino pour détecter une ligne.

Les QTR-8A du département **ne doivent pas être modifiés**. Si vous connectez les pins VCC et GND correctement sur le +5V, les diodes infrarouges s'allumeront d'elles-même et les réflecteurs retourneront des mesures.

[Manuel de l'usager](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/QTR-8x.pdf) du QTR-8A.

#### Suiveur de ligne Zumo de Pololu

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/Reflectancesensor_zumo.jpg" width="400">

Pour le pinout, vous devez vous référer à la fois au plan du capteur et à l'image ci-dessus. Le connecteur se trouve au bas de l'image (2x12 pins) et les broches utilisées sont encerclées en blanc. Les deux pins encadrées sont la masse. Le connecteur à l'extrême gauche du circuit détermine sur quelle pin (A4 ou #2) la fonction LED ON est connectée. Ce senseur nécessite 2 voltages différents pour fonctionner. Pour le 5V, utilisez le +5V disponible sur la carte en demi-lune de Robus. Pour le 7.45V, utilisez AVcc sur la carte en demi-lune de Robus et ajustez-le à 7.45V.

[Schéma électrique](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/Pololu_Reflectance_Array.pdf) du Suiveur de ligne Zumo.

**Très Important**: En regardant bien le plan, vous remarquerez qu'il y a des condensateurs (C1 à C6) là où il devrait y avoir des résistances de pull-up sur les photo-transistors. Pour que le senseur fonctionne, vous devez ajouter vous-même (**sur BREADBOARD, ne pas souder sur le senseur!**) des résistances entre les sorties du senseur (A0, A2, A3, 4, 5 et 11) et le +5Vdc. Vous pouvez mettre des 100k Ohms. Vous pouvez aussi mettre d'autres valeurs, ce qui vous permettra de varier la sensibilité des détecteurs de ligne.

Vous pouvez voir ci-dessous trois façons d'interfacer votre capteur Zumo à votre Arduino:

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/Reflectancesensor_zumo_hookup.png" width="700">

Le premier montage connecte un des opto-transistors du Zumo à une entrée numérique de votre Arduino. Vous ajustez la sensibilité en variant la valeur de la résistance de pullup.

Le deuxième montage connecte un des opto-transistors du Zumo à une entrée analogique de votre Arduino. Vous pouvez ajuster la sensibilité de façon logicielle puisque vous lisez une tension au lieu d'un bit à 0 ou 1.

Le troisième montage utilise un ampli opérationnel rail-to-rail monté en comparateur pour connecter un des opto-transistors du Zumo à une entrée numérique du Arduino. Vous pouvez ajuster la sensibilité à l'aide d'un potentiomètre. Un ampli op est utilisé à la place d'un vrai comparateur car la majorité des comparateurs comportent une sortie open collector, ce qui oblige de rajouter une pullup à la sortie du comparateur... Au contraire, un ampli op comporte une sortie totem-pole qui fournit une vraie tension en sortie. Vous pouvez permuter les entrées du comparateur si vous désirez inverser les niveaux logique à la sortie du comparateur. Vous pouvez aussi monter votre comparateur en bascule de schmitt pour réduire le bruit à la sortie du comparateur.

#### Suiveur de ligne Lynxmotion

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/Linefollower_lynx.jpg" width="400"><br>

[Manuel de l'usager](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/Linefollower_lynx.pdf) du suiveur de ligne Lynxmotion.

Si vous regardez l'image ci-dessus, vous verrez que le pinout des sorties est déjà identifié sur le circuit: +5 et G pour l'alimentation (5Vdc et GND), L pour left sensor, C pour center sensor et R pour right sensor.

### Senseur pyroélectrique

Ce type de capteur est utilisé pour détecter des sources de chaleur en mouvement. Différent modèles requièrent différentes interfaces. Il est cependant très difficile à utiliser, car les sources de chaleur sont très nombreuses dans un environnement normal.

### Compas électronique

Capteur qui permet de déterminer la direction du champ magnétique terrestre (nord). Peut être utilisé pour aider lors de la navigation du robot car il permet de déterminer la direction/orientation du robot. Son interfaçage dépend du modèle. Il peut facilement être perturbé par les différents champs magnétiques présents dans notre environnement, comme les haut-parleurs, moteurs et grands objets de métal (plancher, calorifère).

### Senseur de flexion

Ce capteur est un élément résistif qui change sa valeur de résistivité en fonction de la déformation qu'il subit. Ce type de capteur est couramment utilisé pour faire des pare-chocs flexibles. En le combinant avec une alimentation et une seconde résistance montée en série, on peut le brancher à une entrée analogique pour en lire la valeur.

### Accéléromètre

Ce type de capteur détermine les accélérations dans plusieurs directions, mais ne détecte pas les vitesses
constantes. Le nombre d’axes varie selon le modèle ainsi que la façon de s’y interfacer.

### Photorésistance

Ces résistances ont une valeur qui varie en fonction de la lumière présente. En les combinant avec une alimentation et une seconde résistance, on peut les brancher à une entrée analogique pour en lire la valeur.

### Senseur de position de machine à boule

Ce senseur contient une boule qui, lorsqu’agitée, peut créer un contact électrique entre ses pattes.

### Lecteur RFID

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/ID-20LA.png" width="200"><br>

Un lecteur RFID, comme par exemple le [ID-12](https://www.robotshop.com/ca/fr/module-lecteur-rfid-id-12.html), le [ID-20A](https://www.robotshop.com/ca/fr/lecteur-rfid-id-20la-125khz.html) et le [Lecteur RFID Parallax](https://www.robotshop.com/ca/fr/lecteur-rfid-parallax-seriel.html), peut lire une balise RFID. La balise s'énergise lorsqu'elle entre dans le champs magnétique du lecteur et émet l'information qu'elle contient. Les balises sont très petites, ce qui permet de les dissimuler dans n'importe quel objet.

[Montage électrique ID-12 en mode ASCII](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/ID-12_Mode_ASCII.pdf).<br>
[Fiche technique du ID-12](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/ID-12_datasheet.pdf).<br>
[Exemple de programme pour le ID-12](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/code/ID-12.ino).

### IMU

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/IMU_9DOF.png" width="200"><br>

Une [IMU (Inertial Measurement Unit)](https://www.robotshop.com/ca/fr/imu-2000-sec-16g-grove.html) permet de se situer dans l'espace. Ce senseur est un amalgame de plusieurs senseurs, d'où son nom. Il est composé au minimum d'accéléromètres sur les 3 axes ainsi que de gyroscopes sur 3 axes. Les modèles plus complets comportent entre autre des compas magnétiques sur les 3 axes.

### Encodeur Vex

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/VexEncoder.jpg" width="200"><br>

[L'encodeur en quadrature de Vex](https://www.robotshop.com/ca/fr/encodeur-optique-axe-moteur-vex.html) permet de connaître la position angulaire d'un arbre de la même manière que les encodeurs de roues de Robus. Ce senseur offre cependant une résolution beaucoup moindre que les encodeurs de roues de RobUS. Pour le connecter sur le Arduino-X, vous devrez d'abord modifier ses connecteurs en un seul connecteur Grove. Ensuite vous pourrez utiliser la classe [VexQuadEncoder](https://github.com/UdeS-GRO/LibRobUS/wiki/Librairie-libRobus#3e-encodeur-en-quadrature) de LibRobUS.

### Détecteur de sifflet

Le détecteur de sifflet est un circuit électronique qui permet à votre robot de détecter un signal sonore de 5kHz. Vous devez assembler ce circuit.

[Schéma électrique du détecteur de sifflet.](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/Detecteur_sifflet.pdf)<br>
[Note d'application SLOA093.](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/SLOA093.pdf)

#### Explication du circuit

#### Microphone et amplificateur LM386
Le LM386 (U1) amplifie le signal à ses bornes provenant du microphone (MIC). Tel que vu dans la ficher technique du LM386, la sortie sera centrée sur 2,5 V, soit Vcc/2.

#### Intégrateur de bruit ambiant (D1, R2, R9, C5)
En DC, la diode D1 provoquera une chute de tension d’environ 0,7 V. Cela chargera le condensateur C5 à une valeur constante d’environ 1,8 V. Lorsqu’un signal sera amplifié par le LM386 (c.-à-d. le bruit ambiant de la salle), la tension du condensateur aura tendance à augmenter proportionnellement à la force du signal. Cela vous permettra de savoir le niveau de bruit ambiant.

#### Filtre passe-bande à bande étroite
Ce filtre servira à isoler le 5 kHz présent dans le bruit ambiant et de l’amplifier d’un facteur d’environ 8. Lorsque le sifflet se fera entendre, il sera lui aussi amplifié d’un facteur 8. Il atténuera cependant beaucoup les autres fréquences qu’on ne veut pas détecter. La broche 3 de U2A sera à une tension constante de 2,5 V, générée par l’amplificateur suiveur U2B et le diviseur de potentiel R4 et R5. 

Le signal à la broche 1 de U2A produira un signal presque nul lorsqu’il n’y a pas de sifflet et une sinusoïde de fréquence 5 kHz lorsque le sifflet se fait entendre; l’amplitude est proportionnelle à la force du sifflet au micro.

#### Intégrateur de signal 5 kHz (D2, R8, R10, C9)
Ce signal fonctionne de la même manière que l’intégrateur de bruit ambiant. Cependant sa valeur DC sera proportionnelle à la force du sifflet seulement.

#### Signaux utilisables par le Arduino-X
"INTENSITE_5KHZ" est un signal anologique dont le voltage indique la présence et l'intensité du sifflet.<br>
"BRUIT_AMBIANT" est un signal analogique dont le voltage indique l'intensité du bruit ambiant.

#### Où est-ce que je les branche sur le Arduino-X?
Consultez le [schématique du Arduino-X](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/Arduino-X_v01.pdf) pour savoir quelles entrées du ArduinoMega sont disponibles. De base vous voudrez connecter vos deux signaux sur deux entrées analogiques du ArduinoMega.

#### Modifications
Même si ce circuit fonctionne sans modification, vous pouvez y ajouter vos propres modifications pour améliorer ses performances. Si vous modifiez le circuit, validez avant la première mise sous tension qu’aucune pièce du circuit ou de ROBUS ne puisse être endommagée (ex: tension trop élevée ou inversée).

À l’aide des signaux données et du niveau de bruit ambiant, c’est à vous à décider la méthode de prise de décision pour la détection du sifflet. Vous pouvez ajouter des comparateurs sur votre plaquette de montage ou prendre des décisions purement logicielles via les entrées analogiques.

<br>

## Actionneurs

### Servomoteur

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/servomoteur.jpg" width="200"><br>

Ce type d'actionneur est un moteur DC asservi en angle (position). Ce type de moteur est très précis et souvent utilisé dans des applications qui demandent beaucoup de précision et de répétabilité. La plupart des servomoteurs ont environ 180° de mouvement mais notez que le standard des télécommandes de voitures et d'avions téléguidés est de 90°. La consommation d'un servomoteur augmente fortement lorsqu'il force pour maintenir une position. Vous pouvez les désactiver et ainsi arrêter leur consommation. Cependant, à partir du moment où ils sont désactivés, ils ne conserveront plus l’angle de commande et se comporteront comme s’ils n’étaient pas branchés. Contrairement aux moteurs DC, les servomoteurs ont une alimentation séparée du signal de contrôle. Le servomoteur a un pont en H intégré pour fonctionner. Il utilise des réducteurs mécaniques (engrenage) pour augmenter sa puissance. Assurez-vous cependant que l’alimentation soit capable de fournir suffisamment de courant.

Pour utiliser un servomoteur, référez-vous à la section [Commandes de servomoteurs](https://github.com/UdeS-GRO/LibRobUS/wiki/Librairie-libRobus#commandes-de-servomoteurs).

### Moteur DC

Votre plateforme robotique utilise ce type de moteur pour se déplacer. Ces moteurs sont peu coûteux, fonctionnent en envoyant un courant continu qui provoque une rotation du rotor pour créer un mouvement ainsi qu'un couple. Notez que le couple est proportionnel au courant. En inversant la polarité de la tension, on inverse le sens de rotation du moteur. Pour plus d'informations, référez-vous à la section du [Pont en H](https://github.com/UdeS-GRO/LibRobUS/wiki/Utilisation-de-ROBUS#pont-en-h). 

### Piston électrique

Cet actionneur linéaire permet de déplacer une charge en translation, de la même manière qu'un piston pneumatique. Ce dispositif consomme beaucoup courant, il faut donc penser à amplifier la sortie digitale qu’on utilise. Son utilisation est limitée du fait qu'il ne s’étire pas automatiquement.

### Diode électroluminescente

La DEL (diode électroluminescente) est un semi-conducteur qui permet au courant de passer dans une direction seulement (comme une diode). De plus, ce dispositif émet de la lumière sur une courte bande d'ondes (presque monochromatique). Il est important de s'assurer de contrôler le courant qui passe dans la DEL pour ne pas la brûler. Celles-ci s'interfacent facilement sur une sortie digitale.

### Matrice de DEL

Les matrices de DEL sont des tableaux de DEL qui permettent d’afficher des motifs grossiers en allumant certaines DEL et en laissant les autres éteintes. Leur utilisation est plutôt complexe car elle exige d’interfacer des transistors et de faire un balayage pour allumer une seule DEL à la fois.

### Haut-parleur

Cet actionneur permet de générer des signaux sonores à partir de signaux électriques. Vous pouvez utiliser le petit amplificateur déjà disponible sur la carte RobUS et brancher seulement un haut-parleur sur ce connecteur. Vous pouvez aussi utiliser votre propre système d’amplification. Pour plus d'information sur la lecture de trame audio, référez-vous à la section [Lecteur mp3](#lecteur-mp3).

<br>

## Interfaces

### Lecteur mp3

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/GroveMP3v2.jpg" width="200"><br>

Le [module MP3 V2.0 de SEEEDSTUDIO](https://www.seeedstudio.com/Grove-MP3-v2-0-p-2597.html) permet de jouer des trames audio sur sa sortie. Il est contrôlé par UART. En utilisant les [fonctions audio](https://github.com/UdeS-GRO/LibRobus/wiki/Librairie-libRobus#commandes-audio) de la librairie LibRobus, vous pouvez changer les trames qui seront jouées. Ce module mp3 fournit une sortie audio non-amplifiée qui peut être utilisée directement avec des écouteurs passifs. Un module d'amplification est disponible sur la carte inférieure d'entrée-sortie de Robus.

### Bluetooth

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/SerialBluetoothmodule.jpg" width="200"><br>

[L'interface série Bluetooth de Sunfounder](https://www.sunfounder.com/bluetooth-red.html) permet d'échanger de l'information par Bluetooth avec tout autre appareil communiquant également avec Bluetooth. Vous pouvez par exemple contrôler votre robot à distance. Référez-vous aux [fonctions bluetooth](https://github.com/UdeS-GRO/LibRobus/wiki/Librairie-libRobus#commandes-pour-module-bluetooth) de la librairie libRobus pour le contrôler.

[Wiki du module Bluetooth ELET114A](http://wiki.sunfounder.cc/index.php?title=ELET114A_Bluetooth_Module)<br>
[Fiche technique ELET114A](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/ELET114A_Datasheet_v1.0.pdf)

### Ecran LCD

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/LCD16x2.jpg" width="200"><br>

Cet écran LCD permet d'afficher des caractères alphanumériques. Il est contrôlé via une interface parallèle. Vous devez vous référer à la datasheet spécifique au modèle que vous avez en main pour son branchement, puis utiliser la librairie **Liquid Crystal** disponible dans l'Arduino IDE pour le contrôler.

### Ecran LCD I2C

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/LCDI2C.png" width="200"><br>

Cet écran LCD permet d'afficher des caractères alphanumériques. [L'écran LCD avec interface I2C](https://ca.robotshop.com/fr/products/blindage-module-afficheur-seriel-iic-i2c-twi-2004-20x4-pour-arduino-uno-mega2560), qui peut afficher 20 caractères sur 4 lignes, est contrôlé via le bus I2C. Référez-vous aux [fonctions LCD](https://github.com/UdeS-GRO/LibRobUS/wiki/Librairie-libRobus#commandes-daffichage-sur-lcd) de la librairie libRobus pour contrôler cet écran. Notez que les LCD disponibles au département ne comportent pas d'interface I2C.

### Clavier Matriciel

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/Clavier_Matriciel.jpg" width="200"><br>

Ces petits claviers de style téléphone permettent de taper des nombres. Leur utilisation est plutôt complexe car elle exige d’interfacer des transistors et de faire un balayage pour mesurer une touche à la fois. Nous avons deux modèles au département: [celui-ci](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/clavier16.pdf) et [celui-là](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/ECO%20-%20ECO.1XXXX.06%20(clavier%203x4%20ou%204x4).pdf).

### Convertisseur numérique à analogique

Le convertisseur numérique à analogique (DAC) permet de convertir une valeur numérique en une tension analogique. Les DAC sont très utilisés en audio et autrefois ils servaient aussi à générer les signaux vidéo provenant des ordinateurs. Un DAC coûte généralement assez cher. Si vous désirez générer une tension analogique qui varie à faible fréquence à partir de votre Arduino, vous pouvez monter un DAC pour les pauvres: [un réseau de résistances en échelle R-2R (R-2R DAC ladder network)](https://www.tek.com/en/blog/tutorial-digital-analog-conversion-r-2r-dac).
