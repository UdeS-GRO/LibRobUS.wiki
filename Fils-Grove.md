Le standard Grove, de Seeedstudio, est de base un connecteur propriétaire à quatre broches.

Les deux premières sont des entrées/sorties (fil jaune et fil blanc).<br>
La 3e est un +3.3V ou +5V (fil rouge).<br>
La 4e broche est la masse (fil noir).

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/01-Connecteurs_Grove.jpg" width="300">
<br>

Vous pouvez donc alimenter et communiquer avec votre senseur à l'aide d'un seul fil.

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/02-FilGrove.jpg" width="300">
<br>

Les fils sont aussi de nature propriétaire. Il faut donc les acheter pré-assemblé chez les revendeurs, comme par exemple Seeedstudio, Robotshop ou même Digi-Key.

## Fabriquer un fil Grove pour un senseur qui n'est pas Grove

Vous allez devoir fabriquer votre propre fil si vous désirez connecter votre senseur non-Grove sur un connecteur Grove. Commencez avec un fil Grove coupé en deux. Vous aurez un connecteur Grove à un bout et 4 fils à l'autre bout.

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/03-Demi-filGrove.jpg" width="300">
<br>

Coupez-vous 4 fils multi-brins de la longueur que vous désirez et de la même couleur que les fils Grove.

Dénudez le bout des fils du connecteur Grove et un des bout de vos fils. À l'aide d'un fer à souder et d'étain, étamez (imbibez d'étain) le bout des fils.

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/04-Filsetames.jpg">
<br>

Placez les deux bouts face à face, collez-les et chauffez le tout à l'aide d'un fer à souder. L'étain contenu dans les fils va se liquéfier. Tenez les fils collés ensemble jusqu'à ce que l'étain refroidisse. Si vous en avez, vous pouvez pré-insérer un bout de tube thermorétractable dans votre fil. Assurez-vous qu'il ne soit pas chauffé par le fer lors de la soudure.

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/05-Souderfilsensemble.jpg">
<br>

Maintenant que votre soudure est terminée, il faut la protéger contre les courts-circuits. Vous pouvez utiliser du tube thermo-rétractable ou du ruban électrique pour couvrir la soudure.

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/06-Apreslasoudure.jpg">
<br>

Votre première soudure est terminée. Plus que trois autres.

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/07-Soudureterminee.jpg" width="500">
<br>

À titre d'exemple, nous allons maintenant ajouter un connecteur molex à l'autre bout du fil. Il s'agit d'un connecteur beige comme ceux que l'on retrouve sur la majorité des senseurs de couleur prêtés par le département. Vous allez attacher un petit "crimp" au bout de votre fil qui s'insérera ensuite dans le connecteur molex.

Pour fixer le "crimp", il vous faut la pince à sertir appropriée. Vous en avez une en libre-service dans le laboratoire **C1-3018**.

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/08-Pinceetcrimp.jpg" width="600">
<br>

Le crimp comporte deux bagues en "C". Dénudez seulement assez de fil pour la 1ère bague. La 2e bague doit enserrer la gaine du fil. Placez le fil dans le crimp tel que montré dans l'image ci-dessous.

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/09-Fildanscrimp.jpg">
<br>
 
Placez la partie des deux bagues dans la mâchoire de la pince. Le fil doit sortir du côté de la pince qui comporte des chiffres (20-24-28; ces chiffres indiquent quelle mâchoire utiliser en fonction du calibre de votre fil). Serrez bien.

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/10-Crimperletout.jpg">
<br>

Vérifier votre crimp. La 1ère bague doit enserrer uniquement le fil dénudé. Le contact électrique sera mauvais si une partie de la gaine se trouve coincée dans la 1ère bague. La 2e bague doit tenir uniquement la gaine de plastique.

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/11-Boncrimp.jpg">
<br>

Insérez le tout dans le connecteur Molex. Il y a une petite dent sur le côté opposé du crimp. Cette dent, lorsqu'enlignée avec la fente présente sur un des côtés du Molex, empêche le crimp de ressortir du connecteur.

<img src="https://github.com/UdeS-GRO/LibRobUS-docs/blob/master/Images/12-InsererdansMolex.jpg">
<br>
