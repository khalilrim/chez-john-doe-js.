# Atelier 1 Le stock de toute la carte

## Questions 2 et 4

| Version | Durée mesurée | Ce que montre le terminal du serveur |
|---|---|---|
| Séquentielle | 9694 ms | Les requêtes arrivent une par une. |
| Concurrente | 812 ms | Les requêtes arrivent presque en même temps. |

## Question 5

| Situation | Réponse | Justification |
|---|---|---|
| a. Afficher la carte et les commandes | Concurrent | Les deux requêtes sont indépendantes. |
| b. Créer une commande puis afficher son numéro | Séquentiel | Il faut créer la commande pour obtenir son numéro. |
| c. Récupérer une commande puis le détail de ses plats | Les deux | On récupère la commande, puis ses plats en même temps. |
| d. Envoyer un SMS à 3 clients | Concurrent | Les envois sont indépendants. |
| e. Se connecter puis charger son profil | Séquentiel | Il faut obtenir le jeton avant de charger le profil. |
| f. Vérifier le stock de 6 plats avant de valider un panier | Les deux | On vérifie les stocks en même temps, puis on valide le panier. |


# Atelier 2 Le tableau de bord du restaurant

## Question 2

La fonction chargerTout() dure 340 ms.
Avec deux await l'un après l'autre, elle peut durer environ 600 ms, car les requêtes seraient exécutées successivement.

## Question 3

Promise.all renvoie une erreur : "Erreur interne du serveur".
On ne récupère pas la carte dans le résultat, car une des promesses a échoué.

## Question 5

Pour un tableau de bord, Promise.allSettled est préférable, car il permet de conserver les données disponibles même si une partie échoue.

Pour un paiement, Promise.all est préférable, car toutes les vérifications doivent réussir.

## Question 6

- Requête de 500 ms : délai respecté.
- Requête de 3000 ms : délai dépassé.

La requête de 3000 ms continue même après le délai dépassé, car Promise.race ne l'annule pas.

## Question 7

| Essai | Réponse | Durée |
|---|---|---|
| 1 | Réponse après 1500 ms | 1503 ms |
| 2 | Réponse après 1500 ms | 1505 ms |
| 3 | OK | 203 ms |

Promise.any renvoie la première réponse réussie.
Promise.race renvoie la première réponse terminée, même si c'est une erreur.


# Atelier 3 : Détail d'une commande et traitement par lots

## Question 2

La fonction detailCommande(102) dure 640 ms.
Le total de la commande est de 5500 FCFA.

La version concurrente est plus rapide, car les plats sont récupérés en même temps.
La durée de la version séquentielle n'a pas été mesurée.

## Question 3

- nomsDesPlatsFaux affiche un tableau vide [], car forEach n'attend pas la fin des requêtes.
- prixDesPlatsFaux affiche un tableau de promesses en attente, car map est utilisé sans Promise.all.

## Question 6

| Taille des lots | Durée | Nombre maximum de requêtes en même temps |
|---|---|---|
| 1 | 9637 ms | 1 |
| 4 | 2416 ms | 4 |
| 6 | 1613 ms | 6 |
| 12 | 808 ms | 12 |