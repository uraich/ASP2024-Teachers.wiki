# La chaîne LED couleur
La LED utilisée sur la carte LED LoLin RGB est très différente de celle que nous avons utilisée sur la carte CPU. En fait, la carte utilise une LED couleur WS2812B adressable en cascade. RGB signifie red, green, blue (rouge, vert, bleu). Il y a 3 très petites LED colorées avec des couleurs rouge, verte et bleue et en modifiant l'intensité de chaque LED, différentes couleurs peuvent être créées. Si toutes les composantes de couleur ont la même intensité, la couleur observée sera blanche. Si vous souhaitez connaître les détails du fonctionnement du WS282B, voici sa [fiche technique](https://cdn-shop.adafruit.com/datasheets/WS2812B.pdf).

Communiquer avec le WS2812B peut être assez complexe car le timing de communication doit être strictement respecté. Heureusement, les auteurs de MicroPython fournissent un pilote qui fait de l'utilisation du WS2812B un jeu d'enfant. Le pilote est une classe MicroPython appelée [NeoPixel](https://docs.micropython.org/en/latest/esp32/quickref.html#neopixel-and-apa106-driver). Voici un schéma de circuit montrant comment les LED WS2812B sont mises en cascade.

![ws2812 diagram](images/ws2812b_diagram.png)

Bien entendu, sur la carte LED RGB, il y a sept LEDs en cascade et non 3. Il existe en effet des chaînes de LEDs comportant plusieurs centaines de LEDs ainsi mises en cascade.

Voici à quoi ressemble la carte :
| carte LoLin RGB LED, face avant | carte LoLin RGB LED, face arrière |
|:---------------------------:|:--------------------------:|
| ![led ring front](images/lolin_led_ring_front.png) | ![LED ring back](images/lolin_ledRingBack.png) |
