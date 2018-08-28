L’environnement de programmation PlatformIO est un module des logiciels Visual Studio Code et ATOM qui intègre tous les éléments nécessaires à la programmation de l’arduino mega 2560. Visual Studio code et ATOM sont un éditeurs de texte qui permettent de travailler avec plusieurs langages de programmation sous plusieurs systèmes d’opération (Windows, Mac OSx, Linux, etc.). PlatformIO est un module qui s’intègre à ces logiciels pour créer un environnement de développement pour différentes cartes de développement tel que les cartes arduino. PlatformeIO sera votre environnement de travail. Le langage utilisé pour la programmation de l’arduino mega 2560 sera le C++, il est à noter que la programmation-objet ne sera toutefois pas abordée dans le cadre du projet.

>Le logiciel Visual Studio Code sera disponible sur les postes de l'université.

>Si vous voulez en apprendre d'avantage sur PlatformIO , référez-vous à la documentation disponible en ligne https://docs.platformio.org/en/latest/what-is-platformio.html  

Cette section est séparée de façon suivante: 

* [Installation de PlatformIO avec Visual Studio Code](#installation-platformio-visual-studio-code)
* [Installation de PlatformIO avec ATOM](#installation-platformio-atom)
* [Utilisation de PlatformIO](#utilisation)
* [Utilisation la librairie libRobus](#utilisation-la-librairie-librobus)
<br>

## Installation PlatformIO - Visual Studio Code

Cette sous-section présente l'installation de platformIO sous les environnements [MacOSX](#macosx) ainsi que [Windows](#windows). Dans ce guide nous présentons les instructions qui sont disponibles à l’adresse suivante : https://platformio.org/install/ide?install=atom. 

> Il est à noter que le logiciel est disponible sur les postes de l’université

### MacOSX

1. Télécharger l'application ATOM : https://atom.io 

<br>

![mac_01](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/mac_01.png)

---
<br>

2. Lancer l'application ATOM (accepter d'ouvrir l'application)

<br>

![mac_02](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/mac_02.png)

---
<br>

3. Ouvrir l'onglet "Preferences" dans la barre menu d'ATOM

<br>

![mac_07](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/mac_07.png)

---
<br>

4. Dans l'onglet "install", recherche le module "platform-ide" et installez-le.

<br>

![mac_09](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/mac_09.png)

---
<br>

5. L'installation prend un bon moment, attendez que le toutes les dépendances soient installées.

> Il se peut que l'installation vous demande d'installer "CLANG" si c'est le cas, référez-vous à la section [Installation CLANG](#installation-clang)


<br>

![mac_10](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/mac_10.png)

---
<br>

6. Lorsque l'installation est terminée, redémarrer ATOM tel qu'indiqué.

<br>

![mac_11](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/mac_11.png)

---
<br>

Voilà, PlatformIO est installé, vous pouvez passer à la section [Utilisation](#utilisation) pour commencer à utiliser le logiciel.

---
<br>

### Windows

1. Télécharger l'application ATOM : https://atom.io 

<br>

![win_03](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/win_3.png)

---
<br>

2. Installer et lancer l'application ATOM 

<br>

![win_04](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/win_4.png)

---
<br>

3. Ouvrir l'onglet "Settings" dans le menu "File" d'ATOM

<br>

![mac_06](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/win_6.png)

---
<br>

4. Dans l'onglet "install", rechercher le module "platform-ide" et installer-le.

<br>

![mac_07](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/win_7.png)

---
<br>

5. L'installation prend un bon moment, attendez que le toutes les dépendances soient installées.

> Il se peut que l'installation vous demande d'installer "CLANG" si c'est le cas, référez-vous à la section [Installation CLANG](#installation-clang)

<br>

![mac_10](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/mac_10.png)

---
<br>

6. Lorsque l'installation est terminé, redémarrer ATOM tel qu'indiqué.

<br>

![win_12](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/win_12.png)

---
<br>

Voilà, PlatformIO est installé, vous pouvez passer à la section [Utilisation](#utilisation) pour commencé à utilisé le logiciel.

---
<br>


## Installation PlatformIO - ATOM

Cette sous-section présente l'installation de platformIO sous les environnements [MacOSX](#macosx) ainsi que [Windows](#windows). Dans ce guide nous présentons les instructions qui sont disponibles à l’adresse suivante : https://platformio.org/install/ide?install=atom. 

> Il est à noter que le logiciel est disponible sur les postes de l’université

### MacOSX

1. Télécharger l'application ATOM : https://atom.io 

<br>

![mac_01](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/mac_01.png)

---
<br>

2. Lancer l'application ATOM (accepter d'ouvrir l'application)

<br>

![mac_02](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/mac_02.png)

---
<br>

3. Ouvrir l'onglet "Preferences" dans la barre menu d'ATOM

<br>

![mac_07](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/mac_07.png)

---
<br>

4. Dans l'onglet "install", recherche le module "platform-ide" et installez-le.

<br>

![mac_09](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/mac_09.png)

---
<br>

5. L'installation prend un bon moment, attendez que le toutes les dépendances soient installées.

> Il se peut que l'installation vous demande d'installer "CLANG" si c'est le cas, référez-vous à la section [Installation CLANG](#installation-clang)


<br>

![mac_10](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/mac_10.png)

---
<br>

6. Lorsque l'installation est terminée, redémarrer ATOM tel qu'indiqué.

<br>

![mac_11](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/mac_11.png)

---
<br>

Voilà, PlatformIO est installé, vous pouvez passer à la section [Utilisation](#utilisation) pour commencer à utiliser le logiciel.

---
<br>

### Windows

1. Télécharger l'application ATOM : https://atom.io 

<br>

![win_03](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/win_3.png)

---
<br>

2. Installer et lancer l'application ATOM 

<br>

![win_04](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/win_4.png)

---
<br>

3. Ouvrir l'onglet "Settings" dans le menu "File" d'ATOM

<br>

![mac_06](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/win_6.png)

---
<br>

4. Dans l'onglet "install", rechercher le module "platform-ide" et installer-le.

<br>

![mac_07](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/win_7.png)

---
<br>

5. L'installation prend un bon moment, attendez que le toutes les dépendances soient installées.

> Il se peut que l'installation vous demande d'installer "CLANG" si c'est le cas, référez-vous à la section [Installation CLANG](#installation-clang)

<br>

![mac_10](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/mac_10.png)

---
<br>

6. Lorsque l'installation est terminé, redémarrer ATOM tel qu'indiqué.

<br>

![win_12](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/win_12.png)

---
<br>

Voilà, PlatformIO est installé, vous pouvez passer à la section [Utilisation](#utilisation) pour commencé à utilisé le logiciel.

---
<br>

### Installation CLANG

Il se peut que CLANG ne soit pas installer sur votre système. Cette section présente la démarche à suivre pour l'installer. Il est important de noter que cette installation est seulement nécessaire si l'installation de PlatformIO (dans les sections précédentes) vous demande de l'installer. Vous devriez donc avoir vu une boite de texte vous demandant d'installer CLANG. Voici la procédure pour procédé à l'installation.

1. Installer CLANG sur votre systeme.
<br>

![win_8](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/win_8.png)

---
<br>

2. Cela vous ouvrira un navigateur dans lequel vous devrez choisir le bon logiciel en fonction de votre système d'exploitation (windows 64 bit ou MacOSX).
<br>

![win_9](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/win_9.png)
---
<br>

3. Procédé à l'installation
<br>

![win_10](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/win_10.png)
---
<br>

4. Un invite de commande apparaîtra, sélectionner la et appuyer sur la toucher "entrer" tel qu'indiquer.
<br>

![win_11](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/win_11.png)
---
<br>

5. Voilà, CLANG est installé sur votre système, vous pouvez continuer l'installation de platformIO. 
 
<br>


## Utilisation

Maintenant que platformIO est fonctionnel sur votre poste informatique, cette section vous présenteras comment utiliser PlatformIO pour faire la [création d'un projet](#creéation-dun-projet) et [programmer votre Arduino](#programmation-de-larduino-mega-2560). Un sommaire des [fonctionnalités de platformIO](#fonctionnalités-de-PlatformIO) est également présenté par la suite.

<br>

### Création d'un projet

1. Sélectionner l'icône "Home" dans la barre d'outils.

![pio_home](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/pio_home.png)

---
<br>

2. Sélectionner "New project" ainsi que le type de votre carte (Arduino 2560), puis créer le projet.

![pio_projet](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/pio_projet.png)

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

### Programmation de l'Arduino mega 2560

Maintenant que vous avez un projet fonctionnel, vous pouvez programmer votre Arduino. Voici les étapes:

1. Sélectionner l'icône "Build", vous devriez voir le mot "success" en vert dans la nouvelle boite d'affichage.

![pio_build](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/pio_build.png)

---
<br>

2. Sélectionner l'icône "Upload" pour envoyer votre code sur l'Arduino.

![pio_upload](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/pio_upload.png)

---
<br>

Votre programme devrais être en fonction sur votre Arduino.

### Fonctionnalités de PlatformIO

* Vous pouvez ouvrir un terminal à même le logiciel. Pour ce faire, sélectionner l'icône "Terminal" dans la barre à outils. 

![pio_terminal](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/pio_terminal.png)

---
<br>

* Vous pouvez également ouvrir un moniteur sériel. Celui-ci vous permet de lire la communication provenant de votre Arduino. Cet outils est couramment utilisé pour déterminer votre code. Pour ce faire, sélectionner l'icône "Serial monitor" dans la barre à outils. Il est important de bien ajuster les paramètres de connexions en fonction de votre système. Par défaut le baud rate est de 9600.

![pio_monitor](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/pio_monitor.png)

---
<br>

## Utilisation la librairie libRobus

Cette section présente un guide pour utiliser la librairie libRobus dans votre projet. Assurez-vous d'avoir bien [installer PlatformIO](#installation) ainsi que de maîtriser son [utilisation](#utilisation) avant de commencer les étapes qui suivent.

<br>

1. Télécharger la librairie [libRobus](https://github.com/JeanSlauzon/LibRobus)

![lib_download](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/lib_download.png)

---
<br>

2. Décompresser le fichier téléchargé

---
<br>

3. Copier le repertoire LibRobus dans  le répertoire `lib` de votre projet (vous pouvez simplement faire un "drag and drop"). 

![lib_setup](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/lib_setup.png)

---
<br>

4. Voilà, vous pouvez vous référer à la section [librairie](https://github.com/JeanSlauzon/LibRobus/wiki/Librairie-libRobus) pour plus d'information sur les fonctions de la libraire.