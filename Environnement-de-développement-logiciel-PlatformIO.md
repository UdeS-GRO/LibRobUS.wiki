L’environnement de programmation PlatformIO est un module des logiciels Visual Studio Code et ATOM qui intègre tous les éléments nécessaires à la programmation de l’arduino mega 2560. Visual Studio code et ATOM sont un éditeurs de texte qui permettent de travailler avec plusieurs langages de programmation sous plusieurs systèmes d’opération (Windows, Mac OSx, Linux, etc.). PlatformIO est un module qui s’intègre à ces logiciels pour créer un environnement de développement pour différentes cartes de développement tel que les cartes arduino. PlatformeIO sera votre environnement de travail. Le langage utilisé pour la programmation de l’arduino mega 2560 sera le C++, il est à noter que la programmation-objet ne sera toutefois pas abordée dans le cadre du projet.

>Le logiciel Visual Studio Code ne sera pas disponible sur les postes de l'université. Si vous désirez travailler sur les postes de l'université, veuillez-vous référer à la section [Installation de PlatformIO sur clé USB]#(#installation-platformio-cle-usb)

>Si vous voulez en apprendre d'avantage sur PlatformIO , référez-vous à la documentation disponible en ligne https://docs.platformio.org/en/latest/what-is-platformio.html  

Cette section est séparée de façon suivante: 

