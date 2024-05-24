# Les Modules Python et les Fonctions de Temps
Les bibliothèques Python sont organisées sous forme de modules contenant un certain nombre de fonctions et/ou de classes. Ces modules doivent être importés avant d'être utilisés. Vous pouvez soit importer le module complet, soit importer des fonctions ou des classes individuelles à utiliser.

A titre d'exemple, étudions le module _time_. En MicroPython le module s'appelle utime (pour micro-time) et il contient des fonctions permettant de retarder l'exécution d'un certain temps.

* sleep(t) met le programme en veille pendant t secondes
* sleep_ms(t) met le programme en veille pendant t ms

Si, dans notre programme qui affiche "Hello World!" nous voulons que le texte soit imprimé seulement toutes les secondes, nous pourrions le programmer comme suit :

    import utime             # import time fonctionnerait également
    for i in range(5):
        print("Hello World")
        utime.sleep(1)       # retarder l'exécution de 1 s, utime.sleep_ms(1000) ferait de même. sleep_ms n'est pas disponible dans CPython

L'autre option consiste à importer uniquement la fonction à utiliser :

    from utime import sleep_ms
    for i in range(5):
        print("Hello World!")
        sleep_ms(1000)        # notez que utime avant l'appel de sleep_ms a été omise

Afin de calculer sin(30 degrés), vous devez accéder à la fonction sin. La fonction sin prend cependant son paramètre en radians, de sorte que vous avez également besoin de la fonction radians, convertissant les valeurs de degrés en radians.

Voici comment procéder :

    from math import sin,radians
    print(sin(radians(30)))

## Écrire vos propres fonctions
Il est facilement possible d'écrire vos propres fonctions et de créer vos propres modules.

Imaginez que vous souhaitiez créer une fonction sin qui prend les angles en degrés plutôt qu'en radians. Appelons la fonction sin_deg(degrés). Il prendra les degrés en paramètre, convertira la valeur en radians et renverra le résultat sin, qui a été calculé avec la fonction sin de la bibliothèque mathématique. Vous pouvez définir une fonction avec le mot-clé _def_. Le corps de la fonction est à nouveau indenté, comme nous l'avons vu dans le cas des conditions ou des boucles :

    from math import sin,radians
    def sin_deg(degrees):
        rad = radians(degrees)
        return sin(rad)

Nous pouvons appeler cette fonction comme suit :

    angle = 30              # utiliser 30 degrés comme valeur de paramètre
    result = sin_deg(angle) # calcule le sin de l'angle en degrés, en utilisant notre propre fonction sin_deg
    print("sin(",angle,") = ",result)

## Tracer une fonction