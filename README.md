# Politiques économiques françaises, 1981-2026 : d'où vient la dette ?

Projet de fin de parcours **Google Data Analytics Professional Certificate**.
Auteur : Christophe Gutter.

**Visualisation (Tableau Public) :**
https://public.tableau.com/app/profile/christophe.gutter/viz/Politiques_economiques_extraits/Histoire1981-2026

## Question

Quelles politiques économiques menées en France depuis 1981 ont fait monter la dette publique, et lesquelles ont eu un effet mesurable sur l'emploi, le pouvoir d'achat et les inégalités ? L'objectif final est de disposer d'une grille factuelle pour juger les programmes de la présidentielle 2027.

## Démarche (six étapes du cours)

| Étape | Contenu |
|---|---|
| **Ask** | Question métier, cinq questions d'analyse, limites annoncées (une coïncidence n'est pas une cause). |
| **Prepare** | Données officielles : Insee (comptes nationaux base 2020, enquête Emploi, ERFS), Commission européenne (AMECO), évaluations de mesures (Cour des comptes, OFCE, IPP, France Stratégie). Grille ROCCC dans `data/sources.csv`. |
| **Process** | Nettoyage dans Google Sheets et Tableau, documenté ligne par ligne dans `data/journal_nettoyage.csv`. |
| **Analyze** | Variation de la dette en points de PIB, solde moyen par orientation hors années de crise, coût par emploi créé, niveau de preuve des mesures, comparaison avec six voisins européens. |
| **Share** | Histoire Tableau en 7 points : lexique, dette, finances publiques, France et voisins, impact social, mesures, conclusions. |
| **Act** | Grille de cinq questions pour évaluer chaque promesse électorale de 2027. |

## Principaux résultats

1. **La dette monte par paliers et ne redescend jamais** : de 22,6 % du PIB en 1981 à 115,7 % en 2025 (+93,1 points). Les trois années de crise (1993, 2009, 2020) expliquent environ 40 % de la hausse.
2. **Le budget n'a jamais été à l'équilibre depuis 1981**, quelle que soit l'orientation des gouvernements.
3. **Le problème est français, pas européen** : même croissance (1,8 % par an) et même chômage que la moyenne de six voisins (Allemagne, Italie, Espagne, Pays-Bas, Belgique, Royaume-Uni) sur 1981-2025, mais un déficit plus élevé 30 années sur 32 depuis 1995. La dette française est passée de 25 points sous la moyenne des voisins à 23 points au-dessus.
4. **Bilan social contrasté** : taux d'emploi record en 2025, pauvreté au plus haut depuis 1996.
5. **Le ciblage compte** : environ 13 k€ par emploi pour les allègements de cotisations sur les bas salaires (1993-1996), contre environ 200 k€ pour le CICE. 10 mesures sur 34 n'ont jamais été évaluées.

## Données (`data/`)

| Fichier | Grain | Source |
|---|---|---|
| `series_annuelles.csv` | une année, 1981-2026 | Insee, comptes nationaux base 2020 |
| `gouvernements.csv` | un gouvernement (22) | dates officielles ; orientation = classement de l'auteur |
| `indicateurs_sociaux.csv` | une année, 1981-2025 | Insee (enquête Emploi, ERFS, comptes nationaux) |
| `mesures.csv` | une mesure (34) | Cour des comptes, OFCE, IPP, France Stratégie, Insee |
| `comparaison_1981_2026.csv` | un pays et une année | Commission européenne, AMECO (novembre 2026) |
| `comparaison_internationale.csv` | un pays et une année, 1975-1990 | AMECO (test de la relance de 1981) |
| `sources.csv` | une source | documentation |
| `journal_nettoyage.csv` | une opération de nettoyage | journal du projet |

Les décimales utilisent le point. Les cellules vides sont des valeurs absentes, pas des zéros.

## Limites

- Le classement offre / demande / mixte / consolidation est un jugement de l'auteur, pas une donnée officielle.
- Les relances coïncident avec les crises, qui creusent elles-mêmes le déficit : les écarts par orientation ne prouvent pas un effet causal.
- Données 2025 provisoires, 2026 en prévision ; ruptures de série Insee sur la pauvreté et les inégalités (2010, 2012, 2020).
- Solde public disponible pour tous les pays de comparaison à partir de 1995 seulement ; dette allemande avant 1991 = Allemagne de l'Ouest.
- Une partie des montants et des effets des mesures provient de synthèses de rapports, avec un niveau de preuve indiqué pour chacune.

## Outils

Google Sheets (préparation et nettoyage), Tableau Desktop Public Edition (visualisation), DBnomics (accès aux séries AMECO).
