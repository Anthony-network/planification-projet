# TP4 — Calendrier et capacité

Remplacez chaque TODO par votre réponse. Gardez les titres et les en-têtes de tableau tels quels : la correction s'appuie dessus.

## TP4.1 Le calendrier

Jours ouvrés du 07/12/2026 au 26/02/2027, mois par mois :

*Exemple résolu (site de mangues de la démonstration) : mai 2027 compte 19 jours ouvrés, soit 21 jours du lundi au vendredi moins l'Ascension et le lundi de Pentecôte.*

| periode | jours_ouvres |
|---|---|
| 12/2026 | 26 |
| 01/2027 | 20 |
| 02/2027 | 28 |
| total   | 84 |

Jours non travaillés (fériés, fermeture, absences) :

TODO(TP4.1-b)

Dans planning.gan, saisissez les absences dans les « Jours de congés » de chaque personne.


## TP4.2 La capacité

capacite = (jours_ouvres − absences) × affectation, en jours-personne. L'affectation est la part du temps que la personne donne au projet (TP4/donnees.md, « Les personnes »), et non sa part sur une tâche.

| ressource | periode | jours_ouvres | absences | affectation | capacite |
|---|---|---|---|---|---|
| ANA | 12/2026 | 26 | 0 | 0.5 | 13 |
| ANA | 01/2027 | 30 | 0 | 0.5 | 15 |
| ANA | 02/2027 | 28 | 0 | 0.5 | 14 |
| DEV1 | 12/2026 | 26 | 0 | 1 | 26 |
| DEV1 | 01/2027 | 30 | 0 | 1 | 30 |
| DEV1 | 02/2027 | 28 | 3 | 1 | 25 |
| DEV2 | 12/2026 | 26 | 0 | 0.8 | 20.8 |
| DEV2 | 01/2027 | 30 | 0 | 0.8 | 24 |
| DEV2 | 02/2027 | 28 | 0 | 0.8 | 18.4 |
| TEST | 12/2026 | 26 | 0 | 0.75 | 19.5|
| TEST | 01/2027 | 30 | 0 | 0.75 | 22.50 |
| TEST | 02/2027 | 28 | 2 | 0.75 | 19.50 |
| KARIM | 12/2026 | 26 | 0 | 0.5 | 13 |
| KARIM | 01/2027 | 30 | 0 | 0.5 | 15 |
| KARIM | 02/2027 | 28 | 0 | 0.5 | 14 |

Ressource dont la capacité est inférieure à la charge du mois : TODO(TP4.2-c)


## Bonus

TP4.B1 (TP4/donnees.md, section « Bonus ») : TODO(TP4.B1)
KARIM:
- JANVIER: 12.5 de capacité
- FEVRIER: 11.5 de capacité

TP4.B2 (TP4/donnees.md, section « Bonus 2 ») : TODO(TP4.B2)
| ressource | periode | jours_ouvres | absences | affectation | capacite |
|---|---|---|---|---|---|
| ANA |01/2027|	29 |	0 |	0.5 | 14.5
| DEV1 |01/2027| 29 |	0	| 1 | 29
| DEV2 |01/2027|	29 |	0 |	0.8 | 23.2
| TEST |01/2027|	29 |	0 |	0.75 | 21.75
| KARIM	|01/2027|	29 |	0	| 0.5 | 14.5
