# ARGUS – Rapport de mission Phase 0 (template LaTeX modulaire)

Rapport rédigé en anglais, sur le ton d'un chef de projet CNES qui présente sa Phase 0 à un panel NASA, et structuré selon le guide UE5 (T. Garnier) : parties Why / How / Can it be done, sections 1 à 10, livrables K1 à K10.

## Compiler

- **Overleaf** : importer le zip, document principal = `main.tex`, compilateur **pdfLaTeX**. La bibliographie (BibTeX) passe automatiquement.
- **En local** : `pdflatex main` → `bibtex main` → `pdflatex main` → `pdflatex main` (ou `latexmk -pdf main.tex`).

## Arborescence

```
main.tex                      ← fichier maître : uniquement des \input
config/
  preamble.tex                ← packages
  style.tex                   ← couleurs, titres, encadrés, macros (\tbd, \tbc, \argusfig, \teamnote…)
  parameters.tex              ← TOUS les chiffres clés (une seule source de vérité)
frontmatter/                  ← page de titre, contrôle documentaire, sommaire, fact sheet (K1), executive summary (K2)
sections/
  01_mission/                 ← 1  besoin et objectifs   (context, stakeholders, objectives, success_criteria)
  02_state_of_art/            ← 2  état de l'art          (literature_review, low_trl_review, innovation)
  03_traceability_payload/    ← 3  STM + charge utile     (stm, payload_overview, payload_camera_ml, payload_lidar,
                                                           payload_laser, payload_femtosat, payload_performance)
  04_mission_design/          ← 4  exigences, analyse de mission, ConOps
  05_iterations/              ← 5  itérations, trades, decision log, modèle IDM-CIC, outils IA
  06_baseline/                ← 6  architecture, sous-systèmes (subsystems/ : un fichier par sous-système), budgets
  07_data_management/         ← 7  DMP (flux, produits, budgets, interfaces, fiabilité, archive)
  08_management/              ← 8  organisation, planning (Gantt), coûts
  09_risks/                   ← 9  registre, matrice, descopes
  10_conclusions/             ← 10 conclusions
backmatter/                   ← acronymes, references.bib, annexes K4/K5/K6/K9/K10
figures/                      ← tes images (voir figures/LISEZMOI.txt)
```

Chaque dossier de section a un fichier « chapeau » (ex. `sections/01_mission/mission.tex`) qui contient le `\section{…}`, le *key message* et les `\input` des sous-parties. Pour ajouter une sous-partie : créer le fichier, puis ajouter `\input{sections/01_mission/mon_fichier}` dans le chapeau. **Les chemins des `\input` partent toujours du dossier de `main.tex`.**

## Les macros utiles

| Macro | Effet |
|---|---|
| `\tbd` | marque rouge **[TBD]** (valeur à définir) |
| `\tbc{valeur}` | valeur proposée + **(TBC)** orange (à confirmer) |
| `\argusfig[largeur]{nom}{légende}{label}` | insère `figures/nom.pdf/.png/.jpg` ; si le fichier n'existe pas, dessine un cadre « Figure placeholder » avec le nom attendu |
| `\teamnote{…}` | encadré jaune « à faire » pour l'équipe ; tous masqués d'un coup avec `\showteamnotesfalse` dans `main.tex` |
| `keymessage`, `openpoint`, `panelask` | encadrés « Key message », « Open point », « Request to the panel » |
| `\reqid{MIS-010}` | identifiants d'exigences, décisions, trades, risques |

**Règle d'or** : un chiffre clé se change dans `config/parameters.tex`, jamais à la main dans le texte. La fact sheet et l'executive summary restent ainsi identiques au corps du rapport (exigence du guide, carte F).

## Points que le rapport signale (à trancher par l'équipe)

1. **Masse du débris** : < 1 kg (PS/OR), < 50 g et 100 g (PDR), 10 g (IDM-CIC). Le rapport retient une enveloppe ≤ 50 g (TBC).
2. **Bilan de masse** : avec la vraie batterie (2,6 kg) et toutes les marges, on arrive à 9,94 kg. Il reste 2,06 kg sous 12 kg pour LiDAR, ADCS, EPS, radio, thermique et harnais. C'est la marge la plus serrée.
3. **Tir de 12 s** : sur 50 g, il pousse la cible à 43 m, hors du domaine caméra (2–10 m). Le rapport propose des rafales de 0,1 à 1 s.
4. **Tir en éclipse vs caméra passive** : sans illumination, la caméra ne voit pas la cible (trade T-05).
5. **Un seul femtosat sans propulsion** : une seule campagne possible, alors que le bilan énergie suppose un tir par semaine (trade T-06).
6. **Laser 1 kW sur un 6U** : c'est environ 20 fois la puissance du concept industriel JSAT/RIKEN (< 50 W). Le trade T-08 et le descope DS-3 (100 W) montrent que la mission seuil tient quand même.
7. **Modèle IDM-CIC V2 incomplet** : laser et LiDAR à 0 W, pas d'ADCS, d'EPS, d'émetteur ni de thermique.

Tous les calculs refaits sont détaillés dans l'annexe A (K4).

## Avant de rendre

- Remplir les `[TBD]` (noms PM/PI/SE dans `parameters.tex`, retours de revue, scores des trades, coûts).
- Ouvrir et vérifier chaque référence (`references.bib`, entrées marquées `VERIFY`).
- Compléter la déclaration IA (annexe G, K10) et le tableau 5.5 : la structure et une première rédaction ont été faites avec Claude (Anthropic).
- Passer `\showteamnotesfalse` dans `main.tex`.
