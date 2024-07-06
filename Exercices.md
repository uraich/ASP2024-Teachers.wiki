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
Au lieu de travailler sur la fenêtre shell, nous allons maintenant écrire un script Python (un petit programme). Pour que cela fonctionne, sélectionnez File -> New. Cela créera une fenêtre d'éditeur nommée "untitled". Enregistrez ce programme vide sur le disque de votre PC. Sélectionnez File -> Save as ..., sélectionnez "This computer", donnez-lui un nom de fichier (par exemple hello.py) et appuyez sur "OK". Le titre de la fenêtre devient hello.py.
Maintenant tapez, dans la fenêtre éditeur:

    print('Hello World!')

Enfin, exécutez le programme en appuyant sur le bouton vert avec le triangle blanc. Vous devriez voir « Hello World ! » imprimé dans la fenêtre du shell. Voici ce que vous devriez obtenir :

![hello world](images/helloWorld.png)

### Un peu d’Arithmétique
Attribuez 2 valeurs à 2 variables a et b. Calculez la somme, la différence, le produit et la division et imprimez les résultats. Commencez à attribuer des valeurs entières. Essayez la division entière et flottante.

Attribuez ensuite des valeurs flottantes et réessayez.

### Conditions
Attribuez à nouveau 2 valeurs à 2 variables a et b, a étant plus grand que b . Dans votre programme, vérifiez si a est égal, plus grand ou plus petit que b. Modifiez les valeurs que vous attribuez à a et b, avec b maintenant plus grand que a et réessayez.

Dans les cours, nous avons utilisé les conditions "<" et ">" pour savoir si la valeur de la variable a est plus grande, plus petite ou égale à la valeur de la variable b. Pouvez-vous modifier le programme en utilisant "<" et "!=" pour le savoir ?

Que se passe-t-il si vous testez :

    if a:
       print("yes")
    else:
       print("No")

Essayez ceci avec une variable affecté à zéro et une variable affecté à 7. Qu'en concluez-vous ?

### Boucles
Écrivez un script qui imprime « Hello World ! » pour toujours. Vous pouvez arrêter le programme avec le bouton rouge STOP.

Écrivez un programme qui affiche « Hello World ! » 7 fois. Faites cela en utilisant une boucle while et dans un deuxième programme, en utilisant une boucle for. Lequel des programmes est le plus élégant ?

** Trop facile? ** Calculer les nombres de Fibonacci

Les série de Fibonacci est défini comme suit :

    F(0) = 0
    F(1) = 1
    F(n) = F(n-1) + F(n-2)

Écrivez un programme qui imprime la série de nombres de Fibonacci pour n=10, n=20, n=30.
C'est la fin de la première séance d'exercices.

## Exercice sur les modules Python
### Les modules MicroPython
Modifiez le programme de boucle de telle sorte que "Hello World!" est imprimé seulement toutes les secondes. Importez le module "time" et mettez le programme en veille pendant 1 seconde après chaque instruction d'impression avec time.sleep(1).

Importez la fonction sin et la valeur de pi depuis le module mathématique

     from math import sin,pi

N'oubliez pas que la fonction sin prend ses valeurs en unités de radians. Les valeurs d'angle pour une période de sin complète seront comprises entre 0 .. 2*pi. Imprimez les angles et les valeurs de sin pour une période sin complète en utilisant 36 valeurs d'angle équidistantes. (x et sin(x)).

Créer et utiliser votre propre fonction
Créez une fonction sin_deg qui prend les angles en degrés au lieu de radians. Imprimez les angles et les valeurs sin pour 36 valeurs d'angle équidistantes.

Vous pouvez copier/coller le résultat dans une nouvelle fenêtre d'éditeur dans _**thonny**_ et les enregistrer dans un fichier sur le PC. Ensuite, vous pouvez tracer la fonction en utilisant _**gnuplot**_.

* exécuter guplot
* dans gnuplot entrez :

      plot "your_data_file.dat" with lines

![sin.png](images/gnuplot_sin.png)

