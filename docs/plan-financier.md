# Plan financier du foyer

Source : « Plan financier familial » de juillet 2026, actualisé le 12 octobre 2026 avec le salaire suisse de Julie.

## Revenus et dépenses

| Poste | €/mois |
|---|---|
| Revenus Léo (Moriah) | 4 500 |
| Revenus Julie (5 944 CHF nets, moins LAMal 200 CHF, converti, moins mutuelle FR 130 €) | 5 950 |
| Total revenus | 10 450 |
| Coût de vie récurrent | 3 956 |

Détail du coût de vie, repris du plan de juillet 2026 (`docs/plan-financier-juillet-2026.pdf`, relevés d'avril à juin 2026, achats ponctuels retirés) :

| Niveau | Poche | Contenu | €/mois |
|---|---|---|---|
| Incompressible | Crédit immobilier | mensualité | 1 974 |
| | Énergie, eau, internet | Engie, eau, Freebox, Orange | 189 |
| | Assurances | habitation, moto, prêt, auto lissée, frais bancaires | 163 |
| | Abonnements | Spliiit, Apple | 30 |
| Vie courante | Alimentation | courses et restos de nécessité | 560 |
| | Transports | carburant et péages perso (trajets pro sur la carte Moriah) | 325 |
| | Santé courante | soins récurrents | 175 |
| | Soins, maison, animaux | coiffeur, entretien, chats | 200 |
| Loisirs | Loisirs | sorties et restos plaisir | 340 |
| | **Total** | | **3 956** |

Le surplus après coût de vie se répartit selon la règle du plan de juillet : **65 % investissement, 20 % loisirs extra, 15 % imprévus**. Les loisirs extra et les imprévus évitent de puiser dans l'épargne. Les gros achats (mariage, vacances, cadeaux, équipement bébé) vont sur les imprévus, jamais sur l'investissement. Les achats plaisir hors quotidien (vêtements, soins esthétiques) vont sur les loisirs extra.

## Crédit immobilier

Prêt à taux fixe Banque Populaire (réf. 06085109), compte joint. Relevé du 13/10/2026.

| | |
|---|---|
| Capital emprunté | 380 000 € |
| Taux nominal | 3,85 % |
| Souscrit le | 08/07/2024, fonds débloqués le 26/07/2024 |
| Durée | 300 mois, fin le 05/08/2049 |
| Échéance constante | 1 974,44 € le 5 du mois |
| Capital restant dû au 13/10/2026 | 359 554,76 € |

Le crédit n'est pas dans la base : le cockpit suit le patrimoine financier brut, le bien et la dette restent hors périmètre. À revoir si on veut un patrimoine net.

## Phases

| Phase | Période | Charges bébé | Surplus | Investi (65 %) | Loisirs extra (20 %) | Imprévus (15 %) |
|---|---|---|---|---|---|---|
| 1 | oct. à déc. 2026 | 0 | 6 494 | 4 220 | 1 299 | 974 |
| 1 bis | janv. à mars 2027 (naissance 1er janv. : +475 € d'allocs GE et barème C1N) | 250 (courant, crèche pas encore) | 6 719 | 4 370 | 1 344 | 1 008 |
| 2 | dès avril 2027 (crèche) | 1 230 | 5 739 | 3 730 | 1 148 | 861 |

Décision du 12/10/2026 : 3 700 € investis par mois dès octobre, soit exactement les 65 % de phase 2. Le delta (520 puis 670 €/mois) et l'enveloppe imprévus (722 €/mois) s'accumulent sur le compte courant pour le mariage et le bébé, plus l'allocation de naissance genevoise (≈ 2 100 €), soit ≈ 12 k€ en juillet 2027. Mise à jour 12/10 après fiche de paie : net Julie 5 950 €, bébé prévu le 1er janvier 2027, allocations GE ≈ 311 CHF/mois et barème C1N ≈ 140 CHF/mois dès janvier (≈ 475 €).

Correction du 25/11/2026 : les 722 € d'imprévus venaient de la phase 2 du plan de juillet (calculée sur 10 000 € de revenus), et l'enveloppe loisirs extra avait été oubliée. Aux revenus actuels, les enveloppes hors investissement sont celles du tableau ci-dessus. En phase 1, l'argent non investi se répartit ainsi : loisirs extra 1 299 €, imprévus 974 € et delta 521 €. Les imprévus et le delta alimentent la cagnotte mariage et bébé, les loisirs extra non dépensés s'y ajoutent.

## Flux mensuels d'investissement : 3 700 €, à parts égales

| Qui | Poche | Montant | Instrument |
|---|---|---|---|
| Léo | Stock | 1 600 | PEA (Bourso, ETF Amundi à 0 € à l'achat) : S&P 500 (PSP5), MSCI Europe (PCEU), MSCI EM Asia (PAASI), au prorata des écarts géo hors France. Inclut depuis le 24/11/2026 les 250 € de l'ex-poche Start-up (tickets en pause, adhésion Blast non renouvelée) |
| Léo | BTC | 250 | Bitstack |
| Julie | Stock | 1 850 | MSCI World sur son PEA Trade Republic (ouvert 2025, horloge 5 ans lancée). Swissquote écarté le 13/10/2026 |

Virements automatiques au 1er du mois, avant toute dépense. Le plan n'est pas en base (constante `PLAN` dans `lib/queries.ts`, 1 850 € par personne) : l'écran « Ce mois » compare les apports externes du mois à cette cible. La répartition par instrument ci-dessus est indicative : chaque 1er du mois, l'agent la recalcule sur l'écart aux cibles et la pose en actions datées.

## Mariage, juillet 2027

- Coût brut ≈ 40 k€, financé par les Livrets A (34 k€) et le cumul du delta.
- Don parents Léo 15 k€ : formulaire 2735 dans le mois suivant le don.
- Dons des invités : présents d'usage, pas de déclaration.
- Coût net attendu 15 à 20 k€. Livrets à l'été 2027 ≈ 25 k€, soit les 6 mois de dépenses.
- Les Livrets ne sont pas réalloués avant juillet 2027.
- Après le mariage, recharge des Livrets : 1 000 €/mois pris sur le flux Stock (500 chacun) pendant 6 à 8 mois, jusqu'à 25 k€. Simulation du 12/10/2026 : sans ça, Livret tombe à 5 % du patrimoine.

## Bébé, janvier 2027

- Congé maternité : salaire maintenu à 100 % par l'employeur de Julie.
- Crèche multi-accueil Épagny à partir de fin mars 2027, 1 126 € brut, crédit d'impôt 146 €/mois versé en décalé.
- Courant bébé ≈ 250 €/mois dès janvier.
- À faire : déclaration CAF, vérification PAJE, confirmation place en crèche.

## Trajectoire FIRE

- Règle : 3,5 % de retrait brut, soit 28 fois les dépenses annuelles, en euros constants de 2026. La fiscalité des retraits (17,2 % PEA, 30 % CTO et crypto) n'est pas déduite : c'est la marge d'optimisme du modèle.
- Base de dépenses (révision du 12/10/2026) : coût de vie à l'horizon des seuils, enfant d'âge scolaire, 4 550 €/mois (3 956 + 600 : cantine, périscolaire, activités ; la crèche est finie dès 2030), soit 54 600 €/an. Hors crédit (1 974 €/mois) : 31 000 €/an. Le surcoût crèche 2027 à 2030 est une dépense de phase, pas une dépense de rente.
- Seuil hors crédit ≈ 870 k€. Seuil complet ≈ 1,53 M€. Les années affichées dans l'app sont calculées au rendement réel (hypothèses nominales moins 2 % d'inflation), avec 3 700 €/mois supposés indexés. Au 12/10/2026 : seuil hors crédit vers 2035, seuil complet vers 2042.
- Anciens repères (juillet 2026) : 680 k€ et 1,4 M€, calculés sans enfant et en nominal. Abandonnés le 12/10/2026 car trop optimistes.
- La maison est exclue du calcul : sa valeur sert d'apport pour la maison définitive.
- Capital au 12/10/2026 : 272 482 €, coût d'achat 240 826 €.
- Axe d'amélioration (noté le 13/10/2026, pas fait) : seuils nets de fiscalité. La taxe porte sur la part de gain des retraits (17,2 % PEA, 30 % CTO et crypto), soit environ 11 % de frottement sur un portefeuille moitié gain : seuil complet vers 1,70 M€ au lieu de 1,53 M€, 1 à 2 ans de plus. À activer quand Léo le demande.
