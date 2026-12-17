# TP7 — Suivi et rapport d'avancement

Remplacez chaque TODO par votre réponse. Gardez les titres et les en-têtes de tableau tels quels : la correction s'appuie dessus.

## TP7.1 Le suivi

Date de suivi : le 15/01/2027, à la fin de la journée. avancement = fait ÷ (fait + reste), en %, arrondi à l'unité. fin prévue = date de suivi + reste ; une tâche finie garde la date de fin de la baseline. ecart_baseline = fin prévue − fin de la baseline, en jours ouvrés (positif = retard).

*Exemple résolu (site de mangues de la démonstration) : au suivi, « Panier, commande et stocks » a 6 jours faits et 6 restants, donc un avancement de 50 % et 2 jours d'écart avec la baseline.*

| id | fait | reste | avancement | ecart_baseline |
|---|---|---|---|---|
| T1 | 5 | 0 | 100% | Negatif |
| T2 | 8 | 0 | 100% | Negatif |
| T3 | 6 | 0 | 100% | Negatif |
| T4 | 11 | 3 | 80% | Positif:4j |
| T6 | 4 | 0 | 100% | Negatif |
| C1 | 4 | 0 | 100% | Negatif |

Dans planning.gan, saisissez l'avancement de chaque tâche, le même que dans le tableau (propriétés de la tâche, « Avancement »).


## TP7.2 Le rapport

400 mots au plus, sous les 4 titres : où on en est, ce qui a changé, les risques, et la décision demandée avec au moins deux options.

### Où on en est

Sur le projet du site de commande de GrandArome ont a fini les taches suivantes:
- T1  Cahier des charges
- T2	Maquettes des écrans
- T3	Modèle des données
- T6	Envoi des commandes à l'entrepôt
- C1	Information des clients sur leurs données
Il reste la taches T4 Écran de commande qui est à 80% finie, il en reste 20% à finir.

### Ce qui a changé
La tache T4 Écran de commande était prévue par default effectuer en 10 jours mais actuellement elle accuse un retard de 4 jours par rapport a la baseline. Cela retarde toute les taches suivantes de 4 jours, donc le projet finira avec 4 jours de retard sur la date prévue.
Et la tache T5 Notre module de paiement aura deux semaines de retard

### Les risques
Le retard de cette taches peut avoir un impact sur les taches suivantes, et sur la provision qui peut prendre ce retard mais il restera 5 jours dans la provision.

### Décision demandée

TODO(TP7.2-c)


## Bonus

TODO(TP7.B1)

