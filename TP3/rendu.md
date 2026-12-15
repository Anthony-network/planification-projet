# TP3 — Estimation, risques et affectations

Remplacez chaque TODO par votre réponse. Gardez les titres et les en-têtes de tableau tels quels : la correction s'appuie dessus.

## TP3.1 Estimer

E = (O + 4M + P) ÷ 6, en jours-personne. Quand P dépasse le double de O, écrivez une hypothèse en une phrase. Sinon, écrivez « — ».

*Exemple résolu (site de mangues de la démonstration) : pour « Panier, commande et stocks », O vaut 7, M vaut 9 et P vaut 17, donc E vaut 10. P dépasse le double de O, d'où l'hypothèse : le calcul des frais de livraison selon le poids est encore flou.*

| id | tache | O | M | P | E | hypothese |
|---|---|---|---|---|---|---|
| T1 | Cahier des charges | 4 | 5 | 6 | 5 | - |
| T2 | Maquettes des écrans | 3 | 4 | 5 | 4 | - |
| T3 | Modèle des données | 2 | 3 | 4 | 3 | -  |
| T4 | Écran de commande | 6 | 8 | 10 | 8| - |
| T5 | Intégration du paiement | 3 | 5 | 13 | 6 | le module n'arrive pas à temps, pas de date livraison spécifier par le prestataire |
| T6 | Envoi des commandes à l'entrepôt | 3 | 4 | 5 | 4 | - |
| T7 | Mails de confirmation et historique | 2 | 3 | 10 | 4 | problème sur la conception  |
| T8 | Recette | 4 | 5 | 12 | 6 | certains taches de teste peuvent prendre plus de temps |
| T9 | Installation en production | 1 | 2 | 3 | 2 | problème lors de la mise en prod, compatibilité des paquets |
| T10 | Formation de l'équipe de l'entrepôt | 1 | 2 | 3 | 2 | certains membre de l'equipe sont absent lors de la formation |
| PROV | provision |  |  |  | 9 |  |


## TP3.2 Risques et provision

| id | risque | probabilite | impact | criticite | parade | responsable |
|---|---|---|---|---|---|---|
| R1 | Format des mails pas encore validé par Thomas. | 2 | 1 | 2| Faire validée le format de mail par thomas avant la mise en prod | Analyste |
| R2 | Nombre d'anomalies inconnu. | 9 | 3 | 3 | Faire la phases de teste sur un environnement de teste | Testeuse |
| R3 | Documentation du prestataire pas encore reçue. | 4 | 2 | 2 | Demander lors de la validation du prestataire par la directrice financière | Analyste |

La provision est la ligne PROV du tableau « Estimation » : un tiers de la somme des P − E, arrondi au jour. On ne gonfle aucune tâche.

Probabilité et impact : 1 faible, 2 moyen, 3 fort.


## TP3.3 Affectations

Dans planning.gan, donnez à chaque tâche une personne du cas et sa part du temps (entre 0 et 100 %). Saisissez aussi la durée de chaque tâche (E ÷ affectation, en jours ouvrés), et ajoutez la tâche « PROV Provision » dans le lot Mise en service.
Si une personne passe moin de temps sur une tache, la durée de la réalisation de la taches augmente.

## Bonus

TP3.B1 :C'est risquer car la valeur optimiste ne prend pas en compte, les avaries du projet, les retard, absence de personnes. L'estimation de la durée de fin du projet est de 44 jours, en prenant que les valeurs optimistes on arrive à 29 jours. Donc moi de 10 jours pas réalisable. 

TP3.B2 (planning.gan) :
Total: 29 000
Lots 1: 12 000
Lots 2: 6 500
Lots 3: 4 000
Lots 4: 3 000
Lots 5: 3 000
