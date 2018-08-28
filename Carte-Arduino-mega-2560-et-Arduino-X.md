Cette section décrit les caractéristiques de bases de la carte Arduino ainsi que de la carte Arduino X.

## Carte Arduino Mega 2560

La carte Arduino Mega 2560 est une plateforme de développement "Open Source" pour le microcontrolleur ATmega2560. Cette carte est utilisé pour faire du prototypages de projets. Celle-ci est courament utilisé pour rapidement faire des preuves de concept ou bien des projets nécessitant une interface de contrôle. 

### Spécifications techniques

La carte comprend : 
* 54 entrées/sorties numériques (dont 15 peuvent être utilisées comme des sortie PWM)
* 16 entrées/sorties analogues
* 4 ports UART
* un oscilateur de 16 MHz
* un connecteur ICSP (In-Circuit Serial Programming)
* un conencteur USB (Universal Serial Bus)

L'Arduino Mega 2560 fonctionne à l'interne à 5V. Il necessite une tension d'entré de 7-12V qui peut soit provenir d'un bloc d'alimentation externe branché dans le connecteur XXX ou bien du connecteur USB. 

### Utilisation

Dans le cadre du projet de session de S1, vous utiliserez l'Arduino Mega 2560 comme carte de controle pour votre robot. 

## Carte Arduino X

La carte Arduino X a été dévelopé par l'université de Sherbrooke pour interfacer facilement la carte Arduino Mega 2560 avec vos projets. 

### Connecteur de type Grove

Les connecteur Grove (Seeedstudio) sont des connecteurs universels à 4 pins permettant une standardisation lors de l’interfaçage de périphériques dans des prototypes.

<br>

### Spécifications techniques

Cette section présente en détail la carte arduinoX. Voici le schéma de la carte avec la documentation associé.

<br>

![arduinox](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/arduinox.png)
 
1. Connecteurs pour entrées analogiques : Chaque connecteur Grove analogique donne accès à deux ports analogiques du Arduino en plus d’une alimentation 5V et une mise à la masse. Voici un exemple de schéma d’un des connecteurs :  
	
![j_19](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/connector_j19.png)

2. Connecteurs pour entrées numériques : Chaque connecteur Grove numérique donne accès à deux ports numériques du Arduino en plus d’une alimentation 5V et une mise à la masse. Il est à noter que le port digital D2 et D3 peuvent être utilisé pour des interruptions. (https://www.arduino.cc/reference/en/language/functions/external-interrupts/attachinterrupt/) Voici un exemple de schéma électrique d’un des connecteurs : 

![j_16](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/connector_j16.png)

3. Connecteurs pour communication I2C : Chaque connecteur Grove I2C donne accès aux deux ports numériques du Arduino réservés à la communication I2C (SCL et SDA). Une alimentation (5V ou 3V) ainsi qu’une mise à la masse est aussi disponible. Les signaux numériques provenant des connecteurs 3.3V sont remis aux niveaux logique 5V dans un tampon bidirectionnel. Pour plus d’information sur le protocole de communication I2C, cliquer ici (lien wikipedia de I2C). Voici un exemple de schéma électrique : 

![j_10](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/connector_j10.png)

4. Connecteurs pour communication UART : Chaque connecteur GroveUART donne accès à deux ports numériques du Arduino réservés à la communication UART (RX1-4 et TX1-4). Une alimentation (5V ou 3V) ainsi qu’une mise à la masse est aussi disponible. Les signaux numériques provenant des connecteurs 3.3V sont remis aux niveaux logique 5V dans un tampon unidirectionnel. Pour plus d’information sur le protocole de communication UART, cliquer ici (lien wikipedia de I2C). Voici un exemple de schéma électrique : 

![j_14](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/connector_j14.png)

5. Connecteur boutons (J22): Ce connecteur à 5 pins permet d’interfacer la sortie des 5 boutons poussoir plus haut. Il suffit de connecter un fil du connecteur vers une entrée (libre) numérique ou analogique du Arduino.

6. Connecteur carte I/O (J1) : Ce connecteur permet l’échange de signaux entre la carte I/O et la carte ArduinoX/Arduino.

7. Boutons : il s’agit de 5 boutons poussoir pouvant être interfacer avec le Arduino par le connecteur J22. Voici le schéma électrique pour l’un des boutons poussoir : 

![j_22](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/connector_j22.png)

8. Circuit de conversions numérique à analogique : Ce circuit n’est pas soudé sur votre carte.

9. Démodulateur infrarouge (IR) : Ce dispositif permet de démoduler des signaux infrarouges provenant de télécommandes. Sa sortie est disponible sur le connecteur J23. Pour lire le signal démodulé, il faut connecter cette sortie à une entrée numérique du Arduino. Il faut aussi une librairie permettant de décoder les différents protocoles de communication des télécommandes (https://github.com/z3t0/Arduino-IRremote).

10. Connecteur IR et DELs (J23) : Ce connecteur permet d’interfacer la sortie du Démodulateur infrarouge ainsi que des DELs.

11. DELs rouges : Il s’agit de 4 circuits de DELs pouvant être contrôlés par une tension numérique 5V. Voici le schéma d’un des circuits : 

![j_23](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/connector_j23.png)

12. Connecteurs pour contrôleur de moteur : Ces deux connecteurs permettent d’interfacer la carte Arduino aux contrôleurs de moteur à courant continu. Deux signaux de contrôle sont présents sur les 2 pins numériques, soit le signal de direction et le signal de PWM. Ces signaux permettront de contrôler un pont en H et ultimement un moteur. Une alimentation 5V et une mise à la masse sont aussi nécessaire pour aliment le contrôleur. 

13. Connecteurs pour encodeur de moteur : Ces deux connecteurs permettent d’interfacer un encodeur en quadrature d’un moteur avec un compteur de pulse sur l’ArduinoX.

14. DELs indicatrices de tension : Deux DELs permettant de valider que la tension de 12V ainsi que celle de 5V sont disponibles sur la carte arduinoX.

15. Connecteur pour alimentation des moteurs : Connecteur permettant d’alimenter les contrôleurs de moteur à 12V.

16. Interrupteur d’alimentation principal : Permet de mettre sous tension l’ensemble du robot.

17. Connecteur d’alimentation principale : Permet de connecter la batterie 12V.

18. Bouton de réinitialisation : Permet de réinitialiser la carte Arduino.

19. Alimentation USB (sortie) : Non soudé.

20. Indicateur de sous-alimentation : DEL bleu s’allumant lorsque la plateforme est en trop basse tension pour la batterie. (« Low battery »).

21. Indicateur sonore piézoélectrique : Un indicateur sonore s’activant quand il y a un (« Low battery »). Peut aussi être contrôlé par le Arduino.




