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
- **Espaces** isolés (marques), 2 par défaut : **Anfama Consulting** (bleu, `blankSpace()` = 8 sujets + équipe complète), **Anfama Studio** (orange, `emptySpace()` = Anthony seul, aucun sujet). L'utilisateur peut en **créer d'autres** via le bouton « ＋ » (`openAddSpace`/`createSpace`) → toujours `emptySpace()` (minimal). Ordre dans `APP.order` (**réordonnable par glisser-déposer** des onglets : `spaceDragStart`/`spaceDrop`), libellés/couleurs dans `APP.meta` (exposés via les globales `SPACE_ORDER` / `BRANDS`). Bascule via `#spaces` (`switchSpace`). Données de chaque espace dans `APP.spaces[<clé>]` = `{team, topics, projects, parking}`. *(L'ancien espace « Groupe » a été retiré.)*
- **Équipe par défaut** (`DEFAULT_TEAM`) : Anthony (CEO), Charlie, Florence, **Lorène** (Chef de projet · SEO). `migrateMoi(sp)` renomme automatiquement l'ancien membre « Moi » en « Lorène » au chargement (équipe + références `votes`/`owners`/`tasks.who`/`note.who`).
- **Navigation latérale** : les onglets de phase sont dans `#side` (colonne gauche de `#layout`), **rétractable** via `#navToggle` (`toggleNav`/`applyNavState`, préférence dans `localStorage` clé `anf_navcol`, repli auto en CSS < 720px). Plus de barre horizontale en haut.
- L'objet **`S`** porte l'UI (dont `catFilter`, état du Gantt : `gView`/`gFocus`/`gSpan`/`gYear`, et le mode sélection : `selMode`/`selected`) + des références vers l'espace actif (`S.team/topics/projects/parking` → `APP.spaces[APP.active]`). `persist()` resynchronise `S` → espace actif avant sauvegarde.
- **Thème de marque** par espace via `applyTheme` (réécrit `--orange` / `--orange-lt`).
- **Filtre par type** global (`S.catFilter`, `catFilterBar`/`matchCat`) disponible sur toutes les phases : Marketing, RH, Process, Commercial, Stratégie, Gestion, Studio.
- Persistance via le wrapper **`store`**, clé **`anf_ws4`** : **`localStorage` prioritaire** (lecture + écriture synchrone fiable), `window.storage` en **repli** seulement. Migration depuis `anf_ws3` → Consulting, puis `anf_ws2`. Sonde au démarrage (`storageProbe`) → bannière `#storageWarn` si stockage bloqué ; témoin `#saveDot` (« 💾 Enregistré », `flashSaved()` après chaque `persist()`).
- 5 phases : Brainstorming (cartes draggables, clic = menu personnes, boutons 📌 puis 🗑 à droite ; **mode sélection multiple** : ☑ Sélectionner / Tout sélectionner / Supprimer N — `toggleSelMode`/`selectAll`/`delSelected`) → **Matrice Impact/Effort** (glisser-déposer) → Projets (**tous les sujets non parkés** y figurent, priorisés en tête puis « À prioriser » — création de projet directe sans passer par la matrice) → Roadmap (**Gantt** : vues Mois ↔ Semaines via menu déroulant, **années 2026–2030** avec sélecteur Année toujours visible (`S.gYear`, `gSetYear`/`gYearShift`), vue Mois = les 12 mois de l'année choisie, zoom 1/2/3 mois en vue Semaines, clic sur un mois pour drill ; **fiche latérale** ; **réordonnement des lignes** par glisser de la barre de gauche (`rowDragStart`/`reorderProjects`, poignée ⠿) ; **barres déplaçables/redimensionnables dans les DEUX vues** (`startBarDrag` en Mois, `startBarDragWk` en Semaines, snap au mois) ; **liaison de projets** via `p.links[]` — `toggleLink`/`linkGroup`, trait SVG `drawGanttLinks`, déplacer une barre déplace tout le groupe lié en gardant les écarts ; **menu Exporter ▾** (`toggleExpMenu`) = 4 formats : texte (`exportRm`), CSV (`exportCsv`), Excel XML (`exportXls`), PDF via impression (`exportPdf`)) → **Parking Lot** (tableau liège avec **3 fausses punaises** `.deco-pin`, post-it épinglés ; clic sur l'auteur = menu équipe `openNotePeople`/`toggleNotePerson`, `note.who[]`).
- La **navigation entre phases** se fait uniquement par les **onglets** de la colonne latérale (`go(n)`) ; les boutons « ← Retour / Prioriser → / Projets → / Roadmap → » ont été retirés des en-têtes de phase.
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