** Trop facile? ** Calculer la parabole de lancement
Si ce qui précède est trop simple pour vous, vous pouvez essayer de calculer la parabole de lancement. Disons qu'une pierre est lancée à une vitesse de 30 m/s et un angle de 30° par rapport au sol. Calculez la trajectoire de la pierre jusqu'à ce qu'elle touche le sol. Vous pouvez définir une fonction trajectoire, en prenant comme paramètres la vitesse initiale, l'angle et la résolution temporelle pour lesquels vous souhaitez calculer les positions des pierres.

    v_hor = v_initial * cos(angle)
    v_ver = v_initial * sin(angle)
    x(t) = v_hor * t
    y(t) = v_ver * t - 1/2 * g * t**2

De cette façon, vous pouvez facilement calculer les trajectoires pour différents angles et différentes vitesses initiales.

![trajectories](images/trajectories.png)

tp_10 est la trajectoire à 10 degrés.

tp_45 est la trajectoire à 45 degrés.

Le tracé est effectué comme décrit ci-dessus. Lorsque vous tracez plusieurs fichiers de données, utilisez

     replot "data_file.dat" with lines

afin d'éviter de supprimer le tracé précédent.

### Améliorer le programme
Ce programme peut encore être amélioré en traçant le même nombre de points pour chaque parabole. Pour y parvenir, nous pouvons d’abord calculer la durée totale du vol jusqu’à ce que l’objet touche à nouveau le sol :

     vt = 1/2*g*t**2, v => 1/2*g*t, t= 2*v/g

Ensuite, nous calculons un nombre fixe de points (par exemple 50) pour chaque parabole dans une boucle for.

Ainsi, on voit facilement que pour un angle de 30° et 60° la distance parcourue est la même. Cela est également vrai pour 10° et 80° ou 20° et 70°.

![trajectories_V2](images/trajectories_V2.png)

## Exercices sur le LED utilisateur de la carte CPU
Écrivez un programme qui fait clignoter la LED programmable par l'utilisateur sur la carte CPU à une fréquence de 1 Hz (500 ms allumée, 500 ms éteinte)

Écrivez une fonction qui fait clignoter la LED une fois avec un délai passé en paramètre :

     def blink_once (delay) : 

Testez la fonction avec un programme principal qui l'appelle avec des délais différents.

Utilisez la fonction pour mettre en œuvre un programme qui fait clignoter un SOS : 3 impulsions courtes, suivies de 3 impulsions longues, suivies de 3 impulsions courtes, suivies d'une pause de 2 s. Vous pouvez utiliser un délai de 200 ms pour les impulsions courtes et de 700 ms pour les impulsions longues.

### Lecture du bouton poussoir
Écrire un programme qui lit l'état du bouton poussoir toutes les 100 ms et imprime son état (enfoncé ou relâché)

Améliorez le programme en imprimant l'état uniquement en cas de changement d'état.

**Trop facile? ** Changer l'intensité lumineuse de la LED à l'aide de PWM.

