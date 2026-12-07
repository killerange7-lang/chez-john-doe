# Séance 4 - Atelier 3

# Étape 1 - Mélanger séquentiel et concurrent

# Question 2 - Comparaison des durées

| Exécution | Durée théorique | Durée mesurée |
|---|---:|---:|
| Séquentielle | 1200 ms | Non mesurée |
| Concurrente | 600 ms | 646 ms |

La récupération de la commande doit être séquentielle,
car les identifiants des plats dépendent de celle-ci.

En revanche, les plats peuvent être récupérés simultanément
avec Promise.all, car leurs requêtes sont indépendantes.

Cette méthode permet de réduire la durée d'exécution.

# Étape 2 - Corriger les pièges

# Question 3 - Analyse des fonctions fausses

| Fonction | Résultat attendu | Explication |
|---|---|---|
| nomsDesPlatsFaux | [] | forEach n'attend pas les opérations asynchrones. |
| prixDesPlatsFaux | Tableau de promesses | map avec async retourne des promesses non résolues. |

Pour corriger ces problèmes, il faut utiliser map
avec Promise.all afin d'attendre toutes les promesses.

# Question 4 - Correction des fonctions

J'ai utilisé map avec Promise.all pour récupérer
les noms et les prix des plats simultanément.

Promise.all permet d'attendre toutes les promesses
et de conserver l'ordre initial des résultats.

# Étape 3 - Traitement par lots

# Question 5 - Fonction traiterParLots

La fonction découpe les éléments en plusieurs lots
grâce à slice.

Les éléments de chaque lot sont traités simultanément
avec Promise.all.

Chaque lot doit se terminer avant de lancer le suivant.

Cette méthode permet de limiter le nombre de requêtes
simultanées et de conserver l'ordre des résultats.

# Question 6 - Comparaison des lots

|| Taille du lot | Durée théorique | Durée mesurée | Maximum de requêtes simultanées |
|---|---:|---:|---:|
| 1 | 9600 ms | 9651 ms | 1 |
| 4 | 2400 ms | 2421 ms | 4 |
| 6 | 1600 ms | 1616 ms | 6 |
| 12 | 800 ms | 810 ms | 12 |

Plus la taille du lot est grande, plus la durée
d'exécution diminue.

Cependant, les petits lots permettent de limiter
la charge sur le serveur.


