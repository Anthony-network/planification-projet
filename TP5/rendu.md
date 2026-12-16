# TP5 — Réseau, chemin critique, surcharge et baseline

Remplacez chaque TODO par votre réponse. Gardez les titres et les en-têtes de tableau tels quels : la correction s'appuie dessus.

## Partie 1 — Réseau et chemin critique

## TP5.1 Les liens

Rien à écrire ici : tout se fait dans planning.gan. Créez les liens décrits par les phrases, avec leur type et leur décalage (colonne « Retard » de l'onglet Prédécesseurs).


## TP5.2 Le calcul à la main

Le jour 0 est le début du lundi 07/12/2026. fin = début + durée, en jours ouvrés. marge = debut_tard − debut_tot.

*Exemple résolu (site de mangues de la démonstration) : avec le jour 0 au lundi 19/04/2027, « Spécifications fonctionnelles » commence au plus tôt au jour 5 et finit au plus tôt au jour 11. Au plus tard, mêmes valeurs, donc sa marge est 0.*

| id | debut_tot | fin_tot | debut_tard | fin_tard | marge |
|---|---|---|---|---|---|
| T1 | 0 | 5 | 0 | 5 | 0 |
| J1 | 5 | 5 | 5 | 5 | 0 |
| T2 | 5 | 13 | 5 | 13 | 0 |
| T3 | 5 | 11 | 7 | 13 | 2 |
| J2 | 11 | 11 | 25 | 25 | 14 |
| T4 | 13 | 23 | 13 | 23 | 0 |
| T5 | 25 | 31 | 25 | 31 | 0 |
| T6 | 5 | 9 | 27 | 31 | 22 |
| T7 | 23 | 28 | 26 | 31 | 3 |
| T8 | 31 | 39 | 31 | 31 | 0 |
| J3 | 39 | 39 | 39 | 39 | 0 |
| T9 | 39 | 41 | 39 | 41 | 0 |
| T10 | 41 | 45 | 41 | 45 | 0 |
| PROV | 45 | 54 | 45 | 54 | 0 |
| J4 | 54 | 54 | 54 | 54 | 0 |


## TP5.3 Le chemin critique

Tâches à marge nulle, dans l'ordre : 
1. Cahier des charges 
2. Maquettes des écrans 
3. Écran de commande
4. Intégration du paiement
5. Recette
6. Installation en production
7. Formation de l'équipe de l'entrepôt
8. Provision
   
Durée du projet : 54j


## Partie 2 — Surcharge et baseline

## TP5.4 La surcharge

Ressource surchargée et période : DEV 1 du 14/12/2026 au 18/12/2026.

Tâche décalée et nombre de jours : Envoi des commandes à l'entrepôt, de 6 jours 

Date de fin du projet : 01/03/2027


## TP5.5 La baseline

Dans planning.gan, enregistrez un état de référence après le décalage. Ses dates sont celles du planning après l'étape 1.


## Bonus

TP5.B1 (bonus.md) : TODO(TP5.B1)

TP5.B2 (bonus.md) : TODO(TP5.B2)

TP5.B3 (planning.gan) : TODO(TP5.B3)
