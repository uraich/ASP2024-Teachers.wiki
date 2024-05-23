# La carte CPU
Afin de lire les capteurs et de contrôler les actionneurs, il faut écrire des programmes qui sont exécutés par un microcontrôleur. Nous utiliserons le microcontrôleur Espressif ESP32 et le langage (Micro)Python, qui est un langage informatique interprété de haut niveau. Comme il est particulièrement facile à apprendre, il est bien adapté à cet atelier. Les langages interprétées nécessitent un interpréteur installé sur la carte microcontrôleur. L'élément le plus important de notre système de laboratoire est donc la carte **CPU** (**C**entral **P**rocessing **U**nit) dont l'élément principal est le microcontrôleur. Cette puce fournit non seulement le processeur mais aussi la **RAM** (**R**andom **A**ccess **M**emory) dans laquelle seront chargés les programmes, et la mémoire flash, contenant l'interpréteur MicroPython. De plus on retrouve une série d'interfaces permettant de connecter facilement les capteurs et actionneurs, ainsi que des interfaces WiFi et BlueTooth pour l'accès au réseau. La carte CPU fournit également une LED (**L**ight **E**mmitting **D**iode) programmable par l'utilisateur que nous utiliserons afin de comprendre comment les appareils externes peuvent être contrôlés.

![esp32V1.png](images/esp32V1.png)

En bas à droite de la photo, vous voyez 2 LEDs. Celui du bas marqué "ON" (à l'envers) indique si la carte est alimentée, celui du haut est celui programmable par l'utilisateur. Il y a un bouton poussoir marqué RST, qui réinitialise l'ESP32.

Le brochage de la carte CPU ainsi que les noms du mini bus WeMos D1 (voir ci-dessous) sont indiqués sur ce schéma.

![tripler base](images/triple_base.png)