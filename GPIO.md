# Accès hardware, les pins General Purpose Input Output (GPIO).

## Exécuter les programmes sur le PC
Jusqu'à présent, tous les programmes que nous avons écrits peuvent être exécutés sur l'ESP32 mais aussi sur le PC. Assurez-vous d'importer "time" et non "utime" et de ne pas utiliser sleep_ms, mais d'utiliser sleep à la place. Alors... au lieu de sleep_ms(100), utilisez sleep(0.1) et vous pourrez exécuter les programmes sur votre PC avec

    python3 nom_de_votre_programme.py

S'il vous plaît, essayez-le.

## Accéder au hardware
La connexion des signaux d'entrée ou de sortie numériques s'effectue via des broches d'entrée-sortie à usage général (GPIO). Ces broches peuvent être programmées pour émettre (contrôler) un niveau de signal ou pour entrer (acquérir) un niveau de signal.

La carte de base et l'arrière de la carte CPU ressemblent à ceci (les broches du CPU ESP32 sont reflétées par rapport à la carte de base) :

| La carte triple base 	| Face arrière de la carte  ESP32 CPU|
|:---------------------:|:-------------------------------:|
| ![triple base](images/tripleBase.png) | ![esp32 back](images/esp32_back.png) |