Écrivez un programme qui augmente linéairement l'intensité lumineuse de la LED programmable par l'utilisateur à l'aide de la modulation de largeur d'impulsion ([PWM](https://docs.micropython.org/en/latest/esp32/quickref.html#pwm-pulse-width-modulation )).

### Lecture d'un niveau de signal analogique à partir du potentiomètre linéaire
* Lisez la documentation du [pilote ADC](https://docs.micropython.org/en/latest/esp32/quickref.html#adc-analog-to-digital-conversion) dans le manuel MicroPython
* Connectez le potentiomètre à la base triple selon le tableau dans [Signaux analogiques] (signaux-analogiques#le-convertisseur-analogique-numérique)
* Créez un objet ADC et assurez-vous de régler l'atténuateur sur 11 dB
* Lisez la valeur du potentiomètre toutes les 100 ms et imprimez sa valeur brute de 12 bits
* Déplacez la glissière et observez les changements de valeur

### Contrôler l'anneau LED couleur
L'anneau LED se compose de 7 LEDs adressables et cascadables WS2812B. Chaque LED RGB se compose de 3 minuscules LEDs de couleur unique émettant une lumière rouge, verte et bleue. La couleur que vous voyez finalement est le mélange de ces composants de couleur. Le pilote MicroPython pour ce type de LED s'appelle NeoPixel. La couleur est définie comme un tuple avec trois intensités de composantes de couleur de 8 bits. 8 bits signifie que vous pouvez avoir des valeurs comprises entre 0 et 255. Étant donné que les LED sont extrêmement lumineuses, veuillez limiter les valeurs à 0..31.

Écrivez un programme essayant de découvrir à quelle LED physique correspond un numéro de LED. Où sur l'anneau LED se trouve LED0, LED1... ? Pour ce faire, allumez les LED une par une avec uniquement le composant de couleur rouge allumé. Le vert et le bleu sont mis à zéro.

### Une table de relocalisation
Créez une table de relocalisation _pixelMap_ telle que pixelMap[0] pointe vers la LED supérieure, pixelMap[1] pointe vers la première LED à droite, les LED suivantes sont adressées dans le sens des aiguilles d'une montre et pixelMap[6] pointe vers la LED centrale.

     from neopixel import NeoPixel
     neopixel = NeoPixel(Pin(26),7)     # ws2812 neopixel est connecté au GPIO 26 et dispose de 7 LEDs
     pixelMap = [0,5,4,3,2,1,6]         # pixelMap[0] pointe vers la LED physique avec l'adresse 0
                                        # pixelMap[1] pointe vers la LED physique avec l'adresse 5...
     neopixel(pixelMap[0]) = (0x1f,0,0) # mettre la LED supérieure au rouge

Bien entendu, la table de relocalisation de l'anneau LED sur la carte prototype sera différente de celle de la carte LoLin d'origine. Passer par le tableau résoudra cependant le problème de l'adressage différent des LED des deux cartes.

* Changez ensuite la couleur et utilisez la relocalisation pour allumer les LEDs dans le sens des aiguilles d'une montre avec la LED du haut en premier et la LED centrale en dernier. Essayez toutes les combinaisons de couleurs (31,0,0), (0,31,0), (0,0,31) mais aussi (31,31,0), (31,0,31)... Quelles couleurs est ce que vous obtenez?

Vous pouvez modifier davantage les couleurs en changeant les valeurs d'intensité. Par exemple : (12,27,5) Jouez en essayant de générer autant de couleurs différentes que vous le souhaitez.

Vous pouvez jeter un œil au petit projet ci-dessous et allumer les LED dans les couleurs requises par le projet.

## Un petit projet
Dans le cadre d'un petit projet, nous allons combiner la lecture de l'ADC et le contrôle de l'anneau LED RGB. Comme nous l'avons vu, l'ADC délivre des valeurs comprises entre 0 et 4095 (12 bits). On peut diviser cette plage en 7 tranches, correspondant aux 7 LEDs de l'anneau. Pour la tranche la plus basse, la LED supérieure sera allumée. Puis on fait le tour de l'anneau dans le sens des aiguilles d'une montre : la prochaine LED allumée sera à droite de la première. Pour la tranche la plus élevée, la LED du milieu sera allumée.

Dans une première version, écrivez un programme qui imprime le numéro de LED correspondant au niveau du signal sur le curseur. Assurez-vous d'obtenir une valeur comprise entre 0 et 7.

Allumez ensuite la LED que vous avez trouvée avec une seule couleur (par exemple vert)

Très souvent, la couleur indique le niveau du signal : Pour les niveaux de signal faibles, on utilise des couleurs « froides » (bleu, cyan) pour les niveaux plus élevés, nous utilisons des couleurs « chaudes » (magenta, rouge, blanc). La couleur de la LED du haut sera donc bleue, celle de la LED du milieu sera blanche.

Voici la séquence de couleurs :

| numero de LED |	couleur | composants de couleur (r,g,b) |
|:---------:|:-------:|:------------------------:|	 
| 1 |	blue |	(0,0,31) |
| 2 |	cyan |	(0,31,31) |
| 3 |	green |	trouvez |
| 4 |	yellow | les autres |
| 5 |	magenta	| couleurs |
| 6 |	red |	vous même |
| 0 |	white | |

Lors de l'éclairage de la LED, utilisez la couleur de la table des couleurs.	 

**Trop facile?** Programmer la roue chromatique

Écrivez un programme qui affiche toutes les couleurs de la roue chromatique sur les LEDs de l'anneau LED RVB. La couleur des LED passera lentement du rouge au jaune en passant par le vert… du magenta au rouge.

![color wheel](images/led_color_wheel.png)

