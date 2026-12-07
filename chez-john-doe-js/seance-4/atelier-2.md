
# Séance 4 – Atelier 2 : Le tableau de bord du restaurant

# Étape 1 – Promise.all

# Question 2 : comparaison des durées

| Version | Durée mesurée |
|---|---|
| Séquentielle | 660 ms |
| Concurrente | 306 ms |

La version concurrente est environ 2,16 fois plus rapide.
Elle permet de gagner 354 ms grâce à Promise.all,
qui lance les requêtes ensemble au lieu de les exécuter
les unes après les autres.

# Étape 2 – Quand une partie échoue

# Question 3 : Promise.all

La requête des promotions échoue et Promise.all
rejette la promesse globale.

On ne récupère pas la carte dans le résultat final,
même si sa requête réussit.

Promise.all fonctionne selon le principe du tout ou rien.

# Question 4 : Promise.allSettled

Promise.allSettled attend la fin de toutes les requêtes,
même lorsque certaines échouent.

La carte et les commandes restent disponibles.
Les promotions valent null et le message d'erreur
est conservé dans le tableau erreurs.

# Question 5 : Choix du combinateur

| Situation | Méthode | Justification |
|---|---|---|
| Tableau de bord | Promise.allSettled | Permet de conserver les données disponibles même si une requête échoue. |
| Validation d'un paiement | Promise.all | Toutes les vérifications doivent réussir avant de valider le paiement. |

## Étape 3 – Race et Any

### Question 6 : Promise.race

| Durée de la requête | Délai maximum | Résultat attendu |
|---|---|---|
| 500 ms | 1000 ms | Réponse reçue |
| 3000 ms | 1000 ms | Erreur : Délai dépassé |

Promise.race permet de récupérer le résultat de la
première promesse qui se termine.

La requête de 3 secondes continue sur le serveur,
car Promise.race n'annule pas les autres promesses.

### Question 7 : Promise.any

Promise.any permet de récupérer la première réponse
réussie parmi plusieurs requêtes.

Si une requête échoue, les autres peuvent encore réussir.

Avec Promise.race, la première promesse terminée
détermine le résultat, même si elle échoue.

Promise.any échoue uniquement si toutes les promesses
échouent.