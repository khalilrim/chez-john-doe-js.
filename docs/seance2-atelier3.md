# Atelier 3 Étape 3 

| Situation | Structure | Pourquoi |
|---|---|---|
| a. Afficher la carte triée par prix | Tableau | Permet de trier les plats par prix et de les afficher dans l'ordre. |
| b. Retrouver le prix d'un plat par son id | Map | Permet de retrouver rapidement le prix grâce à l'identifiant du plat. |
| c. Mémoriser les numéros de commande déjà envoyés | Set | Permet d'éviter les doublons et de ne pas envoyer deux fois la même commande. |
| d. Décrire les réglages de l'application | Objet | Permet de regrouper la devise, les frais de livraison et le téléphone. |
| e. Compter les ventes de chaque plat du mois | Map | Permet d'associer chaque plat à son nombre de ventes. |
| f. Lister les étapes d'une livraison | Tableau | Permet de garder les étapes de la livraison dans l'ordre. |


## Étape 4 : Mesurer la différence

- Tableau + find : 1990,2 ms
- Map + get : 13,6 ms
- Mêmes résultats : oui

La Map est environ 147 fois plus rapide que le tableau avec find, car elle permet de retrouver directement un plat grâce à son id.