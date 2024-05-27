# Accès hardware, les pins General Purpose Input Output (GPIO).

## Exécuter les programmes sur le PC
Jusqu'à présent, tous les programmes que nous avons écrits peuvent être exécutés sur l'ESP32 mais aussi sur le PC. Assurez-vous d'importer "time" et non "utime" et de ne pas utiliser sleep_ms, mais d'utiliser sleep à la place. Alors... au lieu de sleep_ms(100), utilisez sleep(0.1) et vous pourrez exécuter les programmes sur votre PC avec

    python3 nom_de_votre_programme.py

S'il vous plaît, essayez-le.

## Accéder au hardware
La connexion des signaux d'entrée ou de sortie numériques s'effectue via des broches d'entrée-sortie à usage général (GPIO). Ces broches peuvent être programmées pour émettre (contrôler) un niveau de signal ou pour entrer (acquérir) un niveau de signal.

La carte de base et l'arrière de la carte CPU ressemblent à ceci (les broches du CPU ESP32 sont reflétées par rapport à la carte de base) :

| La carte triple base 	| Face arrière de la carte  ESP32 CPU|

Le schéma de circuit pour la connexion du bouton-poussoir à la ligne GPIO ESP32 devrait ressembler à ceci :

![switch](images/switch.png)


|:---------------------:|:-------------------------------:|
| ![triple base](images/tripleBase.png) | ![esp32 back](images/esp32_back.png) |

Comme vous pouvez le voir, les broches de la carte triple base sont marquées comme celles de la carte ESP32 CPU. Veuillez noter que les broches de la carte CPU sont en miroir.

| Colonne de gauche sur triple base | Colonne de gauche sur la carte CPU (GPIO) | Colonne de droite sur triple base |  Colonne de droite sur la carte CPU (GPIO) |
|:--------------------------:|:--------------------------------:|:---------------------------:|:--------------------------------:|
| RST |  (Reset) |	RST |	Tx |	TXD |
| A0  | (ADC)	 | SVP (IO36) |	Rx |	RXD |
| D0 | IO26	 | D1 |	IO22 |
| D5 |	IO18	 | D2 |	IO21 |
| D5 |	IO19	 | D3 |	IO17 |
| D7 |	IO23	| D4 |	IO16 |  
| D8 |	IO5	| GND |	GND |  
| 3V3 |	3.3V	| 5V |	VCC |

Dans le tableau ci-dessus, les numéros IO correspondent aux numéros GPIO. Comme vous pouvez le constater, 10 lignes GPIO de ce type sont à votre disposition. La plupart de ces lignes peuvent être réaffectées à différentes fonctions. Ils peuvent être utilisés comme ligne série (3 ports série) comme ports I2C (2 interfaces hardware) ou comme ports SPI ou mappés sur des convertisseurs analogique-numérique (ADC) ou numérique-analogique (DAC). Au cours du cours, nous verrons comment reprogrammer le GPIO 36 (SVP) pour utiliser l'ADC. Le CPU dispose d'une LED programmable par l'utilisateur connectée au GPIO 2.

## Accès à la LED programmable par l'utilisateur
Afin de comprendre comment accéder à la ligne GPIO, nous devons consulter la documentation MicroPython. Sélectionnez Référence rapide pour l'ESP32 et recherchez [Pins and GPIO](https://docs.micropython.org/en/latest/esp32/quickref.html#pins-and-gpio).

Le schéma de principe de la connexion des LED ressemble à ceci :

![LED circuit](images/led.png)

Lorsque le niveau de sortie sur GPIO 2 est à la masse, alors il n'y a aucune tension aux bornes de la LED et de la résistance. La LED est éteinte. Si GPIO 2 est à un niveau élevé, alors il y a une tension de 3,3 V aux bornes de la LED et la résistance et la LED s'allument. La résistance de 330 Ω limite le courant traversant la LED à 10 mA.

    from machine import Pin
    from time import sleep
    led = Pin(2,Pin.OUT) # la led est connectée au GPIO 2 et c'est une ligne de sortie
    led.on()             # allume la LED
    sleep(2)             # la garde allumé pendant 2 s
    led.off()            # et l'éteint à nouveau.

Au lieu des fonctions on() et off(), vous pouvez également utiliser

    led.value(1)         # switches the LED on
    led.value(0)         # switches it off

## Lire un interrupteur
Alors que pour les exercices précédents ainsi que pour la programmation de la LED utilisateur nous n'avions besoin que de la carte CPU, le bouton poussoir est situé sur une seconde carte (parfois aussi appelée "shield"). Si vous regardez très très attentivement l'arrière de la carte, vous verrez peut-être qu'il y a un pont entre le point de soudure D3 (GPIO 17) et le point du milieu. Cela signifie que le bouton poussoir est connecté au GPIO 17 par défaut. Couper ce pont et créer un pont de soudure de D1 .. D7 à un point central permet de reconfigurer le bouton poussoir et de l'utiliser sur une ligne GPIO différente.

| Bouton poussoir face avant | Bouton poussoir face arrière |
|:-----------------:|:----------------:|
| ![push button front](images/push_button.png) | ![push button back](images/push_button_back.png) |

Vous pouvez cependant constater qu'il n'y a pas de résistance (pull-up) sur la carte du bouton-poussoir. En fait, nous pouvons connecter une telle résistance pull-up par programme sur la ligne GPIO ESP32. 

Voici un script qui lit l'état du bouton-poussoir toutes les 100 ms et imprime le résultat :

    from machine import Pin
    from time import sleep_ms

    pb = Pin(17, Pin.IN, Pin.Pin.PULL_UP)   # configurer la ligne 17 en entrée avec pull-up
    while True:
        if pb.value() :                     # si on lit un état haut, le switch n'est pas enfoncé
            print("Push button is released")
        else:
            print("Push button is pressed")
        sleep_ms(100)

Je pense que nous sommes prêts pour une autre séance d'exercices [sur la programmation GPIO](Exercices#exercices-sur-le-led-utilisateur-de-la-carte-cpu)