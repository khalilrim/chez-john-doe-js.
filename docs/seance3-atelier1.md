# Atelier 1 - Étape 2

| N° | Ma prévision | Résultat réel | Explication |
|---|---|---|---|
| 1 | A, D, C, B | A, D, C, B | Le code synchrone passe avant la promesse, puis le setTimeout. |
| 2 | 1, 3, 2 | 1, 3, 2 | Le setTimeout passe après le code synchrone. |
| 3 | début, fin, then 1, then 2 | début, fin, then 1, then 2 | Le code synchrone passe avant les deux then. |
| 4 | avant, f1, après, f2 | avant, f1, après, f2 | await met la fonction en pause sans bloquer le reste du code. |
| 5 | X, Y, Z | X, Y, Z | La fonction async ne contient pas de await, donc son contenu s'exécute directement. |
| 6 | go, fini, await, timeout 0, timeout 100 | go, fini, await, timeout 0, timeout 100 | Le code synchrone passe en premier, puis la suite du await et enfin les minuteurs. |


# Étape 3 : Bloquer la boucle

## Question 1

Le message s'affiche après 3000 ms au lieu de 500 ms, car le calcul bloque JavaScript pendant 3 secondes. Le setTimeout doit attendre la fin du calcul.

## Question 2

La page web serait bloquée pendant 3 secondes. L'utilisateur ne pourrait pas cliquer sur les boutons et la page ne pourrait pas actualiser son affichage.



# Atelier 2 : Les promesses et les erreurs

## Question 2

Le message "Erreur : Foutou sauce graine : plus d'ingrédients" s'affiche, suivi de "Ticket fermé", car finally s'exécute même en cas d'erreur.

## Question 4

La fonction servirMenu dure environ 1800 ms, soit 1,8 seconde, car les trois plats sont préparés l'un après l'autre (500 + 1000 + 300 ms).

## Question 6

La fonction renvoie une promesse rompue avec le message "Commande vide", car une fonction async renvoie toujours une promesse.


# Atelier 3 : Appeler le serveur

## Question 4

| Adresse | Type d'erreur | Message affiché |
|---|---|---|
| /api/plats/ZZZ | HTTP 404 | Erreur HTTP 404 |
| /api/erreur | HTTP 500 | Erreur HTTP 500 |
| /api/pas-du-json | SyntaxError (JSON) | Unexpected token '<', "<html><bod"... is not valid JSON |
| http://localhost:3999/api/plats | TypeError (Réseau) | fetch failed |

## Question 8

Le serveur renvoie le statut 400, car le plat P04 n'est pas disponible.

Détail : lignes[0] : Foutou sauce graine n'est pas disponible.