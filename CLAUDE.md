# CLAUDE.md — Anfama Workshop

Outil de workshop stratégique pour **Anfama Consulting** (agence digitale, Nantes).
Application web **mono-fichier**, sans build ni dépendances.

## Fichiers
- **`anfama-workshop.html`** — l'application (HTML + CSS + JS vanilla, tout-en-un). Livrable principal.
- `index.html` — redirige vers `anfama-workshop.html`.
- `anfama-workshop.md` — déroulé / documentation du workshop.
- `HANDOFF.md` — état d'avancement + journal des modifications (à tenir à jour, voir règle ci-dessous).
- `README.md` — présentation du dépôt.

## Architecture
- **Espaces** isolés (marques), 2 par défaut : **Anfama Consulting** (bleu), **Anfama Studio** (orange). L'utilisateur peut en **créer d'autres** via le bouton « ＋ » (`openAddSpace`/`createSpace`, nom + couleur). Ordre dans `APP.order`, libellés/couleurs dans `APP.meta` (exposés via les globales `SPACE_ORDER` / `BRANDS`). Bascule via `#spaces` (`switchSpace`). Données de chaque espace dans `APP.spaces[<clé>]` = `{team, topics, projects, parking}`. *(L'ancien espace « Groupe » a été retiré.)*
- L'objet **`S`** porte l'UI (dont `catFilter`, état du Gantt : `gView`/`gFocus`/`gSpan`/`gYear`, et le mode sélection : `selMode`/`selected`) + des références vers l'espace actif (`S.team/topics/projects/parking` → `APP.spaces[APP.active]`). `persist()` resynchronise `S` → espace actif avant sauvegarde.
- **Thème de marque** par espace via `applyTheme` (réécrit `--orange` / `--orange-lt`).
- **Filtre par type** global (`S.catFilter`, `catFilterBar`/`matchCat`) disponible sur toutes les phases : Marketing, RH, Process, Commercial, Stratégie, Gestion, Studio.
- Persistance via le wrapper **`store`** (`window.storage` + repli `localStorage`), clé **`anf_ws4`** (migration depuis `anf_ws3` → espace Consulting, puis `anf_ws2`).
- 5 phases : Brainstorming (cartes draggables, clic = menu personnes, boutons 📌 puis 🗑 à droite ; **mode sélection multiple** : ☑ Sélectionner / Tout sélectionner / Supprimer N — `toggleSelMode`/`selectAll`/`delSelected`) → **Matrice Impact/Effort** (glisser-déposer) → Projets (**tous les sujets non parkés** y figurent, priorisés en tête puis « À prioriser » — création de projet directe sans passer par la matrice) → Roadmap (**Gantt** : vues Mois ↔ Semaines via menu déroulant, **années 2026–2030** avec sélecteur Année toujours visible (`S.gYear`, `gSetYear`/`gYearShift`), vue Mois = les 12 mois de l'année choisie, zoom 1/2/3 mois en vue Semaines, clic sur un mois pour drill ; **fiche latérale** ; **réordonnement des lignes** par glisser de la barre de gauche (`rowDragStart`/`reorderProjects`, poignée ⠿) ; **barres déplaçables/redimensionnables dans les DEUX vues** (`startBarDrag` en Mois, `startBarDragWk` en Semaines, snap au mois) ; **liaison de projets** via `p.links[]` — `toggleLink`/`linkGroup`, trait SVG `drawGanttLinks`, déplacer une barre déplace tout le groupe lié en gardant les écarts ; export texte + **CSV**) → **Parking Lot** (tableau liège, post-it épinglés ; clic sur l'auteur = menu équipe `openNotePeople`/`toggleNotePerson`, `note.who[]`).
- La **navigation entre phases** se fait uniquement par les **onglets** (`go(n)`) ; les boutons « ← Retour / Prioriser → / Projets → / Roadmap → » ont été retirés des en-têtes de phase.
- Aucune étape de build : ouvrir le fichier directement, ou `python -m http.server 8765` puis `http://localhost:8765/anfama-workshop.html`.

## Conventions
- Langue : **français** (UI, commentaires, communication).
- Tout reste dans un seul fichier HTML, **vanilla JS** (pas de framework).
- Tester chaque changement dans la prévisualisation avant de conclure.

## Règle de mise à jour de la documentation
> Objectif : garder `HANDOFF.md` à jour pour la continuité.

1. **À chaque mise à jour importante** (nouvelle fonctionnalité, changement de comportement notable) : **demander à l'utilisateur** s'il faut mettre à jour `HANDOFF.md`, puis le faire si oui.
2. **Toutes les 5 modifications** : mettre à jour `HANDOFF.md` **automatiquement**, sans demander.
3. Une « modification » = un changement appliqué au projet (fonctionnalité, correctif, ajustement). Incrémenter le **compteur** dans `HANDOFF.md` à chaque modification ; déclencher la mise à jour auto quand le total atteint un multiple de 5.
