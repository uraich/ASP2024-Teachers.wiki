# Les premières programmes en Python
## Introduction
Il n’est pas possible de traverser le langage de programmation Python en seulement une heure. Nous n’apprendrons donc que les fonctionnalités absolument nécessaires aux exercices. Si vous souhaitez en savoir un peu plus, n'hésitez pas à consulter le [tutoriel Python](https://docs.python.org/fr/3/tutorial). Cela en vaut la peine !

## Affectations et quelques calculs simples
     a=b+c 
n'est **pas** une équation mathématique en Python. Il dit que la somme des valeurs b et c est affectée à la valeur a. Dans l'exemple ci-dessous, a obtient la valeur 5, b obtient la valeur 3. plus, moins, mult et div sont des variables qui prennent la somme, la différence, le produit et la division de 5 et 3. Comme vous pouvez le voir, a et b sont des valeurs entières. Il en va de même pour plus, moins et mult, car l'addition, la soustraction et la multiplication de valeurs entières donnent à nouveau des valeurs entières. La situation est différente pour la division, et Python attribue automatiquement une valeur flottante à div. Si vous insistez sur une division entière (qui donnerait 1), vous devez utiliser :

    div = a // b

Après avoir tapé le programme, enregistrez-le dans un fichier sur le PC (File -> Save as...). Appuyez ensuite sur le bouton vert pour l'exécuter.


![assignments](images/assignments.png)

## Types de variables

    a = 5           # attribuera la valeur entière 5 à la variable a. Le signe # indique un commentaire.
    a = 5.0         # attribuera également la valeur 5 à la variable a, mais cette fois ci a est une une variable à virgule flottante
    b = True        # ou False attribue une valeur booléenne (logique) à la variable b.
    s = "Hello"     # attribue la chaîne de caractères Hello à la variable s
    l = [1,2,3,4]   # l est une liste de nombres. Vous pouvez accéder aux éléments de la liste via un index commençant à 0. Donc... l[2] renverra 3
    t = (1,2,3,4)   # c'est un tuple. Les tuples sont similaires aux listes, mais ils sont immuables. Vous ne pouvez pas modifier les valeurs de leurs éléments

## Conditions
En programmation, vous devez souvent exécuter du code uniquement si une condition est vraie et parfois exécuter un autre code dans le cas contraire.

Une instruction Python conditionnelle typique ressemble à ceci :

    a=5
    b=3
    if a == 3:
        print("a and b are equal")
        print("They are still equal")
    elif a < b:
        print("a is smaller than b")
    else:
        print("a is bigger than c")

Les opérateurs de comparaison sont:

* < plus petit que, <= plus petit ou égal
* \> plus grand que, >= plus grand ou égal
* == égal # Attention: Une erreur typique est l'omission du deuxième "=", auquel cas vous obtenez une affectation au lieu d'une condition
* != différent

Comme vous pouvez le constater, le corps de la condition est en indentée. Toutes les instructions indentées suivant la condition seront exécutées si la condition est évaluée à True.

# Boucles
L’ordinateur est particulièrement efficace pour effectuer des tâches répétitives, des tâches que les humains trouvent ennuyeuses. Cela se fait avec des boucles. Par exemple nous pouvons demandé à l'ordinateur de vérifier en permanence l'état d'un signal et nous prévenir que si le signal a changé.

Il existe différents types de boucles. Ceux que nous utiliserons sont la boucle **while** qui s'exécute tant qu'une certaine condition est vraie et une boucle **for**, qui s'exécute un nombre de fois prédéterminé. Encore une fois, les instructions du corps de la boucle sont indentés. Bien sûr, vous pouvez créer une boucle dans une boucle, auquel cas le corps de la boucle externe sera indenté une fois tandis que le corps de la boucle interne sera indenté deux fois.

    while True:

        print("Hello")     # Cela imprimera Hello pour toujours

    a = 5
    while a > 0:
         print("Hello")
         a = a - 1          # Décrémenter a de 1, cela peut être abrégé par : a -= 1
                            # Il en va de même pour l'incrément : a = a + 1 ou a += 1

Question: Combien de fois Hello sera-t-il imprimé ?

    for i in range(5):          # range(x) crée une séquence de nombres commençant de 0 et allant jusqu'à, mais n'incluant pas x
        print("Hello")

Je suppose que nous sommes prêts pour quelques expériences [FirstSession](Exercises#a-bit-of-programming)