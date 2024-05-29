# La chaîne LED couleur
La LED utilisée sur la carte LED LoLin RGB est très différente de celle que nous avons utilisée sur la carte CPU. En fait, la carte utilise une LED couleur WS2812B adressable en cascade. RGB signifie red, green, blue (rouge, vert, bleu). Il y a 3 très petites LED colorées avec des couleurs rouge, verte et bleue et en modifiant l'intensité de chaque LED, différentes couleurs peuvent être créées. Si toutes les composantes de couleur ont la même intensité, la couleur observée sera blanche. Si vous souhaitez connaître les détails du fonctionnement du WS282B, voici sa [fiche technique](https://cdn-shop.adafruit.com/datasheets/WS2812B.pdf).

Communiquer avec le WS2812B peut être assez complexe car le timing de communication doit être strictement respecté. Heureusement, les auteurs de MicroPython fournissent un pilote qui fait de l'utilisation du WS2812B un jeu d'enfant. Le pilote est une classe MicroPython appelée [NeoPixel](https://docs.micropython.org/en/latest/esp32/quickref.html#neopixel-and-apa106-driver). Voici un schéma de circuit montrant comment les LED WS2812B sont mises en cascade.

![ws2812 diagram](images/ws2812b_diagram.png)

Bien entendu, sur la carte LED RGB, il y a sept LEDs en cascade et non 3. Il existe en effet des chaînes de LEDs comportant plusieurs centaines de LEDs ainsi mises en cascade.

Voici à quoi ressemble la carte :
| carte LoLin RGB LED, face avant | carte LoLin RGB LED, face arrière |
|:---------------------------:|:--------------------------:|
| ![led ring front](images/lolin_led_ring_front.png) | ![LED ring back](images/lolin_ledRingBack.png) |

Malheureusement, LoLin a abandonné de fabriquer l'anneau LED et il ne peut plus être acheté. Cependant, un anneau LED similaire est disponible sans l'interface de bus WeMos D1. Cette carte peut être montée sur une carte prototype pour produire une carte similaire à celle de LoLin. Malheureusement l'adressage des LED est différent. La carte LoLin adresse ses LED dans le sens des aiguilles d'une montre, tandis que l'autre anneau de LED le fait dans le sens inverse des aiguilles d'une montre. Il n'est cependant pas difficile de contourner le problème en utilisant une [table de relocation](Exercices#une-table-de-relocalisation).

L'anneau LED monté sur la carte prototype ressemble à ceci :

| Proto RGB LED shield, face avant | Proto RGB LED shield, face arrière |
|:---------------------------:|:--------------------------:|
| ![proto led ring front](images/led_ring_front_small.png) | ![LED ring back](images/led_ring_back_small.png) |

La carte est pontée pour utiliser D0 ou GPIO 26 pour sa communication avec l'ESP32. Tout ce que le pilote NeoPixel a besoin de savoir, c'est le nombre de LEDs présentes dans l'anneau et la ligne GPIO à utiliser pour la communication. Les composantes de couleur rouge vert et bleu sont données sous forme de valeurs 8 bits et peuvent donc aller de 0 (éteint) à 255 (luminosité maximale),
Attention : le WS2812B est extrêmement lumineux et vous risquez même de vous abîmer les yeux en regardant directement dans la LED, réglée sur la luminosité maximale. Je recommande donc de ne pas utiliser de valeurs de luminosité supérieures à 32.

    from machine import Pin
    from neopixel import NeoPixel

    NO_OF_LEDS = 7
    pin = Pin(26,Pin.OUT)         # GPIO 26 est utilisé pour la  communication avec le WS2812B
    ws2812b = NeoPixel(pin,NO_OF_LEDS)
    ws2812b[0] = (32,0,0)         # Seule la composante de couleur rouge est mise. La LED numéro zéro s'allumera en rouge
    ws2812b.write()               # écrire la couleur sur la LED 0



