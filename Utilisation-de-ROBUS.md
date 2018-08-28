Cette section présente les informations de base nécessaire pour contrôler sont robot avec la libraire LibRobus. Ceci est un guide générique qui utilise des fonctions de la librairie LibRobus qui sont présentées dans la section [Librarie libRobus](https://github.com/JeanSlauzon/LibRobus/wiki/Librairie-libRobus). Cette section est séparée dans les sous-sections suivantes : 

* [Première utilisation](#première-utilisation)
* [Déplacement](#déplacement)
* [Asservissement](#asservissement)
* [Moteurs](#moteurs)
* [Pont en H](#pont-en-h)
* [Signaux de contrôle PWM](#signaux-de-contrôle-pwm)


## Première utilisation

Lorsque vous avez terminé de faire l'assemblage de votre plateforme robotique, vous pouvez commencer à faire les premiers tests avec celle-ci. Cette section présente le déploiement ainsi que l'utilisation du code de test (LIEN VERS CODE DE TEST). Ce code permet de tester les fonctionnalités de base de votre robot tout en vous permettant de vous familiariser avec celui-ci.

### Déploiement du code de test

Voici la séquence à suivre pour deployer le code de test sur votre Arduino. Pour l'utilisation de PlatformIO, vous référer à la section [utilisation platformIO](https://github.com/JeanSlauzon/LibRobus/wiki/Environnement-de-d%C3%A9veloppement-logiciel-PlatformIO#utilisation).

* Télécharger le code de test (Lien vers code de test). 
* Avec platformIO ce créer un projet vierge (le nom du projet n'est pas important).
* Compiler un première fois le projet vide («Build»).
* Avec votre navigateur de fichier, allez dans le repertoire de ce nouveau projet.
* Activé la vue des fichier caché (Sequennce win et mac).
* Aller dans le répertoire cache.
* Glisser le code de test dans le répertoire (assurez-vous d'écrasé celui déjà existant).
* Retourner sur platformIO et appuyé sur le bouton «upload».

Voilà, le code de test est présentement sur votre Arduino. Vous pouvez passé à la prochaine section pour tester votre robot.




### Utilisation du code de test

Premièrement, vous devez ouvrir un moniteur série (lien vers image prise de courant) et choisir le port correspondant à votre Arduino ainsi que la bonne vitesse de transmission (9600). Cela vous permettra de voir les sorties de l'Arduino. À chaque seconde l'état de plusieurs capteurs de robus est transmis sur ce port vous permettant ainsi de valider leur fonctionnement. Les encodeurs devraient rester à 0 tant que votre robot ne ce déplace pas. !!! Important si vous ne voyer aucun message dans le moniteur sériel ces probablement parce que ce n'est pas le bon logiciel qui à été télévisé sur votre Arduino. Retourner à la section précédente et réessayer.

>Le programme peut être redémarré à tout moment en appuyant sur le bouton "reset" de la carte Arduino X. Cela redémarre l'Arduino.

Par la suite, vous allez tester les moteurs, leurs directions, leurs encodeurs ainsi que les pare-choc. 

* En appuyant sur le par-choc arrière, le robot devrait ce déplacer vers l'avant pendant 1/4 de seconde. L'état des encodeurs sur le port série (visualisé par le moniteur série) devraient avoir changé (puisque les moteurs ne sont pas asservis, il est normal que les valeurs d'encodeur soient différentes, voir section [asservissement](#asservissement).). 

* En appuyant sur le par-choc avant, le robot devrait ce déplacer vers l'arrière.

* En appuyant sur le par-choc de gauche, le robot devrait tourner dans le sens anti-horaire.

* En appuyant sur le par-choc de droite, le robot devrait tourner dans le sens horaire.


Avant de programmer vos propres codes, il est important de s'assurer que les tests ci-dessus fonctionnes bien.


## Déplacement

Lorsque votre plateforme est montée et que vous avez fait rouler le code de test, vous pouvez faire un programme utilisant l'instruction de contrôle des moteurs, [MOTOR_SetSpeed()](https://github.com/JeanSlauzon/LibRobus/wiki/Librairie-libRobus#contrôle-des-moteurs). 

Cependant, si vous désirez que votre robot se déplace en ligne droite, ou encore effectue des virages précis, vous aurez besoin d'utiliser les encodeurs pour asservir votre robot.

## Asservissement

Dans le cadre du projet, l'asservissement des moteurs est essentiel si vous désiré être en mesure de bien contrôler votre robot. Comme vous le constaterez rapidement, deux moteurs du même modèle sont tout de même différents. Cela peu avoir un impact significatif sur les déplacements du robot. En démarrant les deux moteurs à 100% de leur puissance, il est probable qu’ils ne tournent pas à la même vitesse, et que Robus ne se déplace pas en ligne droite. Pour corriger la situation, vous pouvez utiliser des encodeurs de roue. Utilisez l’instruction [ENCODER_Read()](https://github.com/JeanSlauzon/LibRobus/wiki/Librairie-libRobus#contrôle-des-encodeurs-des-moteurs) dans une boucle (n’oubliez pas d’insérer une pause entre les appels) afin de connaître le nombre de pulses observés entre les appels à cette fonction. Ce nombre est proportionnel à la distance parcourue. En appelant la fonction à intervalle régulier, vous aurez donc une mesure proportionnelle à la vitesse de la roue. Vous pourrez donc corriger la puissance d’une des roues afin que les deux tournent à une vitesse semblable. 

## Moteurs

Les moteurs utilisés en robotique mobile sont généralement des [moteurs DC](https://github.com/JeanSlauzon/LibRobus/wiki/Documentation-matérielle#moteur-dc) . Ils fonctionnent avec une tension fixe (par exemple 12V), et ont également une vitesse fixe qu’il est possible de contrôler. Selon leur puissance, ils peuvent drainer beaucoup de courant. Sur votre robot, les moteurs seront probablement la principale cause de drainage de la batterie, puisqu’ils peuvent consommer plusieurs centaines de mA. 

>Évitez de choisir un modèle surpassant vos besoins en puissance puisque cela pourrait entraîner des difficultés de design supplémentaires, principalement au niveau de la capacité des piles, et également au niveau de la structure mécanique si vous changez votre source d’alimentation pour une grosse batterie.

## Pont en H

Tel que mentionné précédemment, les moteurs consomment des gros courants (ceux sur Robus consomme dans l’ordre de la centaine de mA). Hors, les sorties d’un microcontrôleur ne peuvent jamais fournir plus que quelques mA. De plus, rares sont les moteurs dont la tension d’alimentation est égale à la tension des sorties du microcontrôleur. Il faut donc se munir d’un dispositif qui joue le rôle d’un amplificateur et qui transforme un signal de faible puissance en un signal semblable avec la bonne tension et pouvant fournir un plus grand courant. C'est le rôle du pont en H.

Un pont en H permet de fournir une grande puissance dans plusieurs configurations différentes. Cela est notament utile pour permettre au moteur de tourner dans les deux sens a pleine capacité. Le schéma suivant montre un exemple de pont en H. En fermant simultanément deux interrupteurs, le courant passe dans un sens. En fermant les autres interrupteurs, le courant passera en sens inverse, et le moteur tournera également en sens inverse. Il faut s'assurer que les interrupteurs d’un même côté ne soient pas activés en même temps, cela causerait un court-circuit.


![Pont-h](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/pont_h.png)



## Signaux de contrôle PWM

Tel que mentionné dans la section Pont en H, les moteurs utilisés sont des moteurs DC qui ont souvent une vitesse unique. Il est cependant possible de contrôler leur puissance (et donc leur vitesse de rotation) en utilisant des signaux de contrôle, comme un PWM (pulse width modulation – modulation par largeur de pulse). Ces signaux sont des ondes carrées à fréquence constante (environ 20kHz, pour être inaudible), mais dont le rapport de cycle varie. Voici un exemple de quelques signaux de PWM avec des rapports de cycle différents.


![Pwm](https://github.com/JeanSlauzon/LibRobus/blob/master/Docs/Images/pwm.png)

Ces signaux de contrôle permettent de mettre en marche les moteurs et de les arrêter relativement rapidement. Ainsi, on contrôle la puissance moyenne du moteur et donc sa vitesse. 

Ces signaux sont produits par la carte Arduino X et ils fonctionnent par paire. Si on commande au moteur une vitesse d’avant, un des signaux sera un PWM, et l’autre sera à zéro. En inversant le signe de la commande de vitesse, les signaux seront inversés. Pour démarrer ces signaux, il suffit d’utiliser les fonctions de LibRobus pour contrôler les moteurs.