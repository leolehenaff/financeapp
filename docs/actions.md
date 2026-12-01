# Actions

Deux listes, deux endroits, pas de double saisie.

- **Sans date** : ici, à la main. Points à trancher, démarches, mise en place, corrections.
- **Avec échéance** : dans la table `actions` de la base, affichées dans l'app (Journal et « Ce mois » à 30 jours). Pour les lire :

```bash
npx tsx -e 'import { config } from "dotenv"; config({ path: ".env.local", quiet: true }); const { db } = await import("./lib/db"); for (const a of (await db.execute("SELECT due_date, status, section, title FROM actions ORDER BY due_date")).rows) console.log(Object.values(a).join(" | "));'
```

Une action faite ou abandonnée se supprime d'ici ; son contexte reste dans [journal.md](journal.md). Une action sans date qui reçoit une échéance passe en base.

## Mise en place des flux (une fois)

- [x] Léo : virement automatique vers PEA (1 350 €, 1 600 € depuis le 24/11/2026) au 1er du mois (fait le 13/10/2026), suspendu le 01/11/2026 pendant le transfert du PEA, à recréer vers le PEA Bourso à l’arrivée. Les ordres ne sont pas automatisables chez Banque Populaire : passés à la main chaque 1er selon la répartition posée par `/mois`.
- [x] Léo : DCA Bitstack 250 €/mois activé le 13/10/2026, premier prélèvement le 01/11/2026 (pas de DCA en octobre).
- [ ] Julie : virement automatique 1 850 € au 1er du mois, ordre MSCI World.
- [ ] Première vérification : au 1er novembre, le coût d'achat cumulé dans l'app a augmenté d'environ 3 700 €.

## Points ouverts (à trancher)

- [ ] Virement Julie 1 850 €/mois vers son PEA Trade Republic (conversion CHF→EUR via son compte Wise existant, pas BCGE).
- [ ] Blast : vérifier après le 30/11 que l'accès au suivi des participations et aux reportings reste ouvert (Blast Army, AUUM, Finisterestes, synthèses Madelin 2026 attendues début 2027).
- [ ] Moriah : exercer ou non l'option sur 10 % supplémentaires à 300 €. Si exercée : achat de 300 € plus apport sur Start-up Léo.
- [x] PEA Léo : transfert de Banque Populaire vers BoursoBank, terminé le 01/12/2026 (espèces arrivées chez Bourso), mandat signé le 23/10/2026 (pris en charge par BP le 06/11/2026, frais de 150 € débités sur le PEA ; lignes cotées parties le 16/11, Blast Army 1 et 2, Air Liquide et Engie au nominatif parties le 17/11 et arrivées chez Bourso le 26/11), PEA transféré en entier sans vente préalable (Blast Army 1 et 2 comprises). Pendant le transfert, aucun ordre ni versement : virement permanent BP suspendu le 01/11, les 1 350 € mensuels attendent sur le compte courant. À l’arrivée : verser 1 600 € chaque mois à la main par « Virement depuis un compte externe » depuis l'app Bourso (pas de virement permanent possible vers un PEA Bourso, ni de RIB du PEA), investir d’un coup les mensualités en attente (#21), demander sous 3 mois le remboursement des frais de transfert BP, investir les espèces en ETF Amundi (courtage 0 € à l'achat), recaler l'action #18 (reliquat Capgemini) et la tranche Capgemini du 31/01 si le transfert la bloque.

## Démarches administratives

- [ ] Déclaration 2026 commune (mariés depuis mai 2026) : salaire suisse de Julie en 2047 + 2042 C, crédit d'impôt égal à l'impôt français.
- [ ] À la naissance, dans le mois : acte de naissance aux RH pour passer au barème C1N (≈ 120 à 160 CHF/mois de gain).
- [ ] À la naissance : demander les allocations familiales genevoises via l'employeur (différentiel ≈ 311 CHF/mois + allocation de naissance ≈ 2 000 CHF).
- [ ] Don parents 15 k€ : formulaire 2735 dans le mois suivant le virement.
- [ ] Déclaration 3916 pour BCGE et tout nouveau compte suisse (déclaration 2027).
- [ ] Naissance : déclaration CAF, vérification PAJE.
- [ ] Crèche Épagny : place confirmée pour fin mars 2027.
- [ ] Crédit d'impôt frais de garde activé sur la déclaration 2028.

## Corrections de données dans l'app

- [x] Lignes Julie (PEE ×2, Livret A) : reconstruites depuis les opérations CIC et les relevés Banque Populaire le 13/10/2026.
