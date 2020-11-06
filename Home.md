Bienvenue à Gamification Project API ! (AMT-2020 - HEIG-VD)

# Scénarios

## Scénario 1

L'application Help2000 va configurer la REST API de manière à pouvoir insérer ses différents badges/succès qui ont un nom et un nombre de points définis.

Exemple :

Le badge "Your first question" donne 1 pt ou encore le badge "Your first answer" donne 1pt, mais par exemple, "You got 50 votes" donne 3 pts.

## Scénario 2

L'application Help2000 va configurer des règles de manière à pouvoir donner des badges ou retirer des points en fonctions d’événements survenus.

## Scénario 3

L'application Help2000 va pouvoir stocker un lien "d'utilisateur" dans la REST API. Pour cela, elle fournira un token unique qui servira de lien entre l'application et la REST API. 

## Scénario 4

L'application Help2000 a besoin des informations concernant les badges de l'utilisateur. Pour cela, l'application va réaliser une requête vers la REST API qui lui fournira la liste des badges et la réputation.

## Scénario 5

L'application Help2000 veut accéder au classement de ses utilisateurs. Pour cela, l'application va réaliser une requête GET vers la REST API qui lui fournira le classement.