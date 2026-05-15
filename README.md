# notaire-be

**Skill Claude pour l'assistance en français sur le notariat belge** — *A Claude skill providing French-language guidance on Belgian notarial matters.*

> ⚠️ **Avertissement juridique — à lire en premier**
>
> Cette skill **ne constitue pas un conseil juridique** et **ne remplace en aucun cas la consultation d'un notaire**. Elle aide à comprendre la structure d'une opération, à estimer des ordres de grandeur et à préparer une discussion avec un professionnel.
>
> Le droit fiscal et notarial belge évolue **très fréquemment** (réformes régionales, lois-programmes annuelles, refonte du Code civil). **Tout taux, seuil, barème ou délai cité doit être vérifié sur une source officielle à la date de l'opération.** Aucune réponse produite avec l'aide de cette skill n'est opposable. Seul un notaire instrumentant peut délivrer un décompte ou un acte définitif.
>
> Les auteurs et contributeurs déclinent toute responsabilité quant à l'usage qui serait fait de ce contenu.

---

## Ce que fait cette skill

Assistance **en français** sur les principaux domaines du **notariat belge** :

- **Immobilier** — achat/vente, offre, compromis, acte authentique, droits d'enregistrement (Bruxelles / Flandre / Wallonie), abattement habitation propre.
- **Succession & donation** — dévolution, réserve héréditaire, déclaration de succession, donations mobilières/immobilières, pactes successoraux, planification.
- **Régimes matrimoniaux** — régime légal, séparation de biens, communauté universelle, cohabitation légale/de fait, divorce et liquidation-partage.
- **Sociétés (CSA)** — constitution et cession de SRL/SA/SC, plan financier, apports, pactes d'actionnaires, société patrimoniale.
- **Frais de notaire** — décomposition des quatre composantes, barème dégressif, réductions, provision et décompte.
- **Actes divers** — procurations, mandat extra-judiciaire, hypothèque vs mandat hypothécaire, testaments, déclarations anticipées, acte de notoriété.

La skill applique trois disciplines structurantes : **identifier d'abord la région compétente** (la fiscalité notariale belge est régionalisée), **vérifier tout chiffre sur une source officielle** avant de le communiquer (et, sans accès web, donner la méthode plutôt qu'un montant périmé), et **ne pas céder à la complaisance** (contredire une prémisse fausse, signaler les angles morts).

## Ce que cette skill ne fait pas

- Rédiger un acte authentique ou délivrer une consultation opposable.
- Calculer un montant **exact** de frais (réservé au notaire instrumentant).
- Trancher un litige successoral ou immobilier.
- Conseiller une optimisation fiscale agressive.
- Traiter le notariat d'un **autre pays** (France, Luxembourg, etc.) — périmètre **strictement belge**.
- Répondre à une question **purement fiscale sans acte notarié** (précompte immobilier annuel, impôt sur les plus-values, déclaration IPP).

## Structure du dépôt

```
notaire-be/
├── SKILL.md               # Point d'entrée : cadre, disciplines, routage vers les références
├── immobilier.md          # Ventes/achats, compromis, droits d'enregistrement régionaux
├── succession-donation.md # Successions, donations, déclaration de succession, pactes
├── regime-matrimonial.md  # Régimes matrimoniaux, cohabitation, divorce, liquidation
├── societes-csa.md        # CSA : formes, constitution, plan financier, cessions
├── frais-notaire.md       # Référence canonique des frais et honoraires notariaux
├── divers.md              # Procurations, hypothèques, testaments, déclarations anticipées
├── README.md
└── LICENSE
```

## Fonctionnement

`SKILL.md` est toujours chargé : il porte le cadre de réponse, la règle stricte de vérification web, la note sur la refonte du Code civil, et un **tableau de routage**. Selon le domaine de la question, Claude lit **uniquement le(s) fichier(s) de référence pertinent(s)** (1 à 2 par requête) — l'empreinte contexte reste légère. Chaque référence porte un en-tête de fraîcheur daté et renvoie à la règle de vérification centralisée dans `SKILL.md`.

## Installation

### Claude Code — skill personnel (disponible partout)

```bash
git clone https://github.com/angellaudde/notaire-be.git ~/.claude/skills/notaire-be
```

Le dossier doit s'appeler `notaire-be` (identique au champ `name:` du frontmatter). Au prochain démarrage, la skill apparaît dans la liste des skills disponibles et se déclenche automatiquement sur une question de notariat belge.

### Claude Code — skill de projet

Cloner dans `.claude/skills/notaire-be/` à la racine du projet pour le partager via le dépôt de l'équipe.

### Claude.ai

Importer le dossier comme skill via la fonctionnalité Skills (Capabilities) de votre espace.

## Exemples d'usage

| Question | Comportement attendu |
|---|---|
| « J'achète un appartement à Bruxelles pour 350 000 € (premier achat). Combien de frais de notaire ? » | Identifie la région, lit `immobilier.md`, donne la structure du calcul + ordre de grandeur en flaggant les taux à vérifier sur notaire.be. |
| « Donation mobilière à ma fille en Wallonie : enregistrer ou non ? » | Lit `succession-donation.md`, explique période suspecte 5 ans vs droit de donation, recadre selon l'objectif. |
| « On crée une SRL à deux : rôle du notaire ? » | Lit `societes-csa.md`, détaille l'acte authentique, le plan financier et la responsabilité des fondateurs. |
| « Comment calculer le précompte immobilier ? » | **Ne s'engage pas** : hors périmètre (fiscalité annuelle sans acte notarié). |

## Maintenance & fraîcheur

- **Dernière vérification substantielle : 15 mai 2026.**
- Le contenu est **figé à sa date de vérification** : la règle de vérification web dans `SKILL.md` est la garde-fou principale contre l'obsolescence.
- Chantiers à surveiller (centralisés dans `SKILL.md` › « Principe de prudence ») : réforme wallonne 2028, réforme bruxelloise 2028 (en préparation), loi-programme fiscale 2026 (VVPRbis / réserve de liquidation), Livre 7 du Code civil.
- **Cadence recommandée : audit semestriel**, vu le rythme des réformes belges, et **validation par un notaire praticien** avant tout usage opérationnel sérieux.

## Limitations connues

- **Langue** : assistance et contenu de référence **en français uniquement**. Les questions formulées en néerlandais sont routées correctement mais la réponse reste en français. Pas de contenu néerlandophone/germanophone natif.
- **Périmètre belge strict** ; pas de droit comparé.
- Contenu de référence statique : sans accès web, la skill fournit volontairement une **méthode** plutôt qu'un chiffre définitif.

## Contribuer

Quand une réforme entre en vigueur, **mettre à jour uniquement le fichier de référence concerné** (pas `SKILL.md`, sauf si la logique de routage change). Conserver l'en-tête de fraîcheur daté et la discipline « date + source » pour tout chiffre. Les *pull requests* documentant la source officielle (Moniteur belge, VLABEL, fiscalite.brussels, SPW, notaire.be) sont les bienvenues.

## Licence

Distribué sous licence **MIT** — voir [`LICENSE`](LICENSE). Le contenu est fourni à titre informatif, **sans garantie**, et ne constitue pas un conseil juridique (voir l'avertissement en tête de ce document).

## Remerciements

Skill construite et durcie au fil de plusieurs cycles d'audit (contenu, structure, routage, déclenchement). Toute relecture par un notaire belge praticien est vivement encouragée et créditée.
