# Évolution de l'IED et de ses composantes — 2015–2023

*Économie Homéostatique, WP V1.0. Résultats sous hypothèses, produits par `analyse/evolution_ied.py` à partir des séries Eurostat du dossier `calibration/`, avec les sous-indicateurs, les repères et les fonctions de `SENSIBILITE_IED.md`. Configuration de référence, IBD supposé égal à 1 et constant. Chaque année est mesurée sans recul ; les repères sont fixes.*

Ces séries décrivent l'évolution passée des pressions mesurées. Elles permettent de borner des tendances ; elles ne renseignent ni la réponse de S au coefficient de régulation u, ni la dynamique F.

## 1. Couverture

| Année | Pays complets | IED moyen du panel |
|---|---|---|
| 2015 | 18 | 0,65 |
| 2016 | 19 | 0,66 |
| 2017 | 19 | 0,64 |
| 2018 | 20 | 0,63 |
| 2019 | 20 | 0,64 |
| 2020 | 19 | 0,65 |
| 2021 | 19 | 0,64 |
| 2022 | 19 | 0,65 |
| 2023 | 19 | 0,68 |

Panel : 16 pays complets chaque année de 2015 à 2023 (AT, CZ, DE, ES, FI, FR, HR, HU, IE, IT, LV, PL, PT, RO, SE, SK). Les moyennes et les tendances décrivent ces pays seulement.

## 2. IED de référence par année

| Pays | 2015 | 2016 | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 |
|---|---|---|---|---|---|---|---|---|---|
| PT | 0,74 | 0,75 | 0,73 | 0,73 | 0,73 | 0,75 | 0,72 | 0,78 | 0,78 |
| IT | 0,77 | 0,77 | 0,77 | 0,77 | 0,77 | 0,79 | 0,76 | 0,76 | 0,77 |
| ES | 0,70 | 0,71 | 0,69 | 0,69 | 0,69 | 0,70 | 0,70 | 0,75 | 0,76 |
| SK | 0,72 | 0,72 | 0,72 | 0,70 | 0,71 | 0,71 | 0,71 | 0,71 | 0,76 |
| DE | 0,65 | 0,66 | 0,66 | 0,67 | 0,69 | 0,69 | 0,69 | 0,72 | 0,75 |
| AT | 0,66 | 0,65 | 0,67 | 0,67 | 0,68 | 0,68 | 0,68 | 0,68 | 0,71 |
| FR | 0,66 | 0,66 | 0,65 | 0,66 | 0,66 | 0,68 | 0,66 | 0,68 | 0,71 |
| CZ | 0,64 | 0,64 | 0,63 | 0,64 | 0,63 | 0,67 | 0,65 | 0,65 | 0,70 |
| SE | 0,65 | 0,65 | 0,63 | 0,64 | 0,65 | 0,64 | 0,65 | 0,67 | 0,70 |
| HU | 0,67 | 0,67 | 0,63 | 0,61 | 0,60 | 0,62 | 0,61 | 0,65 | 0,68 |
| HR | 0,69 | 0,74 | 0,67 | 0,66 | 0,65 | 0,66 | 0,64 | 0,63 | 0,64 |
| PL | 0,65 | 0,64 | 0,62 | 0,61 | 0,63 | 0,63 | 0,61 | 0,63 | 0,64 |
| LV | 0,59 | 0,60 | 0,58 | 0,57 | 0,58 | 0,58 | 0,55 | 0,56 | 0,60 |
| FI | 0,54 | 0,53 | 0,53 | 0,52 | 0,54 | 0,54 | 0,53 | 0,55 | 0,57 |
| RO | 0,65 | 0,65 | 0,64 | 0,60 | 0,57 | 0,57 | 0,54 | 0,55 | 0,55 |
| IE | 0,47 | 0,46 | 0,44 | 0,45 | 0,41 | 0,44 | 0,47 | 0,49 | 0,50 |

## 3. Variation 2015–2023 et décomposition

La variation de ln IED se répartit exactement entre l'IEE et l'IRNR (moyenne géométrique à poids égaux, IBD constant) : contribution = ⅓ × variation du logarithme de la composante. Les colonnes des sous-indicateurs donnent la variation de la grandeur mesurée par habitant (une baisse est une pression plus faible).

