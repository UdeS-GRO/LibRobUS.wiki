### Q: Mon ROBUS a un comportement imprévisible et surprenant, est-ce normal ?

R: Si l’alimentation fait défaut (surcharge, ou encore piles à plat), votre Robus risque d’avoir assez de courant pour exécuter certaines actions, mais des manques temporaires (par exemple, lorsqu’un servomoteur est activé) peuvent causer des pertes de données, ce qui pourrait résulter en un comportement aléatoire. L’alimentation cause plus de la moitié des problèmes avec Robus.

---
<br>
 
### Q: Mon ROBUS ne s’allume plus, que se passe-t-il ?

R: Il se peut que les batteries soient déchargées. Un bouton sur la batterie permet de visualiser le niveau de charge. Si la charges est basse (une barre ou moins), rechargez le bloc batterie avec le chargeur qui vous a été fourni.

---
<br>

### Q: Les batteries se vident très rapidement lorsque je mets mon ROBUS en marche. Qu’est-ce qui explique cette situation?

R: Il est possible que votre ROBUS consomme trop de courant. Essayez de limiter le courant consommé en optimisant vos circuits électriques et limitant le nombre de moteurs utilisés. N’oubliez pas : V=RI ! Les dispositifs semi-conducteurs comme les DELs et les transistors ne limitent pas le courant : utilisez-les en série avec des résistances ! Si vous avez branché une batterie de plus de 12V, la grosse diode D2 sur le Arduino-X "force" la batterie à ne pas dépasser 12V. D2 siphonnera l'énergie de la batterie jusqu'à ce qu'elle ne dépasse plus 12V.

---
<br>
