# Séance 5 – Atelier 1 : Annuler une requête et une pause

# Étape 1 – Annuler un fetch

# Question 2 : Observations dans le terminal du serveur

| Paramètres | Observation |
| --- | --- |
| (3000, 1000) | La requête est annulée après 1 seconde, avant la réponse du serveur. |
| (500, 1000) | Le serveur répond après 500 ms. La requête se termine normalement. |

# Question 3 : L'appel à abort() après la réponse

Ce n'est pas un problème pour les données déjà récupérées,
mais l'annulation devient inutile.

Pour l'éviter, on utilise clearTimeout(minuteur) dans
un bloc finally.

# Étape 2 – Une pause annulable

# Question 4 : Les deux nettoyages

- En cas d'annulation, on supprime le minuteur avec clearTimeout().
- En cas de réussite, on retire l'écouteur avec removeEventListener().

# Question 5 : Observation du compte à rebours

Le compte à rebours affiche 5, 4 et 3, puis s'arrête
après environ 2,5 secondes avec une erreur AbortError.

Le programme se termine immédiatement, car aucun
minuteur inutile ne reste actif.