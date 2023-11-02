Cette section décrit les caractéristiques de bases de la carte Arduino ainsi que de la carte Arduino X.

* [Carte ArduinoMega 2560](#carte-arduino-mega-2560)
* [Spécifications techniques du ArduinoMega](#spécifications-techniques-du-arduinomega)
* [Utilisation](#utilisation)
* [Carte Arduino-X](#carte-arduino-x)
* [Retirer le ArduinoMega du Arduino-X](#retirer-le-arduinomega-du-arduino-x)
* [Connecteur de type Grove](#connecteur-de-type-grove)
* [Spécifications techniques du Arduino-X](#spécifications-techniques-du-arduino-x)

## Carte Arduino Mega 2560

La carte Arduino Mega 2560 est une plateforme de développement "Open Source" pour le microcontrôleur ATmega2560. Cette carte est utilisée pour faire du prototypage de projets. Celle-ci est couramment utilisée pour rapidement faire des preuves de concept ou bien des projets nécessitant une interface de contrôle. 

### Spécifications techniques du ArduinoMega

La carte comprend : 
* 54 entrées/sorties numériques (dont 15 peuvent être utilisées comme des sorties PWM)
* 16 entrées/sorties analogues
* 4 ports UART
* un oscillateur de 16 MHz
* un connecteur ICSP (In-Circuit Serial Programming)
* un connecteur USB (Universal Serial Bus)

L'Arduino Mega 2560 fonctionne à l'interne à 5V. Il nécessite une tension d'entrée de 7-12V qui peut soit provenir d'un bloc d'alimentation externe ou bien du connecteur USB. 

### Utilisation

Dans le cadre du projet de session de S1, vous utiliserez l'ArduinoMega 2560 comme carte de contrôle pour votre robot.  Il sera enfiché dans la carte d'interface Arduino-X.

## Carte Arduino-X

![photoArduino-X](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/Arduino-Xphysical.jpg)

La carte [Arduino-X](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/Arduino-X_v01.pdf) fut développée à l'université de Sherbrooke pour interfacer facilement un ArduinoMega 2560 avec vos projets. Le Arduino-X est une carte d'interface équipée de divers senseurs, périphériques et ports de communications.

[LES PLANS SE TROUVENT ICI](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/Arduino-X_v01.pdf).
[<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/Plan_Arduino-X.png">](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/pdf/Arduino-X_v01.pdf).

### Retirer le ArduinoMega du Arduino-X

Pour retirer le ArduinoMega du Arduino-X, suivez la procédure dans le manuel d'assemblage de Robus. C'est une opération délicate qui s'effectue avec une paire de pince à long nez.

Puis jetez un oeil à la [VIDÉO POUR RETIRER LE ARDUINOMEGA DU ARDUINO-X](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/video_enlever_arduinoX.mp4).

### Connecteur de type Grove

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/01-Connecteurs_Grove.jpg" width="300"><br>
Les connecteurs Grove (Seeedstudio) sont des connecteurs universels à 4 pins permettant une standardisation lors de l’interfaçage de périphériques dans des prototypes.

Vous aurez besoin d'un [fil Grove, acheté ou fabriqué](https://github.com/UdeS-GRO/LibRobUS/wiki/Fils-Grove), pour pouvoir vous connecter dessus.

<br>

### Spécifications techniques du Arduino-X

Cette section présente en détail la carte Arduino-X. Voici le schéma de la carte avec la documentation associée.

<br>

![arduinox](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/arduinox.png)
 
1. Connecteurs pour entrées analogiques : Chaque connecteur Grove analogique donne accès à deux ports analogiques du Arduino en plus d’une alimentation 5V et une mise à la masse. Voici un exemple de schéma d’un des connecteurs :  
	
![j_19](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/connector_j19.png)

2. Connecteurs pour entrées numériques : Chaque connecteur Grove numérique donne accès à deux ports numériques du Arduino en plus d’une alimentation 5V et une mise à la masse. Il est à noter que les ports digitals D2 et D3 (J16) peuvent être utilisés pour des interruptions (https://www.arduino.cc/reference/en/language/functions/external-interrupts/attachinterrupt/). D2 et D3 peuvent aussi être configurés en un encodeur en quadrature bas débit à l'aide de l'objet [VexQuadEncoder](https://github.com/UdeS-GRO/LibRobUS/wiki/Librairie-libRobus#3e-encodeur-en-quadrature). Voici un exemple de schéma électrique d’un des connecteurs : 

![j_16](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/connector_j16.png)

3. Connecteurs pour communication I2C : Quatre connecteurs Grove I2C donne accès aux ports numériques du Arduino réservés à la communication I2C (SCL et SDA). Une alimentation (5V ou 3.3V) ainsi qu’une mise à la masse sont aussi disponibles. Les signaux numériques provenant des connecteurs 3.3V sont remis aux niveaux logiques 5V dans un tampon bidirectionnel. Pour plus d’information sur le protocole de communication I2C, [cliquer ici](https://en.wikipedia.org/wiki/I%C2%B2C). Voici un exemple de schéma électrique : 

![j_10](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/connector_j10.png)

4. Connecteurs pour communication UART : Chacun des trois connecteurs Grove UART donne accès à deux ports numériques du Arduino réservés à la communication UART (RX1-4 et TX1-4). Une alimentation (5V ou 3.3V) ainsi qu’une mise à la masse sont aussi disponibles. Les signaux numériques provenant des connecteurs 3.3V sont remis aux niveaux logiques 5V dans un tampon unidirectionnel. Pour plus d’information sur le protocole de communication UART, [cliquer ici](https://en.wikipedia.org/wiki/Universal_asynchronous_receiver-transmitter). Voici un exemple de schéma électrique : 

![j_14](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/connector_j14.png)

5. Connecteur boutons (J22): Ce connecteur à 5 pins permet d’interfacer la sortie des 5 boutons-poussoirs plus hauts. Il suffit de connecter un fil du connecteur vers une entrée (libre) numérique ou analogique du Arduino.

6. Connecteur carte I/O (J1) : Ce connecteur permet l’échange de signaux entre la carte I/O et la carte Arduino-X/Arduino.

7. Boutons : il s’agit de 5 boutons-poussoirs pouvant être interfacés avec le Arduino par le connecteur J22. Voici le schéma électrique pour l’un des boutons-poussoirs : 

![j_22](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/connector_j22.png)

8. Circuit de conversions numérique à analogique : Ce circuit n’est pas soudé sur votre carte.

9. Démodulateur infrarouge (IR) : Ce dispositif permet de démoduler des signaux infrarouges provenant de télécommandes. Sa sortie est disponible sur le connecteur J23. Pour lire le signal démodulé, il faut connecter cette sortie à l'entrée Digital 37 du Arduino puis utiliser la fonction [REMOTE_read()](https://github.com/UdeS-GRO/LibRobus/wiki/Librairie-libRobus#uint32_t-remote_read) dans LibRobUS.

10. Connecteur IR et DELs (J23) : Ce connecteur permet d’interfacer la sortie du Démodulateur infrarouge ainsi que des DELs.

11. DELs rouges : Il s’agit de 4 circuits de DELs pouvant être contrôlés par une tension numérique 5V. Voici le schéma d’un des circuits : 

![j_23](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/connector_j23.png)

12. Connecteurs pour contrôleur de moteur : Ces deux connecteurs permettent d’interfacer la carte Arduino aux contrôleurs de moteur à courant continu. Deux signaux de contrôle sont présents sur les 2 pins numériques, soit le signal de direction et le signal de PWM. Ces signaux permettront de contrôler un pont en H et ultimement un moteur. Une alimentation 5V et une mise à la masse sont aussi nécessaires pour aliment le contrôleur. 

13. Connecteurs pour encodeur de moteur : Ces deux connecteurs permettent d’interfacer un encodeur en quadrature d’un moteur avec un compteur de pulse sur l’Arduino-X.

14. DELs indicatrices de tension : Deux DELs permettant de valider que la tension de 12V ainsi que celle de 5V sont disponibles sur la carte Arduino-X.

15. Connecteur pour alimentation des moteurs : Connecteur permettant d’alimenter les contrôleurs de moteur à 12V.

16. Interrupteur d’alimentation principal : Permet de mettre sous tension l’ensemble du robot.

17. Connecteur d’alimentation principale : Permet de connecter la batterie 12V. Note: La diode D2 (un Transient Voltage Suppressor) empêche l'alimentation de dépasser 12V. Si vous branchez une batterie supérieure à 12V, D2 la "siphonnera" pour la descendre à 12V, ce qui drainera la batterie inutilement.

18. Bouton de réinitialisation : Permets de réinitialiser la carte Arduino.

19. Alimentation USB (sortie) : Non soudé.

20. Indicateur de sous-alimentation : DEL bleue s’allumant lorsque la plateforme est en trop basse tension pour la batterie. (« Low battery »).

21. Indicateur sonore piézoélectrique : Un indicateur sonore s’activant quand il y a un (« Low battery »). Peu aussi être contrôlé par le Arduino.


