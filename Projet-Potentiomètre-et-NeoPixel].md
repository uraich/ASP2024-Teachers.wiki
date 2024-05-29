# Un petit projet
Dans ce petit projet, nous souhaitons lire le capteur analogique (potentiomètre) et afficher le résultat sur l'anneau LED RGB. Pour ce faire, nous allons diviser les valeurs possibles de l'ADC en 7 tranches et allumer une LED en fonction de la tranche dans laquelle tombe la valeur. Puisque nous pouvons obtenir des valeurs comprises entre 0 et 4096, la première tranche sera 0 .. 585 (4096/7). Si nous faisons cela pour chaque tranche dont la plus élevée sera 3510 .. 4095.

Tout d’abord, imprimez le numéro de LED pour le niveau de signal lu à partir du curseur. Déplacez le curseur et assurez-vous que vous obtenez le bon numéro de LED.

Allumez ensuite la LED que vous avez trouvée avec une seule couleur, par exemple le rouge.

Les niveaux de signal sont souvent représentés en couleurs, où les couleurs « froides » représentent des valeurs faibles et les couleurs « chaudes » représentent des valeurs élevées.

On peut alors attribuer une couleur différente à chaque LED, car l'éclairage de la LED dépend du niveau de signal atteint. Nous utilisons uniquement les couleurs de base :

* bleu
* cyan
* vert
* jaune
* magenta
* rouge
* blanc

La LED du haut (niveau de signal le plus bas) aura donc la couleur bleue, tandis que la LED du milieu (niveau de signal le plus élevé) deviendra blanche. Allumez la LED avec la couleur correspondant au niveau du signal.

Voici la description de l'exercice :  [un petit projet.](Exercices#un-petit-projet)