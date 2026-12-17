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
Et la tache T5 Intégration du paiement, qui était prévue être livrer en 6 jours. Le prestataire indique le module de paiement aura deux semaines de retard. Donc 10 jours de retard, au total 16 jours. Sachant que la provision est de 5 jours, il va donc rester 11 jours si ont tape dans le provision. 

### Les risques
Le retard de la tache T5 Intégration du paiement qui est retarder de 10 jours avec un total de 16 jours, donc la provision est utiliser totalement, il en reste rien. Sachant que le projet est retarder de 11 jours, si une autre tache notamment dans le recette a un retard ou a besoin de plus de temps, cela va retarder le projet directement car il n'y a pas plus de provision. 

### Décision demandée

- Soit on retarde le projet de 11 jours en utilisant la totalité de la provision. Donc la date de fin ne sera pas respecter.
- On utilise pas la provision pour cette taches mais on a un retard de 16 jours et on laisse la provision pour d'autre taches.
- Soit on réduit le périmètre, donc les taches non essentiel pour terminer à temps le projet. A la date initialement prévue.
- On recrute un autre personne dans le projet, pour terminer à temps mais cela impactera le cout du projet.

## Bonus

Actuellement le projet accuse un retard de 11 jours sur la date prévue initialement, pour palier se retard l'ajouts d'une autre personne temporaire dans le projet peut etre necessaire mais cela aura un couts. Sachant que de base les 11 jours supplémentaire cela rajoutera de frais sur le budjet initiale. 

