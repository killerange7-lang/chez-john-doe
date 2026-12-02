# Etape 3
Question 1

code 1: Chez John Doe
code 2: Erreur
code 3: Abidjan
code 4:Erreur
code 5:Bissap
       Garba
code 6:erreur
code 7:10
code 8:

Question 2:

1:La variable restaurant est déclarée à l'extérieur de la fonction afficher(). La fonction peut donc y accéder.

2:La variable total est déclarée à l'intérieur de la fonction calculer() avec const.

3: La fonction afficherVille() a été déclarée dans un environnement où ville vaut "Abidjan".

4:La variable message est déclarée avec const à l'intérieur du bloc if.

5:- Dans commander(), la variable locale boisson vaut "Bissap".
-À l'extérieur de la fonction, la variable boisson vaut toujours "Garba".
Les deux variables sont différentes, même si elles portent le même nom.

6:La variable quantite est déclarée avec let, mais on essaie de l'utiliser avant sa déclaration.

7: On appelle exterieure(5).



La fonction extérieure reçoit n = 5.



La fonction intérieure utilise cette variable n.



Elle calcule 5 * 2, ce qui donne 10.

8:

# question 3



## Atelier 1 – Prévoir, puis vérifier

| N° | Ma prévision | Pourquoi | Juste ? |
|---|---|---|---|
| 1 | Chez John Doe | La fonction peut accéder à la variable déclarée dans le bloc qui l'entoure. | Oui |
| 2 | Erreur | La variable `total` est déclarée à l'intérieur de la fonction `calculer()`. | Oui |
| 3 | Abidjan | La fonction utilise la variable de l'endroit où elle est déclarée, et non celle de l'endroit où elle est appelée. | Oui |
| 4 | Erreur | La variable `message` est déclarée dans le bloc `if` et n'est pas accessible à l'extérieur. | Oui |
| 5 | Bissap puis Garba | La variable locale `boisson` masque la variable extérieure. | Oui |
| 6 | Erreur | La variable `quantite` est utilisée avant sa déclaration avec `let`. | Oui |
| 7 | 10 | La fonction intérieure utilise le paramètre `n` de la fonction extérieure. | Oui |
| 8 | var : 4, 4, 4 ; let : 1, 2, 3 | `var` partage la même variable dans la boucle, tandis que `let` possède une variable par tour. | Oui |