| Pays | IED 2015 | IED 2023 | Variation | Pente / an | Contribution IEE | Contribution IRNR | CO2 | Azote | Phosphore | Matière totale |
|---|---|---|---|---|---|---|---|---|---|---|
| DE | 0,65 | 0,75 | +14,5 % | 0,0108 | 0,116 | 0,019 | −19 % | −40 % | −62 % | −8 % |
| CZ | 0,64 | 0,70 | +10,0 % | 0,0059 | 0,098 | −0,003 | −15 % | −41 % | −42 % | +1 % |
| FR | 0,66 | 0,71 | +8,2 % | 0,0053 | 0,069 | 0,010 | −15 % | −18 % | −37 % | −4 % |
| ES | 0,70 | 0,76 | +8,1 % | 0,0058 | 0,087 | −0,009 | −13 % | −29 % | −43 % | +4 % |
| SE | 0,65 | 0,70 | +7,5 % | 0,0048 | 0,046 | 0,027 | −28 % | −9 % | −13 % | −10 % |
| AT | 0,66 | 0,71 | +7,3 % | 0,0051 | 0,043 | 0,028 | −9 % | −10 % | −35 % | −11 % |
| IE | 0,47 | 0,50 | +6,3 % | 0,0046 | 0,058 | 0,003 | −3 % | −23 % | −25 % | −1 % |
| PT | 0,74 | 0,78 | +5,6 % | 0,0044 | 0,062 | −0,008 | −23 % | −19 % | −30 % | +3 % |
| FI | 0,54 | 0,57 | +4,7 % | 0,0029 | 0,039 | 0,007 | −28 % | −3 % | −8 % | −2 % |
| SK | 0,72 | 0,76 | +4,6 % | 0,0017 | 0,023 | 0,022 | −4 % | −8 % | −16 % | −10 % |
| HU | 0,67 | 0,68 | +1,2 % | −0,0011 | 0,046 | −0,034 | +2 % | −15 % | −32 % | +17 % |
| LV | 0,59 | 0,60 | +1,2 % | −0,0024 | 0,006 | 0,006 | −17 % | +13 % | −1 % | −3 % |
| IT | 0,77 | 0,77 | −0,1 % | −0,0004 | 0,003 | −0,004 | −8 % | +4 % | +3 % | +2 % |
| PL | 0,65 | 0,64 | −1,9 % | −0,0015 | −0,001 | −0,018 | −3 % | +11 % | −5 % | +8 % |
| HR | 0,69 | 0,64 | −7,7 % | −0,0100 | −0,025 | −0,055 | +26 % | +6 % | −1 % | +28 % |
| RO | 0,65 | 0,55 | −14,5 % | −0,0150 | −0,082 | −0,075 | +20 % | +31 % | +65 % | +34 % |

## 4. Robustesse du sens de la variation

Pour chaque pays, nombre des 96 configurations de la grille (normalisation, agrégation, pondérations, repère IRNR ; IBD = 1) où l'IED augmente, diminue ou ne varie pas entre 2015 et 2023. « Stable » regroupe surtout les configurations où l'IED est nul les deux années (normalisation linéaire).

| Pays | Hausse | Baisse | Stable | Sens en référence |
|---|---|---|---|---|
| AT | 64 | 0 | 32 | hausse |
| CZ | 64 | 0 | 32 | hausse |
| DE | 64 | 0 | 32 | hausse |
| ES | 64 | 0 | 32 | hausse |
| FI | 64 | 0 | 32 | hausse |
| FR | 64 | 0 | 32 | hausse |
| HR | 0 | 64 | 32 | baisse |
| HU | 58 | 6 | 32 | hausse |
| IE | 64 | 0 | 32 | hausse |
| IT | 50 | 14 | 32 | baisse |
| LV | 48 | 16 | 32 | hausse |
| PL | 28 | 36 | 32 | baisse |
| PT | 64 | 0 | 32 | hausse |
| RO | 0 | 64 | 32 | baisse |
| SE | 64 | 0 | 32 | hausse |
| SK | 64 | 0 | 32 | hausse |

## 5. Codes limitant la lecture des tendances

Termes portant un code de rupture de série (b) ou de définition différente (d) sur la période ; la variation correspondante mêle évolution mesurée et changement de méthode.

- **AT** : 2022 N engrais minéraux (t) : d ; 2022 P engrais minéraux (t) : d ; 2023 N engrais minéraux (t) : d ; 2023 P engrais minéraux (t) : d
- **PL** : 2020 population (milliers) : b ; 2022 population (milliers) : b
- **SK** : 2021 population (milliers) : b

## 6. Lecture

- En configuration de référence, l'IED augmente entre 2015 et 2023 pour 12 des 16 pays du panel ; pour 10 d'entre eux, aucune configuration de la grille ne donne de baisse.
- Une hausse de l'IED signale une baisse des pressions mesurées par habitant rapportées à des repères fixes ; elle ne dit pas que le niveau 1 est approché, ni que l'état biophysique s'améliore (l'IBD n'est pas mesuré).
- Les données sont publiées avec un délai de un à deux ans et révisées ; une série temporelle de l'IED dépend du millésime de téléchargement.
