
# Séance 4 – Atelier 1 : Le stock de toute la carte

## Étapes 1 et 2 – Comparaison des deux versions

| Version | Durée mesurée | Observation du serveur |
|---|---|---|
| Séquentielle | À compléter | Les requêtes arrivent les unes après les autres. |
| Concurrente | À compléter | Les requêtes arrivent presque en même temps. |

La version concurrente est plus rapide, car les requêtes sont lancées ensemble grâce à map et Promise.all.

## Étape 3 – Séquentiel ou concurrent ?

| Situation | Réponse | Justification |
|---|---|---|
| a) Afficher la carte et les commandes | Concurrent | Les deux requêtes sont indépendantes. |
| b) Créer une commande puis afficher son numéro | Séquentiel | Il faut créer la commande pour obtenir son numéro. |
| c) Récupérer une commande puis ses plats | Les deux | On récupère la commande puis tous ses plats en même temps. |
| d) Envoyer un SMS à 3 clients | Concurrent | Les envois sont indépendants. |
| e) Se connecter puis charger son profil | Séquentiel | Il faut obtenir le jeton avant de charger le profil. |
| f) Vérifier le stock de 6 plats avant de valider un panier | Les deux | Les stocks sont vérifiés ensemble avant la validation du panier. |