* [Installation de PlatformIO sur votre ordinateur personnel](#installation-platformio-ordinateur-personnel)
* [Installation de PlatformIO sur cle USB](#installation-platformio-cle-usb)
* [Utilisation de PlatformIO](#utilisation)
* [Utilisation la librairie libRobus](#utilisation-la-librairie-librobus)
<br>




## Installation PlatformIO - Ordinateur personnel

Cette sous-section présente l'installation de platformIO sur votre propre ordinateur. Dans ce guide nous présentons les instructions qui sont disponibles à l’adresse suivante : https://platformio.org/install/ide?install=vscode. 

> Il est à noter que l'installation est la même peu importe le système d'exploitation utilisé.

1. Télécharger l'application Visual Studio Code : https://code.visualstudio.com 

<br>

![mac_01](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/vsc_download.png)

---
<br>

2. Lancer l'application VSCode (accepter d'ouvrir l'application)

<br>

![mac_02](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/vsc_mac_trust.png)

---
<br>

3. Ouvrir l'onglet "Extensions" dans la barre menu de VSCode, rechercher le module "platform-ide".

<br>


![mac_09](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/vsc_plugin_io.png)

---
<br>

4. Sélectionner le module "platform-ide" et installez-le.

<br>


![mac_07](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/vsc_install_io.png)

---
<br>


6. Lorsque l'installation est terminée, appuyer sur "Reload" pour redémarrer l'environnement de VSCode.

<br>

![mac_11](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/vsc_reload.png)

---
<br>

Voilà, PlatformIO est installé, vous pouvez passer à la section [Utilisation](#utilisation) pour commencer à utiliser le logiciel.

<br>

![mac_12](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/vsc_home_after_install.png)

---
<br>

## Utilisation

Maintenant que platformIO est fonctionnel sur votre poste informatique, cette section vous présenteras comment utiliser PlatformIO pour faire la [création d'un projet](#creéation-dun-projet) et [programmer votre Arduino](#programmation-de-larduino-mega-2560). Un sommaire des [fonctionnalités de platformIO](#fonctionnalités-de-PlatformIO) est également présenté par la suite.

<br>

### Création d'un projet

1. Sélectionner l'icône "Home" dans la barre d'outils.

![pio_home](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/pio_home.png)

---
<br>

2. Sélectionner "New project" ainsi que le type de votre carte (Arduino 2560), puis créer le projet.

![pio_projet](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/pio_projet.png)

---
<br>

3. Ouvrir le fichier `main.cpp` qui ce situe dans le répertoire `src` et y ajouter ce texte : 

>Connecter la pin 5 du connecteur J23 au port digital 37 

```c
/**
 * Blink
 * Turns on an LED on for one second,
 * then off for one second, repeatedly.
 */

#include "Arduino.h"

void setup()
{
  // initialize LED digital pin as an output.
  pinMode(37, OUTPUT);
}

void loop()
{
  // turn the LED on (HIGH is the voltage level)
  digitalWrite(37, HIGH);

  // wait for a second
  delay(1000);

  // turn the LED off by making the voltage LOW
  digitalWrite(37, LOW);

   // wait for a second
  delay(1000);
}
```

---
<br>

## Installation PlatformIO - Cle USB

L'installation sur la clé USB vous permettra de travailler sur les postes de l'université. Pour ce faire, vous devez avoir une clé USB d'au mois 4Gb pour y installer le logiciel. Nous vous recommandons de renommer votre clé USB "VSCode_UdeS". Voici la procédure pour l'installation : 


<br>

1. Télécharger le fichier .7z sur votre ordinateur. [Lien VSCode_UdeS](https://github.com/UdeS-GRO/LibRobUS/releases/download/1.0/VSCode_UdeS.7z)

![usb_01](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/usb_01.jpg)


<br>

2. Il est recommander de formatter votre clé USB ainsi que de la renommer. Le nom "VSC" est obligatoire.

![usb_02](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/usb_02.jpg)
![usb_03](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/usb_03.jpg)
<br>

3. Décompresser le contenu du fichier dans la clef USB. L'arborescence devrais ressembler à ceci:

VSCode_Udes (Cle USB)

|

|---> Projet_S1

|---> Readme.txt

|---> VSCode_UdeS.EXE

|---> VSCode_Source

|---> Setup_VSCode_UdeS.EXE

![usb_04](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/usb_04.png)

<br>


4. Démarrer le programme "VSCode_UdeS". Le logiciel fera la vérification de l'installation. 

img

<br>

6. Voila vous êtes prêt à utiliser VSCode.

<br>


### Programmation de l'Arduino mega 2560

Maintenant que vous avez un projet fonctionnel, vous pouvez programmer votre Arduino. Voici les étapes:

1. Sélectionner l'icône "Build", vous devriez voir le mot "success" en vert dans la nouvelle boite d'affichage.

![pio_build](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/pio_build.png)

---
<br>

2. Sélectionner l'icône "Upload" pour envoyer votre code sur l'Arduino.

![pio_upload](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/pio_upload.png)

---
<br>

Votre programme devrais être en fonction sur votre Arduino.

### Fonctionnalités de PlatformIO

* Vous pouvez ouvrir un terminal à même le logiciel. Pour ce faire, sélectionner l'icône "Terminal" dans la barre à outils. 

![pio_terminal](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/pio_terminal.png)

---
<br>

* Vous pouvez également ouvrir un moniteur sériel. Celui-ci vous permet de lire la communication provenant de votre Arduino. Cet outils est couramment utilisé pour déterminer votre code. Pour ce faire, sélectionner l'icône "Serial monitor" dans la barre à outils. Il est important de bien ajuster les paramètres de connexions en fonction de votre système. Par défaut le baud rate est de 9600.

![pio_monitor](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/pio_monitor.png)

---
<br>

## Utilisation la librairie libRobus

Cette section présente un guide pour utiliser la librairie libRobus dans votre projet. Assurez-vous d'avoir bien [installer PlatformIO](#installation) ainsi que de maîtriser son [utilisation](#utilisation) avant de commencer les étapes qui suivent.

<br>

1. Télécharger la librairie [libRobus](https://github.com/UdeS-GRO/LibRobUS)

![lib_download](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/lib_download.png)

---
<br>

2. Décompresser le fichier téléchargé

---
<br>

3. Copier le repertoire LibRobus dans  le répertoire `lib` de votre projet (vous pouvez simplement faire un "drag and drop"). 

![lib_setup](https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/lib_setup.png)

---
<br>

4. Voilà, vous pouvez vous référer à la section [librairie](https://github.com/UdeS-GRO/LibRobus/wiki/Librairie-libRobus) pour plus d'information sur les fonctions de la libraire.