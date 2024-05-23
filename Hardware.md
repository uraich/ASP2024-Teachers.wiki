# La carte CPU
Afin de lire les capteurs et de contrôler les actionneurs, il faut écrire des programmes qui sont exécutés par un microcontrôleur. Nous utiliserons le microcontrôleur Espressif ESP32 et le langage (Micro)Python, qui est un langage informatique interprété de haut niveau. Comme il est particulièrement facile à apprendre, il est bien adapté à cet atelier. Les langages interprétées nécessitent un interpréteur installé sur la carte microcontrôleur. L'élément le plus important de notre système de laboratoire est donc la carte **CPU** (**C**entral **P**rocessing **U**nit) dont l'élément principal est le microcontrôleur. Cette puce fournit non seulement le processeur mais aussi la **RAM** (**R**andom **A**ccess **M**emory) dans laquelle seront chargés les programmes, et la mémoire flash, contenant l'interpréteur MicroPython. De plus on retrouve une série d'interfaces permettant de connecter facilement les capteurs et actionneurs, ainsi que des interfaces WiFi et BlueTooth pour l'accès au réseau. La carte CPU fournit également une LED (**L**ight **E**mmitting **D**iode) programmable par l'utilisateur que nous utiliserons afin de comprendre comment les appareils externes peuvent être contrôlés.

![esp32V1.png](images/esp32V1.png)

En bas à droite de la photo, vous voyez 2 LEDs. Celui du bas marqué "ON" (à l'envers) indique si la carte est alimentée, celui du haut est programmable par l'utilisateur. Il y a un bouton poussoir marqué RST, qui réinitialise l'ESP32.

Le brochage de la carte CPU ainsi que les noms du mini bus WeMos D1 (voir ci-dessous) sont indiqués sur ce schéma.

![ESP32WROOM pinout](images/esp32_wroom32_pinout.png)  

## Le fond de panier
En plus de la carte microcontrôleur, nous disposons d'une série de dispositifs externes :
* un simple interrupteur à bouton-poussoir, simulant les signaux d'entrée numériques
* un anneau LED RVB
* un potentiomètre 10 k&Oméga; simulant des signaux analogiques

Afin de connecter ces appareils à la carte microcontrôleur, un système de bus (WeMos D1 mini) est utilisé offrant 3 emplacements pour la carte CPU et 2 cartes externes (shields). Les cartes peuvent également être empilés verticalement, offrant ainsi plus d'emplacements pour les cartes d'extension.

![tripler base](images/triple_base.png)

La photo ci-dessous montre la carte de base avec la carte CPU à gauche et le bouton-poussoir à droite.

![mounted_backplane.png](images/mounted_backplane.png)