# Feuille d'exercices
## Exercices de programmation basique en Python

### Un peu de programmation
Connectez votre ESP32 au PC à l'aide du câble USB-C ou micro USB et démarrez Thonny. Localisez la fenêtre du shell et vérifiez si vous voyez le prompte du REPL ">>>". Sinon, essayez d'appuyer sur le touche Enter du clavier. Assurez-vous que la fenêtre shell a le focus d’entrée. Si cela ne fonctionne pas, appuyez sur le bouton STOP. Si cela ne résout pas non plus le problème, appuyez sur le bouton de reset de la carte CPU ESP32.

## Jouant avec REPL
* Imprimer "Hello World!"
* calculez 127,9 * 157,6 * 17,2 /(3,5*2\*\*4), 

2\*\*4 signifie 2 à la puissance 4. Vous pouvez d'abord essayer de calculer par exemple 2**4 séparément et vérifier que vous obtenez le résultat attendu
* Continuez l’expérimentation avec REPL

### Hello World
Au lieu de travailler sur la fenêtre shell, nous allons maintenant écrire un script Python (un petit programme). Pour que cela fonctionne, sélectionnez File -> New. Cela créera une fenêtre d'éditeur nommée <untitled>. Enregistrez ce programme vide sur le disque de votre PC. Sélectionnez File -> Save as ..., sélectionnez "This computer", donnez-lui un nom de fichier (par exemple hello.py) et appuyez sur "OK". Le titre de la fenêtre devient hello.py.
Maintenant tapez, dans la fenêtre éditeur:

    print('Hello World!')

Enfin, exécutez le programme en appuyant sur le bouton vert avec le triangle blanc. Vous devriez voir « Hello World ! » imprimé dans la fenêtre du shell. Voici ce que vous devriez obtenir :