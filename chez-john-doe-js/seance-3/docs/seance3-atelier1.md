# Séance 3 – Atelier 1

## Étape 2 – Prévoir, puis vérifier

| N° | Ma prévision | Résultat réel | Explication |
|---|---|---|---|
| 1 | A D C B | A D C B | Le code synchrone passe avant la promesse et le minuteur. |
| 2 | 1 3 2 | 1 3 2 | setTimeout passe après le code synchrone. |
| 3 | début, fin, then 1, then 2 | début, fin, then 1, then 2 | Les promesses s'exécutent après le code synchrone. |
| 4 | avant, f1, après, f2 | avant, f1, après, f2 | await suspend temporairement la fonction. |
| 5 | X Y Z | X Y Z | Sans await, le corps de la fonction s'exécute immédiatement. |
| 6 | go, fini, await, timeout 0, timeout 100 | go, fini, await, timeout 0, timeout 100 | Le synchrone passe avant la microtâche, puis les minuteurs s'exécutent selon leur délai. |

## Étape 3 – Bloquer la boucle

### Question 1

Le message s'affiche après 3000 ms au lieu de 500 ms,
car le calcul synchrone bloque la pile d'appels.
Le minuteur doit attendre la fin du calcul pour
exécuter sa fonction de rappel.

### Question 2

Pendant ces 3 secondes, la page web serait bloquée.
Les clics, les animations et les autres événements
ne pourraient pas être traités normalement.
