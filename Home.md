# Complexité des algorithmes - approche pratique

## Un problème

Nous allons analyser quelques algorithmes de résolution d'un problème avec des applications (entre autres) dans le traitement des signaux.

> Soit `x` une séquence (un tableau) de `n` nombres.Trouver la sous-séquence dont la somme d'éléments est maximale.

*Remarque :* Si tous les nombres sont négatifs, on considère que la sous-séquence de somme maximale est vide et que la somme maximale est 0.

*Exemple :*  `x = [31, -41, 59, 26, -53, 58, 97, -93, -23, 84]`. La sous-séquence de somme maximale est `[59, 26, -53, 58, 97]` et cette somme est `x[2...6]` = 187.

---

**Exercice 1.** Proposez un algorithme de résolution de ce problème. Déterminez la complexité de votre algorithme.

---

## Quatre algorithmes

Considérons les algorithmes suivants

### Algorithme 1

Une approche directe consiste à parcourir toutes les sous-séquences. On calcule la somme de chaque sous-séquence et on compare avec la somme maximale trouvée jusqu'à maintenant. Autrement dit, pour chaque `0 <= l <= r < n`on calcule la somme `x[l...r] = x[l] + ... + x[r]`.

### Algorithme 2

Une méthode simple pour améliorer l'algorithme précédent est basée sur le fait que `x[l...r] = x[l...r-1] + x[r]`. On peut donc utiliser la somme `x[l...r-1]` calculée précédemment pour calculer `x[l...r]` en temps constant.

### Algorithme 3

C'est un algorithme basé sur le principe « diviser pour régner ». On divise la séquence en deux. On calcule la somme maximale dans chaque moitié et on trouve la sous-séquence de somme maximale qui contient le milieu. La solution est la maximale parmi ces trois sommes.

### Algorithme 4

Supposons que nous avons résolu le problème pour la séquence `x[0]...x[i - 1]`. La solution pour `x[0]...x[i]` est soit la solution précédente, soit la sous-séquence de somme maximale qui se termine dans `x[i]`.

J'ai implanté les quatre algorithmes en Java. La classe [`MaxSubSum`](https://github.com/sbalev/compl-algo/blob/master/MaxSubSum.java) a un constructeur qui remplit le tableau avec des nombres aléatoires et des méthodes `calc1()` - `calc4()` qui correspondent aux algorithmes 1 - 4. Pour simplifier, on ne ne calcule que la somme maximale, mais le code peut être facilement modifié pour garder les indices du début et de la fin de la sous-séquence qui correspond à cette somme.

---

**Exercice 2.** Exécutez le programme et observez les résultats. Quel est le plus rapide parmi les quatre algorithmes ? Avec quelques modifications dans la méthode `main()` et quelques exécutions, déterminez la taille maximale des problèmes qui peuvent être résolus par chaque algorithme en moins d'une seconde. Ne cherchez pas la taille exacte qui peut d'ailleurs varier légèrement d'une exécution à une autre. Le but est d'avoir une idée sur les ordres de grandeur.

---

## Performances

J'ai mesuré le temps d'exécution des quatre algorithmes sur ma vieillissante CPU Intel(R) Core(TM) i7-4600U à 2.10GHz en variant la taille `n` des problèmes. Voici quelques tracés du temps d'exécution en fonction de la taille du problème avec des zooms différents.

![n = 0...5000](rt_5K.png)

![n = 0...200 000](rt_200K.png)

![n = 0...10 000 000](rt_10M.png)

---

**Exercice 3.** Déterminez la complexité de chacun des quatre algorithmes.

---

## Complexité et temps d'exécution

À titre d'exemple, considérons l'algorithme 2. Sa complexité est *O(n<sup>2</sup>)*, ce qui signifie qu'il existe une constante *c* et un nombre *N*, tels que pour tout *N > n*, le temps d'exécution *T(n)* est majoré par *cn<sup>2</sup>*.

Même si ce n'est pas le vrai temps d'exécution, *T(n) = cn<sup>2</sup>* est une bonne approximation. Pour illustrer cela, j'ai comparé l'implantation en Java avec [une implantation en C](https://github.com/sbalev/compl-algo/blob/master/maxsubsum.c) de l'algorithme 2.

![Java vs C](rt_jc.png)

On voit que *cn<sup>2</sup>* est une très bonne approximation du temps d'exécution dans les deux cas. Les constantes c<sub>Java</sub> = 1.7e-10 et c<sub>C</sub> = 7.1e-10 sont déterminées de façon à ce que la courbe corresponde mieux aux données expérimentales en utilisant la méthode des moindres carrés. Il se trouve que l'implantation en Java est environ 4 fois plus rapide que celle en C sur mon système. Néanmoins le comportement de l'algorithme ne change pas et le temps d'exécution croît toujours comme le carré de la taille du problème. Il me suffit d'exécuter le code en C sur une machine 4 fois plus rapide pour obtenir la performance du code Java sur ma machine et cela quelle que soit la taille du problème.

---

**Exercice 4.** Mesurez le temps d'exécution de l'algorithme 2 sur votre machine sur une entrée de taille 100 000. À partir du temps mesuré, estimez le temps d'exécution pour une entrée de taille 200 000. Mesurez ce dernier temps et comparez-le avec votre estimation.

---

**Exercice 5.** Soit *t* le temps d'exécution de l'algorithme *i*, *i = 1, 2, 4* pour un problème de taille *n* sur une machine donnée. Estimez les quantités suivantes en fonction de *t* et *n* :

  * le temps d'exécution pour un problème de taille 10 *n* ;
  * le temps d'exécution pour un problème de taille *n* sur une machine 10 fois plus rapide ;
  * la taille maximale d'un problème qu'on peut résoudre sur une machine 10 fois plus rapide, ne dépassant pas le temps *t*.

---

## Ordre de grandeur et constantes

J'ai fait une estimation du temps d'exécution de chaque algorithme basée sur sa complexité (pour l'ordre de grandeur) et les données expérimentales (pour les constantes). Voici les résultats (en échelle logarithmique). On voit que pour *n* < 2000 les quatre algorithmes prennent moins d'une seconde. Pour *n* = 5 000 000 les algorithmes 3 et 4 sont toujours au dessous d'une seconde tandis que l'algorithme 2 prend environ une heure et l'algorithme 1 dépasse un siècle !

![Temps d'exécution estimé (en loglog)](rt_log.png)

L'ordre de grandeur caractèrise *l'algorithme*. Les constantes dépendent de détails comme l'implémentation ou les caractéristiques de la machine cible. Un algorithme de plus faible complexité sera beaucoup plus rapide sur des entrées de taille importante. Supposons que j'exécute l'algorithme 4 à la main en faisant une itération en 5 secondes. Pour *n* > 500 000 environ je serai plus rapide que mon ordinateur qui exécute l'algorithme 1 !

![Temps d'exécution estimé (en loglog)](rt_manual.png)

---

**Exercice 6.** Implémentez en Java les algorithmes de tri par insertion et de tri par fusion. Comparez expérimentalement ces deux algorithmes et l'algorithme de tri de la bibliothèque standard (`Arrays.sort`). Tracez quelques courbes du temps d'exécution à l'aide de `gnuplot` ou votre outil préféré.

---

## Références

Les quatre algorithmes de résolution de ce problème viennent du livre *Programming Pearls, Jon Bentley, Addison-Wesley, 1999*.
