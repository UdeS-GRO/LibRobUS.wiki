Cette section présente les fonctions disponible dans la librarie LibRobus. 

* [Utilisation de libRobus](#utilisation-de-librobus)
* [Initialisation libRobus](#initialisation-librobus)
* [Contrôle des moteurs](#contrôle-des-moteurs)
* [Contrôle des encodeurs des moteurs](#contrôle-des-encodeurs-des-moteurs)
* [Commandes audio](#commandes-audio)
* [Normalisation audio](#normalisation-audio)
* [Commandes sonar](#commandes-sonar)
* [Commandes d'affichage sur LCD](#commandes-daffichage-sur-lcd)
* [Commandes des périphériques sur l'Arduino-X et la carte d'interface](#commandes-des-périphériques-sur-larduino-x-et-la-carte-dinterface)
* [Commandes de servomoteurs](#commandes-de-servomoteurs)
* [Commandes de gestion des rappels de fonction](#commandes-de-gestion-des-rappels-de-fonction)
* [Commandes pour module Bluetooth](#commandes-pour-module-bluetooth)
* [Commande pour télécommande de télévision](#commandes-pour-télécommande-de-télévision)
* [3e encodeur en quadrature](#3e-encodeur-en-quadrature)

<br>

## Utilisation de libRobus

Pour utiliser la librairie libRobus il faut l'importer dans votre code. Pour ce faire, assurez-vous d'ajouter le ligne suivante au début de votre code.

` #include <librobus.h> `

**Note importante:** Pour envoyer du texte au moniteur série (par exemple pour déverminer), utiliser la fonction Serial.println(...) ou Serial.print(...). Malheureusement, il n'existe pas de base de fonction printf(...) qui permettrait de concatener diverses données en une chaîne de caractère.

Dans une chaîne de texte, le code spécial ` \r ` ramène le curseur au début de la ligne en cours, ce qui permet de faire des rafraîchissements de ligne. Le code ` \n ` change de ligne et ramène le curseur au début de la ligne.

Pour plus d'informations sur les fonctions de base d'Arduino, consulter le lien [suivant](https://www.arduino.cc/reference/en/#page-title).

<br>

## Initialisation libRobus

Cette sous-section présente les fonctions qui permet d'initialiser certaines sections de la librairie libRobus.

#### void BoardInit()
Fonction qui initialise toute la majorité des variables utilisées dans la librairie libRobus.

| Entrées  / Sorties | Nom du paramètre | Type | Description |
|--------|----------|------|-------------|
| Sortie | - | void | - |

BoardInit() effectue les opérations suivantes:

* Initialise Serial0 (le terminal USB) à 9600 Bauds;
* initialise le Arduino-X:
  * initialise le piézo;
  * initialise le détecteur de batterie faible;
  * initialise le senseur de courant et de tension;
  * initialise le contrôle des moteurs;
  * initialise les compteurs des encodeurs en quadrature des roues;
* initialise la carte d'interface en demi-lune de RobUS:
  * initialise les pare-chocs;
  * initialise le contrôle des servomoteurs;
  * initialise le contrôle des sonars et
* initialise Digital 37 pour le récepteur de télécommande infrarouge.

**Note:** BoardInit() n'utilise pas la librairie Wire.h, la librairie I2C standard de Arduino. Si vous en avez de besoin pour un senseur/actionneur que vous désirez ajouter à votre projet, vous devrez l'ajouter vous-même et appeler Wire.Begin() dans setup().

<br>

#### void AudioInit()
Fonction qui initialise les variables pour utiliser les fonctions audio d'un module MP3

| Entrées  / Sorties | Nom du paramètre | Type | Description |
|--------|----------|------|-------------|
| Sortie | - | void | - |
<br>

#### void DisplayInit()
Fonction qui initialise les variables pour un afficheur LCD I2C

| Entrées  / Sorties | Nom du paramètre | Type | Description |
|--------|----------|------|-------------|
| Sortie | - | void | - |
<br>

#### void BluetoothInit()
Fonction qui initialise les variables pour l'utilisation d'un module bluetooth

| Entrées  / Sorties | Nom du paramètre | Type | Description |
|--------|----------|------|-------------|
| Sortie | - | void | - |

<br>


## Contrôle des moteurs

Cette sous-section présente la fonction qui permet de contrôler les deux [moteurs DC](https://github.com/UdeS-GRO/LibRobUS/wiki/Documentation-matérielle#moteur-dc) de la plateforme robotique.

#### void MOTOR_SetSpeed(uint8_t id, float speed)

Fonction pour contrôler la vitesse de rotation des deux moteurs DC du robot.

| Entrées  / Sorties | Nom du paramètre | Type | Description |
|--------|----------|------|-------------|
| Entrée | id | uint8_t | Identification du moteur (0, Moteur2, gauche) (1, Moteur1, droite)  |
| Entrée | speed | float | Direction et amplitude de la commande de PWM entre [-1.0, 1.0] |
| Sortie | - | void | - |
<br>

## Contrôle des encodeurs des moteurs

Cette sous-section présente les fonctions qui permettent d'interagir avec les [encodeurs](https://github.com/UdeS-GRO/LibRobUS/wiki/Documentation-matérielle#encodeur) des moteurs DC de la plateforme robotique.

Les moteurs actuels de Robus comportent un encodeur de 64 pulses par tour, suivi d'un réducteur de 50:1. On obtient donc 64 x 50 = **3200 pulses par tours**.

Les roues de Robus font exactement **3.0 pouces de diamètres**.

#### int32_t ENCODER_Read(uint8_t id)

Fonction pour lire le nombre du compteur de pulses de l'encodeur

| Entrées / Sorties | Nom du paramètre | Type | Description |
|--------|----------|------|-------------|
| Entrée | id | uint8_t | Identification du moteur (0, Encodeur2, gauche) (1, Encodeur1, droite) |
| Sortie | - | int32_t | Nombre du compteur de pulses |
<br>

#### int32_t ENCODER_ReadReset(uint8_t id)

Fonction pour réinitialiser le compteur de pulses de l'encodeur

| Entrées / Sorties | Nom du paramètre | Type | Description |
|--------|----------|------|-------------|
| Entrée | id | uint8_t | Identification du moteur (0, Encodeur2, gauche) (1, Encodeur1, droite) |
| Sortie | - | int32_t | Nombre du compteur de pulses |
<br>

#### void ENCODER_Reset(uint8_t id)

Fonction pour réinitialiser le compteur de pulses de l'encodeur après avoir lu la valeur de celui-ci

| Entrées / Sorties | Nom du paramètre | Type | Description |
|---------|---------|------|-------------|
| Entrée | id | uint8_t | Identification du moteur (0, Encodeur2, gauche) (1, Encodeur1, droite) |
| Sortie | - | void | - |
<br>

## Commandes audio

Cette sous-section présente les fonctions qui permettent d'interagir avec le [lecteur mp3](https://github.com/UdeS-GRO/LibRobUS/wiki/Documentation-matérielle#lecteur-mp3) de la plateforme robotique. Le code est fait pour s'interfacer au module [MP3 V2.0 de SEEEDSTUDIO](https://www.seeedstudio.com/Grove-MP3-v2-0-p-2597.html).

`Pour utiliser le lecteur mp3, il faut connecter le module au port série 3 (Connecteur UART3/J15)`, puis [l'initialiser](#void-audioinit).
 

#### void AUDIO_Play(uint16_t track)

Fonction pour jouer une trame audio

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Entrée | track | uint16_t | Index de la trame (l'ordre est défini en fonction de la dernière modification (commence à 0))|
| Sortie | - | void | - |
<br>

#### void AUDIO_PlayBlocking(uint16_t track)

Fonction pour jouer une trame audio avec blocage (le code reste à l'intérieur de cette fonction tant que la trame n'est pas finie)

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Entrée | track | uint16_t | Index de la trame (l'ordre est défini en fonction de la dernière modification (commence à 0))|
| Sortie | - | void | - |
<br>

#### void AUDIO_Next()

Fonction pour faire jouer la prochaine trame audio

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Sortie | - | void | - |
<br>

#### void AUDIO_Previous()

Fonction pour faire jouer la trame audio précédente

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Sortie | - | void | - |
<br>

#### void AUDIO_Pause()

Fonction pour mettre la lecture de la trame audio en pause

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Sortie | - | void | - |
<br>

#### void AUDIO_Resume()

Fonction pour reprendre la lecture de la trame audio

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Sortie | - | void | - |
<br>

#### void AUDIO_Stop()

Fonction pour arrêter la lecture de la trame audio

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Sortie | - | void | - |
<br>

#### bool AUDIO_IsFinish()

Fonction pour lire l'état de la lecture de la trame audio

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Sortie | - | bool | Vrai si la trame est finie sinon Faux |
<br>

#### void AUDIO_SetVolume(float volume)

Fonction pour définir le volume de la lecture audio

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Entrée | volume | float | Intensité du son [0.0, 1.0] |
| Sortie | - | void | - |
<br>

### Normalisation audio

[Ce script Matlab](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/code/formater_son_wav_mp4.zip) permet de normaliser vos fichiers sonores. La normalisation permet d'ajuster les niveaux sonores de tous vos fichiers pour qu'ils soient similaires. Deux fichiers seront générés, l'un en WAV et l'autre en MP4. Vous devrez éditer le script en fonction de vos besoins.

Les fichiers sonores à convertir doivent se trouver dans le même répertoire que le fichier Matlab.

Pour plus de documentation sur les fonctions MATLAB, voir ce [LIEN](https://www.mathworks.com/help/matlab/ref/audioread.html).

ATTENTION: vous devez décompresser le fichier .zip dans le même dossier où se trouve vos fichiers sonores.

## Commandes sonar

Cette sous-section présente les fonctions qui permettent d'interagir avec les [sonars SRF04](https://github.com/UdeS-GRO/LibRobUS/wiki/Documentation-matérielle#sonar-srf04) de la plateforme robotique. ` Vous devez d'abord connecter correctement votre(vos) sonar(s) dans les connecteurs SRF04-1 et SRF04-2 (J4 et J5) de la carte en demi-lune de RobUS avant de pouvoir utiliser ces fonctions. ` Consultez le pinout du SRF04 et le pinout des connecteurs J4 et J5 pour savoir comment assembler votre fil.

#### float SONAR_GetRange(uint8_t id)

Fonction pour estimer la distance avec un sonar. NOTE: les pulses de sonars peuvent rebondir sur plusieurs surfaces avant de se dégrader. Un sonar peut détecter les pulses d'un autre sonar, ce qui entraîne des mesures erronées. Si vous effectuez des lectures de sonars les uns à la suite des autres, assurez-vous d'avoir un délai d'au moins 100ms entre chaque prise de mesure.

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Entrée | id | uint8_t | Identification du Sonar (0=Sonar1) (1=Sonar2) |
| Sortie | - | float | Distance estimée (cm) |
<br>


## Commandes d'affichage sur LCD

Cette sous-section présente les fonctions qui permettent d'interagir avec l'[écran LCD I2C de Sunfounder](https://github.com/UdeS-GRO/LibRobUS/wiki/Documentation-matérielle#Écran-lcd-sunfounder) de la plateforme robotique. ` Pour pouvoir fonctionner, l'afficheur doit d'abord être connecté sur le bus I2C 5 Volts (J10 ou J11) `, puis [l'initialiser](#void-displayinit). Le potentiomètre présent derrière le LCD sert à ajuster le contraste de l'écran.

#### void DISPLAY_SetCursor(uint8_t row, uint8_t column)

Fonction pour définir la position du curseur sur l'écran LCD

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Entrée | row | uint8_t | Index de la rangée [0, 3] |
| Entrée | col | uint8_t | Index de la colonne [0, 19] |
| Sortie | - | void | - |
<br>

#### void DISPLAY_Printf(String msg)

Fonction pour afficher un message sur l'écran LCD

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Entrée | msg | string | Message alphanumérique |
| Sortie | - | void | - |
<br>

#### void DISPLAY_NewLine()

Fonction pour déplacer le curseur sur une nouvelle ligne sur l'écran LCD

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Sortie | - | void | - |
<br>


#### void DISPLAY_Clear()

Fonction pour réinitialiser (effacer) l'écran LCD

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Sortie | - | void | - |
<br>


## Commandes des périphériques sur l'Arduino X et la carte d'interface

Cette sous-section présente les fonctions qui permettent d'interagir avec les différents périphériques intégré dans la plateforme Robus.  Voici la liste des périphériques : 

* Le [capteur de tension](#float-ax_getvoltage);

* Le [capteur de courant](#float-ax_getcurrent);

* L'[avertisseur sonore](#void-ax_buzzeron);

* Le [détecteur de tension de batterie basse](#bool-ax_islowbat);

* Les [pare-chocs](#bool-robus_isbumperuint8_t-id);

* Les [capteurs infrarouges](#uint16_t-robus_readiruint8_t-id).
<br>

#### float AX_GetVoltage()

Fonction pour lire la tension à l'entrée de l'Arduino-X

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Sortie | - | float | Tension (V) |
<br>

#### float AX_GetCurrent()

Fonction pour lire le courant à l'entrée de l'Arduino-X

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Sortie | - | float | courant (A) |
<br>

#### void AX_BuzzerON()

Fonction pour activer l'avertisseur sonore

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Sortie | - | void | - |
<br>

#### void AX_BuzzerON(uint32_t freq)
Fonction pour moduler l'avertisseur sonore à une fréquence précise. 
NOTE: fonction non-bloquante. Si vous exécutez en succession plusieurs commandes AX_BuzzerON, seule la dernière sera entendue. Vous devez vous assurer d'avoir un délai de longueur suffisante entre chaque commande pour les entendre les unes à la suite des autres.

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
|Entrée	|freq| uint32_t|Fréquence de modulation (onde carré avec rapport cyclique de 50%)|
| Sortie | - | void | - |
<br>

#### void AX_BuzzerON(uint32_t freq, uint64_t duration)
Fonction pour moduler l'avertisseur sonore à une fréquence précise pendant un temps précis. NOTE: fonction non-bloquante. Si vous exécutez en succession plusieurs commandes AX_BuzzerON, seule la dernière sera entendue. Vous devez vous assurer d'avoir un délai de longueur suffisante entre chaque commande pour les entendre les unes à la suite des autres.

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
|Entrée	|freq| uint32_t|Fréquence de modulation (onde carré avec rapport cyclique de 50%)
|Entrée	|duration| uint64_t|duree en millisecondes|
| Sortie | - | void | - |
<br>

#### void AX_BuzzerOFF()

Fonction pour arrêter l'avertisseur sonore

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Sortie | - | void | - |
<br>

#### bool AX_IsLowBat()

Fonction pour lire l'état de l'indicateur de tension de batterie basse

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Sortie | - | bool | Vrai si la tension de la batterie est trop basse, sinon Faux |
<br>

#### bool ROBUS_IsBumper(uint8_t id)

Fonction pour lire l'état d'un pare-choc

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Entrée | id | uint8_t | Index du pare-choc (Gauche:0, Droit:1, Avant:2, Arrière:3) |
| Sortie | - | bool | Vrai si le pare-choc est pressé, sinon Faux |
<br>

#### uint16_t ROBUS_ReadIR(uint8_t id) 

Fonction pour lire les données brutes d'un capteur infrarouge

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Entrée | id | uint8_t | Index du module infrarouge [0, 3]|
| Sortie | - | uint16_t | Donnée brute sur 16bits |
<br>

## Commandes de servomoteurs

Cette sous-section présente les fonctions qui permettent d'interagir avec les [servomoteurs](https://github.com/UdeS-GRO/LibRobUS/wiki/Documentation-matérielle#servomoteur) de la plateforme robotique. Avant d'utiliser ces fonctions, vous devez brancher votre(vos) servomoteur(s) dans les connecteurs Servo1 et Servo2 (J6 et J7) de la carte en demi-lune de Robus et ajuster la tension VServo qui les alimente. La tension maximale d'alimentation d'un servomoteur est de 7.2 Volts. Le potentiomètre  "Ajust. VServo" (R3) sert à ajuster la tension VServo.

Le servomoteur comporte 3 fils: le noir (GND), le rouge (VServo/alimentation positive) et le jaune ou blanc (signal de contrôle). Les 3 broches des connecteurs Servo1 et Servo2 sont identifiées. Assurez-vous de connecter votre servomoteur dans le bon sens.
<br>

#### void SERVO_Enable(uint8_t id)

Fonction pour activer un servomoteur

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Entrée | id | uint8_t | Index du servomoteur [0, 1]|
| Sortie | - | void | - |
<br>

#### void SERVO_Disable(uint8_t id)

Fonction pour désactiver un servomoteur

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Entrée | id | uint8_t | Index du servomoteur [0, 1]|
| Sortie | - | void | - |
<br>

#### void SERVO_SetAngle(uint8_t id, uint8_t angle)

Fonction pour définir l'angle désiré d'un servomoteur

`Il est à noter que ce servomoteur doit avoir été préalablement activé`


| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Entrée | id | uint8_t | Index du servomoteur [0, 1]|
| Entrée | angle | uint8_t | Angle du servomoteur en degrés [0, 180]|
| Sortie | - | void | - |
<br>

## Commandes de gestion des rappels de fonction

Cette sous-section présente les fonctions qui permettent d'interagir avec des rappels de fonctions. Ceux-ci sont utilisé pour faire exécuter des fonctions un nombre de fois défini à un interval spécifié à l'aide d'une horloge logiciel.
<br>

#### void SOFT_TIMER_SetCallback(uint8_t id, void (*func)())

Fonction pour attaché une fonction à un rappel de fonction.

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Entrée | id | uint8_t | Index du rappel de fonction |
| Entrée | (*func)() | void | Fonction qui sera attaché au rappel de fonction |
| Sortie | - | void | - |
<br>

#### void SOFT_TIMER_SetDelay(uint8_t id, unsigned long delay)

Fonction qui défini le délais entre les rappels d'une fonction.

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Entrée | id | uint8_t | Index du rappel de fonction |
| Entrée | delay | unsigned long | Délais entre les appels de la fonction (ms)|
| Sortie | - | void | - |
<br>

#### void SOFT_TIMER_SetRepetition(uint8_t id, int32_t nrep)

Fonction qui défini le nombre de fois que la fonction sera appelé.

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Entrée | id | uint8_t | Index du rappel de fonction |
| Entrée | nrep | uint32_t | Nombre de rappel de la fonction (si la valeur est de -1 la fonction sera appelé à l'infini) |
| Sortie | - | void | - |
<br>

#### void SOFT_TIMER_Enable(uint8_t id)

Fonction qui démarre un rappel de fonction.

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Entrée | id | uint8_t | Index du rappel de fonction |
| Sortie | - | void | - |
<br>

#### void SOFT_TIMER_Disable(uint8_t id)

Fonction qui arrête un rappel de fonction.

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Entrée | id | uint8_t | Index du rappel de fonction |
| Sortie | - | void | - |
<br>

#### void SOFT_TIMER_Update()

Fonction qui appel les rappels de fonctions.

`Cette fonction doit être appelé dans la fonction "loop" du code Arduino`

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Sortie | - | void | - |

<br>

## Commandes pour module Bluetooth
Le code est fait pour fonctionner avec le [module série Bluetooth de SUNFOUNDER](https://www.sunfounder.com/bluetooth-red.html).
` Pour être compatible avec le code, vous devez connecter le module au port UART2 (J14) du Arduino-X `, puis [l'initialiser](#void-bluetoothinit).

Le module, une fois alimenté correctement, apparaîtra dans la liste des appareils Bluetooth détecté par votre téléphone intelligent sous le nom ` ELET_BLE_XXXXXX `  Ensuite, une façon simple de vérifier la communication est de lui envoyer la commande ` AT+MAC? `. Le module retourne alors une chaîne de texte ASCII contenant son adresse.

#### void BLUETOOTH_println(String msg)
Fonction pour écrire un message au module Bluetooth

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Entrée | msg | String | un message a envoyer au module bluetooth|
| Sortie | - | void | - |

#### void BLUETOOTH_setCallback(void (*f)())
Fonction pour attacher une fonction de rappel à la réception de messages Bluetooth

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Entrée | f | Fonction | fonction sans paramètre retournant un void|
| Sortie | - | void | - |

#### void BLUETOOTH_readCallback()
Fonction pour lire un message déjà reçu par le module bluetooth. 
`Le message sera écrit sur la variable globale BlUETOOTH_MSG`

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Sortie | - | void | - |

#### String BLUETOOTH_read()
Fonction pour lire un message déjà reçu par le module bluetooth.
`Le message sera renvoyé par la fonction`

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Sortie | - | String | message du module bluetooth|

<br>

## Commandes pour télécommande de télévision

La carte Arduino-X comporte un récepteur infrarouge (U10) compatible avec les télécommandes de télévisions, de lecteur de disque et du câble. Ce capteur n'est cependant pas connecté au ArduinoMega par défaut. ` Pour utiliser le récepteur infrarouge, vous devez brancher la broche "IR" de J23 sur DIGITAL 37 du Arduino. `

#### uint32_t REMOTE_read();
Fonction pour lire une commande venant d'une télécommande.
Note: renvoie 0 si aucune commande lue.

| Entrées / Sorties | Nom du paramètre | Type | Description |
|-----------|------------------|------|-------------|
| Sortie | - | uint32_t | numéro de commande|

<br>

## 3e encodeur en quadrature

Le connecteur Grove J16 (D2-D3) peut être configuré en un encodeur en quadrature bas débit grâce à la classe ` VexQuadEncoder `. Une fois les vecteurs d'interruptions initialisés, .getCount() lira le compte actuel tandis que .reset() initialisera le compteur à zéro.

L'initialisation et l'utilisation du 3e compteur ressemble à ceci:

```
// librairies
#include <LibRobus.h>

// déclaration de la classe du 3e encodeur
VexQuadEncoder vex;

void setup()
{
  // initialisation de RobUS et du port sériel à 9600 Bauds
  BoardInit();
  // initialise J16/D2-D3 pour l'encodeur en quadrature Vex
  vex.init(2,3);
  attachInterrupt(vex.getPinInt(), []{vex.isr();}, FALLING);
  // exemple de remise à zéro du compteur
  vex.reset();
}

void loop()
{
  Serial.print("\r");
  Serial.print(vex.getCount()); // .getCount() retourne un int32_t
  Serial.print("   ");
  delay(500);
}
```
