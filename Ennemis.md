Il existe **trois ennemis différents** dans BurgerTime : Le [hot dog](https://github.com/Syro2litchi/GDD-BURGER-TIME/wiki/Ennemis#le-hot-dog), l'[œuf](https://github.com/Syro2litchi/GDD-BURGER-TIME/wiki/Ennemis#l%C5%93uf), et le [cornichon](https://github.com/Syro2litchi/GDD-BURGER-TIME/wiki/Ennemis#le-cornichon).
Le comportement des trois types d'ennemi est très similaire , mais il possèdent tout de même des différences.

### Logique commune aux ennemis

Les ennemis **chassent directement** le joueur. Lorsqu'ils sont sur la **même échelle** que le joueur, ils se déplacent **droit** jusqu'à lui. Lorsqu'ils ne sont **pas alignés** horizontalement ou verticalement avec le joueur, ils emprunteront l'**échelle** ou la **plateforme** la **plus proche d'eux** qui leur permette de **s'aligner** avec le joueur.

***

### Le hot dog

Quand il se trouve sur la **même ligne** horizontale que le joueur, la saucisse **montera** à la **prochaine échelle** dès qu'elle le peut.

<img width="682" height="424" alt="Capture d&#39;écran 2025-11-06 110133" src="https://github.com/user-attachments/assets/d0be019c-75f9-4b6e-99d9-ce4951940b9f" />

***

### L'œuf

Quand il se trouve sur la **même ligne** horizontale que le joueur, l'œuf **descendra** toujours à la **prochaine échelle** dès qu'il le peut. 

<img width="660" height="411" alt="Capture d&#39;écran 2025-11-06 105719" src="https://github.com/user-attachments/assets/f5cc23ad-3885-46ec-a1fa-8c9974cfd870" />

***

### Le cornichon

Quand il se trouve sur la **même ligne** horizontale que le joueur, le cornichon adoptera un **comportement aléatoire** en rencontrant une **échelle**. Il est ainsi possible qu'il monte, qu'il descende, ou qu'il reste sur la même ligne horizontale que le joueur. 

De plus, le cornichon n'**apparaît** en jeu qu'à partir du **niveau 3**.

<img width="628" height="392" alt="Capture d&#39;écran 2025-11-06 105817" src="https://github.com/user-attachments/assets/ba06ec1b-07f5-4ff0-8f5d-2ccf82db6459" />
