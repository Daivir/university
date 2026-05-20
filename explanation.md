## Introduction rapide
### Qu'est-ce que le code et quel est son but ?
Le code n'est rien d'autre que la traduction d'un raisonnement logique humain en une série d'instructions qu'une machine peut exécuter. Son but global est d'automatiser des tâches répétitives, de résoudre des problèmes complexes sans erreur, et de manipuler des volumes d'informations impossibles à traiter manuellement. Plus qu'un simple outil technique, la programmation est avant tout une méthode de réflexion : elle nous force à décomposer un problème global en petites étapes algorithmiques simples.

### Pourquoi choisir Python ?
Créé avec pour philosophie première la lisibilité, Python est un langage dit "de haut niveau". Sa syntaxe est extrêmement épurée et se rapproche du langage naturel (l'anglais) ou du pseudo-code mathématique. Contrairement à des langages plus anciens et rigides, Python masque la complexité mécanique de l'ordinateur (comme la gestion de la mémoire) pour permettre à l'utilisateur de se concentrer sur une seule chose : la logique de sa solution. C'est ce qui en fait aujourd'hui le langage le plus polyvalent et le plus utilisé au monde, adopté aussi bien par les ingénieurs que par les chercheurs en sciences humaines et en littérature pour analyser des données.

variable, indentation, operateur, affections, commentaires

En programmation, l'indentation n'est pas juste visuelle, elle définit la structure du code

### Les Types de Valeurs
> - `int` (Entier) : Un nombre sans décimale. (ex: age = 25)
> - `float` (Décimal) : Un nombre à virgule. (ex: prix = 19.99)
> - `str` (Chaîne de caractères) : Du texte, toujours entre guillemets. (ex: nom = "Alice")
> - `bool` (Booléen) : `True` et `False`; Une valeur vraie ou fausse, avec une majuscule. (ex: est_actif = True)
> - `list` (Liste) : Une collection d'éléments ordonnés, entre crochets. (ex: notes = [10, 15, 20])
### Les Opérateurs Principaux
> - `=` (Affectation) : Assigne la valeur de droite à la variable de gauche. (ex: x = 5)
> - `+` `-` `*` `/` (Arithmétiques) : Les opérations mathématiques de base (addition, soustraction, multiplication, division). *ex: `total = 10 + 5`*
> - `==` `!=` `>` `<`) (Comparaison) : Compare deux valeurs et donne un résultat booléen. == signifie "est égal à" et != signifie "est différent de". (ex: 5 == 5 renvoie `true`)
> - `+=` `-=` (Affectation augmentée) : Un raccourci pratique pour ajouter ou soustraire à une valeur existante. (ex: x += 1 est exactement pareil que x = x + 1)
### Le Contrôle du Flux (Conditions et Boucles)
> - `if` `elif` `else` (Conditions) : Pour créer des conditions. if (si) teste une condition, elif (sinon si `else if`) permet d'ajouter un autre test, et else (sinon) s'exécute si toutes les conditions précédentes sont fausses
> - `while` : Pour répéter une action "tant qu'une" condition précise reste vraie
> - `for` : Pour parcourir une séquence (comme les éléments d'une liste ou une plage de nombres avec range)
> - `break` `continue` : Pour modifier le comportement d'une boucle. break stoppe et sort de la boucle, tandis que continue ignore le reste du code et passe directement au tour suivant
### Les Fonctions et la Logique
> - `and` `or` `not` : Les opérateurs logiques. Ils permettent de combiner des conditions (and, or) ou d'inverser un résultat (not).
> - `def` (Fontion): Abréviation pour `define` (définir) Utilisé pour créer vos propres fonctions. (ex: def dire_bonjour():)
> - `return` : Utilisé à l'intérieur d'une fonction pour renvoyer le résultat final vers le reste du programme.
> - `import` : Pour importer des outils, des modules ou des bibliothèques externes dans votre script. (ex: import math)
### Les Mots-clés et Fonctions : Des Outils Préprogrammés
En programmation, les mots-clés (comme `while` et `for`) et les fonctions agissent comme des formules mathématiques prêtes à l'emploi.<br>
Ils cachent une logique parfois complexe derrière un mot simple, évitant de devoir recréer la mécanique de zéro à chaque fois.<br>

*Exemple 1 : Une fonction simple*
> Tout comme $f(a, b) = a + b$ en mathématiques, vous pouvez créer (ou utiliser) des outils qui appliquent une logique systématique
> ```py
> def add(a, b): return a + b
> ```

*Exemple 2 : Le lien avec les formules mathématiques*<br>
Sommation : $\sum_{n=1}^{10} n+1$ <br>
Au lieu d'écrire manuellement l'addition pour chaque nombre, la combinaison des mots-clés et fonctions préprogrammées de Python (`sum`, `for`, `in`, `range`) permet de traduire cette formule mathématique directement en code :
```py
# Calcule la somme de n pour n + 1 allant de 1 à 10
total = sum(n + 1 for n in range(0, 11))
```

## Exercice 1
### 1. Utiliser la boucle `for` pour écrire un algorithme qui calcule la somme des entiers de 50 à 100.

```py
x = 0
for n in range(50, 100 + 1): x += n
```

<details>
    <summary>Explications</summary>

**Représentation :** $$x = 50 + 51 + 52 + \dots + 100$$
**Algorithme :**
$$f(a, b) = \sum_{n=a}^{b} n$$
**Résolution :** $\sum_{n=50}^{100} n = 3825$

**Explication du code ligne par ligne :**
1. `x = 0`
> <mark>TLDR</mark> : Assigne la variable `x` la valeur $0$ pour initialiser la somme de départ
- `x` est le nom de la variable (utilisée ici comme "accumulateur" ou de "total" pour stocker le total au fur et à mesure)
- `=` L'opérateur d'affectation. Il assigne la valeur de droite à la variable de gauche
- `0` : La valeur stockée (un nombre entier, ou "integer" `int`)

2. `for n in range(50, 101): x += n # x = x + n`
> <mark>TLDR</mark> : On crée une boucle qui parcourt chaque nombre de 50 à 100 et l'additionne au total `x`
- `for ... in` Les mots-clés de la boucle, ils créent la variable temporaire `n` qui prendra successivement chaque valeur de la séquence générée
- `range(50, 100 + 1)` La fonction qui génère la liste des nombres `list`, elle commence à 50 et s'arrête juste avant la limite de 101 (donc 100 inclus: 100 + 1)
- `:` Indique la fin de la déclaration et le début de l'instruction à répéter
- `x += n` L'affectation augmentée. On prend la valeur globale de `x` et on y ajoute la valeur actuelle de `n` (x = x + n)

> ### La Syntaxe : En ligne (inline) vs Multiligne
> Ce code est écrit sur une seule ligne. En Python (ou la majorité des langages de programmation), c'est autorisé uniquement s'il n'y a qu'une seule instruction simple après les deux points `:`<br>
>
> L'écriture standard, plus lisible, utilise le saut de ligne et l'indentation (un décalage, généralement 4 espaces) :
> ```py
> for n in range(0, 11):
>   x += n
> ```
> Dès qu'une boucle (ou une condition) contient plusieurs instructions, l'écriture multiligne avec indentation devient strictement obligatoire.
</details>

___
### 2. Faire un algorithme qui calcule la somme $S_{15} = 1^{4} + 2^{4} + 3^{4} + \cdots + 15^{4}$.

```py
S = 0
for n in range(1, 15 + 1): S += n ** 4
```

<details>
    <summary>Explications</summary>

**Représentation :** $$S_{15} = 1^{4} + 2^{4} + 3^{4} + \cdots + 15^{4}$$
**Algorithme :** $$S_{n} = \sum_{i=1}^{n} i^{4}$$
**Résolution :** $\sum_{i=1}^{15} i^4 = 178312$

**Explication du code ligne par ligne :**
1. `S = 0`
> <mark>TLDR</mark> : Assigne la variable `S` la valeur $0$ pour initialiser la somme de départ
- `S` On utilise cette fois la lettre `S` (au lieu de `x`) par convention pour représenter mathématiquement la "Somme" (ou $S_{15}$)

2. `for n in range(1, 15 + 1): s += n ** 4`
> <mark>TLDR</mark> : TLDR : On parcourt les nombres de 1 à 15, on les élève à la puissance 4, et on les ajoute au total.
- `range(1, 15 + 1)` : La boucle démarre cette fois à $1$ et s'arrête à $15$ inclus (15 + 1)
- `n ** 4` : `**` est l'opérateur de puissance. Il permet de calculer mathématiquement $n^{4}$ juste avant de l'additionner à notre total `S`.
</details>

## Exercice 2
### 1. Ecrire une fonction qui à partir de l'entier `N = 2365` on trouve la liste `L = [5, 6, 3, 2]`

N en base 10 peut s'écrire: $N = d_{k} \times 10^{k} + \dots + d_{1} \times 10^{1} + d_{0} \times 10^{0}$

```py
def extraire_inverse_chiffres(N):
    liste = []
    position = 0

    while pow(10, position) <= N:
        quotient = N // pow(10, position)
        reste = quotient % 10
        liste.append(reste)
        position += 1
    return liste

N = 2365
L = extraire_inverse_chiffres(N)
```

<details>
    <summary>Explications</summary>

**Représentation :** En base 10, tout entier $N$ s'écrit selon la position $k$ de ses chiffres $d_k$ :$$N = d_k \times 10^k + \dots + d_1 \times 10^1 + d_0 \times 10^0$$

**Algorithme :** Notre système numérique étant base 10, chaque chiffre est lié à une puissance de 10 selon sa position $k$. L'algorithme exploite directement cette propriété : la division entière ($\lfloor N / 10^k \rfloor$) décale le chiffre visé à la place des unités, et le modulo ($ \dots \bmod{10} $) l'isole. La condition d'arrêt ($10^k \le N$) garantit que l'on parcourt l'entier exactement jusqu'à son ordre de grandeur maximal.<br>

**Résolution :**
<br>Pour $N = 2365$ :
$k=0$ : $\lfloor 2365 / 10^0 \rfloor = 2365 \quad \rightarrow \quad 2365 \pmod{10} = \mathbf{5}$<br>
$k=1$ : $\lfloor 2365 / 10^1 \rfloor = 236 \quad \rightarrow \quad 236 \pmod{10} = \mathbf{6}$<br>
$k=2$ : $\lfloor 2365 / 10^2 \rfloor = 23 \quad \rightarrow \quad 23 \pmod{10} = \mathbf{3}$<br>
$k=3$ : $\lfloor 2365 / 10^3 \rfloor = 2 \quad \rightarrow \quad 2 \pmod{10} = \mathbf{2}$<br>
Fin de la boucle car $10^4 > 2365$<br>
$L = [5, 6, 3, 2]$

**Explication du code ligne par ligne :**

1. `def extraire_inverse_chiffres(N):`
> <mark>TLDR</mark> : Déclare la création d'une fonction réutilisable prenant un argument `N`
- `def` : Mot-clé Python signifiant "define". Il indique que l'on va créer notre propre fonction
- `extraire_inverse_chiffres` : Le nom que l'on donne à la fonction
- `(N)` : Le paramètre d'entrée. C'est la variable sur laquelle la fonction va travailler
2. `liste = []`
> <mark>TLDR</mark> : Initialise une liste vide
- `[]` : Les crochets désignent une structure de données de type tableau `list`. Contrairement à une variable simple (comme x = 0), une liste peut contenir plusieurs valeurs ordonnées
3. `position = 0`
> <mark>TLDR</mark> : Initialise la variable de position (le $k$ de la formule mathématique), en commençant à 0 pour les unités
4. `while pow(10, position) <= N:`
> <mark>TLDR</mark> : Lance une boucle qui s'exécutera tant que la condition est vraie
- `while` : Contrairement à for (qui parcourt une liste définie à l'avance), while (tant que) tourne indéfiniment jusqu'à ce que sa condition devienne fausse
- `pow(10, position)` : Fonction native pow(base, exposant) qui calcule $10^{\text{position}}$.<= N : La condition d'arrêt. Si la puissance de 10 dépasse notre entier $N$, on arrête la boucle
5. `quotient = N // pow(10, position)`
> <mark>TLDR</mark> : Applique la division entière pour décaler le nombre
- `//` : L'opérateur de division entière (flooring). Il divise et supprime la partie décimale pour obtenir un résultat parfaitement entier ($\lfloor x \rfloor$)
6. `reste = quotient % 10`
> <mark>TLDR</mark> : Isole le chiffre ciblé.
- `%` : L'opérateur modulo. Il calcule le reste de la division. Diviser par 10 avec le modulo permet d'extraire systématiquement le dernier chiffre d'un nombre (le chiffre des unités)
7. `liste.append(reste)`
> <mark>TLDR</mark> : Ajoute le chiffre trouvé à notre liste
- `.append()` : Méthode native des listes permettant d'insérer un nouvel élément à la fin de celle-ci
8. `position += 1`
> <mark>TLDR</mark> : Incrémente le compteur de position (+1) pour passer à la puissance de 10 suivante au prochain tour de boucle
9. `return liste`
> <mark>TLDR</mark> : Renvoie le résultat final et met fin à la fonction.
- `return :` Mot-clé indispensable dans une fonction. Il indique ce que la fonction doit "cracher" comme résultat une fois son travail terminé.
10. `N = 2365` et `L = extraire_inverse_chiffres(N)`
> <mark>TLDR</mark> : Exécution finale. On définit notre variable et on appelle la fonction que l'on vient de créer pour stocker son résultat dans L
</details>

---
### 2. Ecrire une fonction sur python qui à partir de la liste `[2, 3, 4, 5, 6]` on trouve l'entier N correspondant à l'écriture `65432`

```py
def liste_vers_entier(liste):
    N = 0
    for position in range(len(liste)):
        N += liste[position] * pow(10, position)
    return N

L = [2, 3, 4, 5, 6]
N = liste_vers_entier(L)
```

<details>
    <summary>Explications</summary>

**Représentation :**<br> Soit une liste $L$ contenant les chiffres d'un entier en base 10, classés du plus petit ordre de grandeur (unités, $10^0$) au plus grand.Pour reconstruire l'entier $N$, on calcule la somme de chaque chiffre multiplié par la puissance de 10 correspondant à sa position $k$ :$$N = \sum_{k=0}^{m} d_k \times 10^k$$

**Algorithme :** <br>Notre liste contenant les chiffres ordonnés des unités vers les puissances supérieures, l'algorithme applique directement la définition polynomiale d'un nombre en base 10. En parcourant la liste, chaque chiffre est multiplié par $10^k$, où $k$ correspond à sa position dans la liste (l'index). Le résultat de chaque multiplication est ajouté à un accumulateur qui formera l'entier final $N$.

**Résolution :** Pour la liste $L = [2, 3, 4, 5, 6]$ :$k=0$ (chiffre 2) : $N = 0 + (2 \times 10^0) = \mathbf{2}$$k=1$ (chiffre 3) : $N = 2 + (3 \times 10^1) = \mathbf{32}$$k=2$ (chiffre 4) : $N = 32 + (4 \times 10^2) = \mathbf{432}$$k=3$ (chiffre 5) : $N = 432 + (5 \times 10^3) = \mathbf{5432}$$k=4$ (chiffre 6) : $N = 5432 + (6 \times 10^4) = \mathbf{65432}$Fin de la boucle. L'entier final est $N = 65432$

**Explication du code ligne par ligne :**

1. `for position in range(len(liste)):`
> <mark>TLDR</mark> : Crée une boucle qui génère les indices pour parcourir toute la liste de 0 jusqu'à la fin
- `len(liste)` : La fonction native len() (pour length, la longueur) calcule et renvoie le nombre total d'éléments présents dans la liste (ici, 5)
- `range(len(liste))` : En imbriquant len dans range, on génère automatiquement la séquence exacte des indices valides de la liste (de 0 à 4). Cela correspond parfaitement à l'évolution de notre variable mathématique $k$
2. `N += liste[position] * pow(10, position)`
> <mark>TLDR</mark> : Récupère le chiffre ciblé dans la liste, le multiplie par sa puissance de 10 correspondante, et l'ajoute au total.
- `liste[position]` : C'est la syntaxe d'accès par index. Les crochets collés au nom de la variable permettent d'extraire l'élément situé à cet emplacement précis dans la liste. (Rappel : en informatique, le premier élément est toujours situé à l'index 0, ce qui coïncide idéalement avec notre puissance $10^0$).
</details>

---
### 3. Ecrire le nombre binaire $1001101_{b}$ en base de 10.
```py
def binaire_vers_decimal(binaire):
    N = 0
    longueur = len(binaire)
    
    for i in range(longueur):
        bit = int(binaire[i])
        puissance = (longueur - 1) - i
        N += bit * pow(2, puissance)

    return N

N_base10 = binaire_vers_decimal("1001101")
```
<details>
    <summary>Explications</summary>

**Représentation :**<br>
Tout comme en base 10, le système binaire (base 2) est un système positionnel. Un nombre binaire s'écrit comme la somme de ses bits ($b_k \in \{0, 1\}$) multipliés par les puissances de 2 correspondant à leur position $k$ :$$N_{10} = \sum_{k=0}^{m} b_k \times 2^k$$

**Algorithme :** <br>
La logique est strictement identique à la conversion en base 10 vue précédemment, en remplaçant simplement la base 10 par la base 2. On parcourt la chaîne de texte représentant le nombre binaire de gauche à droite. Puisque l'ordinateur lit de gauche à droite (du plus grand ordre de grandeur vers les unités), la puissance mathématique $k$ associée à l'index $i$ est calculée en inversant la position : puissance = longueur - 1 - i. Chaque bit est converti en entier, multiplié par $2^k$, et ajouté au total.

**Résolution :**<br>
Pour $1001101_{b}$, en calculant de droite à gauche (des unités vers les puissances supérieures) :
$k=0$ : $1 \times 2^0 = \mathbf{1}$<br>
$k=1$ : $0 \times 2^1 = \mathbf{0}$<br>
$k=2$ : $1 \times 2^2 = \mathbf{4}$<br>
$k=3$ : $1 \times 2^3 = \mathbf{8}$<br>
$k=4$ : $0 \times 2^4 = \mathbf{0}$<br>
$k=5$ : $0 \times 2^5 = \mathbf{0}$<br>
$k=6$ : $1 \times 2^6 = \mathbf{64}$<br>
Somme totale : $N = 64 + 0 + 0 + 8 + 4 + 0 + 1 = 77$<br>
Donc $1001101_{b} = 77$

**Explication du code ligne par ligne :**

1. `binaire = "1001101"`
> <mark>TLDR</mark> : On définit le nombre binaire sous forme de texte
- `" "` : Les guillemets indiquent à Python qu'il s'agit d'une chaîne de caractères (str pour string), c'est-à-dire du texte simple, et non d'un nombre mathématique usuel. C'est nécessaire car Python traite par défaut les nombres classiques en base 10. Traiter le binaire comme du texte permet de le lire caractère par caractère de façon fiable
2. `bit = int(binaire[i])`
> <mark>TLDR</mark> : On récupère le caractère à l'index i et on le convertit en véritable nombre entier
- int(...) : C'est une fonction de conversion de type (appelée cast). Elle transforme le texte (par exemple la lettre "1") en véritable valeur mathématique ($1$) afin d'autoriser les calculs par la suite. Sans cela, Python refuserait de multiplier du texte
3. puissance = longueur - 1 - i
> <mark>TLDR</mark> : Calcule mathématiquement la position $k$ de la formule
- `i`: En informatique, l'index i avance de gauche à droite (0, 1, 2, 3...). Or, mathématiquement, les puissances d'un nombre grandissent de droite à gauche
- `longueur - 1 - i` : Pour une chaîne de longueur 7, le premier caractère (index $0$) représente la puissance $2^6$. La formule 7 - 1 - 0 donne bien 6. C'est l'astuce algorithmique classique pour "lire de gauche à droite, mais calculer de droite à gauche"
</details>

## Exercice 3
La division euclidienne de a par b avec $a \in Z$ et $b \in Z'$ s'écrit : $a=b \times q+r$ et $0 <= r < b$ où $q \in Z$ est le quotient et $r \in N$ est le reste. En Python le quotient se calcule par `a // b`. Le reste se calcule par `a % b`. Exemple : `16 // 3` retourne 5 alors que `16 % 3` (lire 16 modulos 3) retourne 1.

On a bien $16 = 3 \times 5 + 1$

### 1. Ecrire un algorithme qui nous permet de calculer le nombre d'occurences du chiffre 1 entre `n` et `m` tel que `n` et `m` sont des nombres entiers, `n < m` et `m < 1000`

```py
def compter_chiffre_un(n, m):
    compteur = 0

    for x in range(n, m + 1):
        temp = x
        while temp > 0:
            reste = temp % 10
            if reste == 1:
                compteur += 1
            temp //= 10
            
    return compteur

nb_occurrence = compter_chiffre_un(9, 12)
```

<details>
    <summary>Explications</summary>

**Représentation :** <br>
Soit un intervalle d'entiers $[n, m]$. Pour chaque entier $x$ de cet intervalle, on souhaite isoler chacun de ses chiffres.<br>

D'après le théorème de la division euclidienne, tout entier $x$ peut s'écrire $x = 10 \times q + r$, où le reste $r = x \pmod{10}$ correspond au chiffre des unités, et le quotient $q = \lfloor x / 10 \rfloor$ correspond à l'entier privé de ce dernier chiffre.<br>

Le nombre total d'occurrences $C$ est la somme de toutes les fois où $r = 1$ lors des divisions successives de tous les entiers $x$.

**Algorithme :** <br>
On initialise un compteur global à zéro. On parcourt chaque entier $x$ allant de $n$ à $m$. Pour chaque entier, on utilise une boucle secondaire (tant que $x > 0$) qui extrait le chiffre des unités par un modulo 10 ($x \pmod{10}$). Si ce chiffre est strictement égal à 1, on incrémente le compteur. On actualise ensuite notre nombre par une division euclidienne par 10 ($\lfloor x / 10 \rfloor$) pour passer au chiffre suivant. (La condition $m < 1000$ garantit que cette opération de division se fera au maximum 3 fois par nombre).

**Résolution :** <br>
Exemple pour l'intervalle réduit de $n = 9$ à $m = 12$ :
- Pour $x=9$ : $9 \pmod{10} = \mathbf{9} \neq 1$. Quotient $0$. (0 occurrence)
- Pour $x=10$ : $10 \pmod{10} = \mathbf{0} \neq 1$. Quotient $1$.
  - Nouveau $x=1$ : $1 \pmod{10} = \mathbf{1} = 1 \rightarrow$ Compteur +1. Quotient $0$.
- Pour $x=11$ : $11 \pmod{10} = \mathbf{1} = 1 \rightarrow$ Compteur +1. Quotient $1$.
  - Nouveau $x=1$ : $1 \pmod{10} = \mathbf{1} = 1 \rightarrow$ Compteur +1. Quotient $0$.
- Pour $x=12$ : $12 \pmod{10} = \mathbf{2} \neq 1$. Quotient $1$.
  - Nouveau $x=1$ : $1 \pmod{10} = \mathbf{1} = 1 \rightarrow$ Compteur +1. Quotient $0$.

Résultat pour cet exemple : 4 occurrences du chiffre 1.

**Explication du code ligne par ligne :**<br>
1. `temp = x`
> <mark>TLDR</mark> : Crée une variable temporaire pour manipuler la valeur sans casser la boucle principale.
- Dans notre boucle while, nous allons devoir diviser le nombre par 10 jusqu'à ce qu'il atteigne zéro. Si nous divisions directement la variable x, nous perdrions sa valeur originale (bien que Python protège la boucle for, c'est une règle d'or en algorithmique de ne pas détruire l'index d'une boucle en cours). On copie donc x dans temp
2. `while temp > 0`:
> <mark>TLDR</mark> : Boucle imbriquée qui "épluche" notre nombre temporaire chiffre par chiffre jusqu'à ce qu'il n'y ait plus rien.
- C'est ce qu'on appelle l'imbrication (nested loops). Pour chaque nombre généré par la boucle for, cette boucle while va s'exécuter entièrement (de 1 à 3 fois puisque $m < 1000$)
3. `if reste == 1:`
> <mark>TLDR</mark> : Structure conditionnelle qui vérifie si le chiffre extrait est exactement un "1"
- `if` : Mot-clé signifiant "si". Le code indenté juste en dessous ne s'exécutera que si cette condition est vraie
- `==` : L'opérateur d'égalité stricte. À ne pas confondre avec le simple = (qui sert à assigner une valeur, comme compteur = 0). Le double égal pose une question à l'ordinateur : "Est-ce que la valeur de gauche est mathématiquement égale à la valeur de droite ?". Si oui, le programme entre dans le if et ajoute 1 au compteur
</details>

---
### 2. Combien y-a-t-il d'occurrences du chiffre 4 dans le nombres de 1 à 999 ? Par exemple le chiffre 4 apparaît une fois dans 41 mais deux fois dans 441.
On adapte l'algorithme pour permettre de cibler un chiffre en particulier : 

```py
def compter_chiffre(n, m, cible):
    compteur = 0

    for x in range(n, m + 1):
        temp = x
        while temp > 0:
            reste = temp % 10
            if reste == cible:
                compteur += 1
            temp //= 10

    return compteur
```

Résultat: 300

<details>
    <summary>Explications</summary>

**Représentation :** <br>
L'algorithme de division euclidienne et de modulo vu précédemment permet d'extraire les chiffres. Soit $x \in [1, 999]$, on cherche à compter le nombre de fois où $x \pmod{10} = 6$ lors des divisions successives par 10.

Mathématiquement, on peut représenter l'intervalle $[1, 999]$ (auquel on peut ajouter 0 sans changer le nombre de '6') comme un ensemble de nombres à 3 chiffres de la forme $d_2 d_1 d_0$, allant de $000$ à $999$.

**Algorithme :** <br>
La logique informatique reste strictement identique à l'exercice précédent. On parcourt les entiers de $n = 1$ à $m = 999$. Pour chaque entier, on l'isole dans une variable temporaire, et tant qu'il est strictement positif, on extrait son unité (modulo 10) pour vérifier si elle est égale à `cible`. Si oui, on incrémente le compteur. On ampute ensuite le nombre de son dernier chiffre par une division entière par 10 pour analyser le suivant.

**Résolution :** <br>
Avant d'exécuter l'algorithme, on peut prouver le résultat mathématiquement (combinatoire).De $000$ à $999$, il y a 1000 nombres de 3 chiffres.

Chaque position (centaines, dizaines, unités) peut prendre 10 valeurs possibles (de 0 à 9) de manière équiprobable.
- Unités : Le chiffre 4 apparaît 1 fois tous les 10 nombres. Sur 1000 nombres, il apparaît $1000 / 10 = \mathbf{100}$ fois
- Dizaines : Le chiffre 4 apparaît par séries de 10 (ex: 60 à 69) toutes les centaines. Il y a 10 centaines, donc $10 \times 10 = \mathbf{100}$ fois
- Centaines : Le chiffre 4 apparaît sur toute la centaine des 600 (de 600 à 699), soit exactement $\mathbf{100}$ fois

Total : $100 + 100 + 100 = 300$ occurrences. L'algorithme retournera $300$.
</details>

---
### 3. Combien y-a-t-il d'occurrences du chiffre 6 dans le nombres de 1 à 999 ? Par exemple le chiffre 6 apparaît deux fois dans 662 mais une fois dans 26.

La distribution des chiffres (de 1 à 9) est parfaitement symétrique en base 10

On peut donc simplifier l'algorithme pour n'importe quel chiffre dans ce cas spécifique (n = 1 et m = 999, cible 1 à 9):
```py
def compter_chiffre_entre_un_mille():
    return 300

occurrences_total = compter_chiffre_entre_un_mille() # 300
```

Autrement dit, on déduit le résultat à l'avance: 300 pour n'importe quel chiffre entre 1 et 9 dans les nombres de 1 à 999
## Excercice 4
### Ecrire un algorithme qui résous une équation du second degré $ax^{2}+bx+c$

Discriminant $\Delta = b^2 - 4ac$
- Si $\Delta < 0$ : L'équation n'admet aucune solution réelle
- Si $\Delta = 0$ : L'équation admet une racine double : $x_0 = \frac{-b}{2a}$
- Si $\Delta > 0$ : L'équation admet deux racines distinctes : $x_1 = \frac{-b - \sqrt{\Delta}}{2a}$ et $x_2 = \frac{-b + \sqrt{\Delta}}{2a}$

```py
def eq_second_degre(a, b, c):
    if a == 0: raise Exception("a doit être différent de 0")

    delta = pow(b, 2) - 4 * a * c
    sqrt_delta = pow(delta, 0.5)

    if delta < 0: return []
    elif delta == 0:
        x0 = -b / (2 * a)
        return [x0]
    else:
        x1 = (-b - sqrt_delta) / (2 * a)
        x2 = (-b + sqrt_delta) / (2 * a)
        return [x1, x2]

solutions = eq_second_degre(1, -5, 6)
```
