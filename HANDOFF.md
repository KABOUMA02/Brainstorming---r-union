# HANDOFF — Anfama Workshop

> Document de passation : où on en est, quoi faire ensuite.
> Mis à jour selon la règle de [`CLAUDE.md`](CLAUDE.md) (question si MAJ importante · auto toutes les 5 modifications).

**Dernière mise à jour :** 11 juin 2026

## État actuel
- Application complète et testée : `anfama-workshop.html`.
- **2 espaces de marque** (Anfama Consulting / Studio) + création libre via bouton « ＋ » et **suppression** via ✕ au survol de l'onglet (impossible de supprimer le dernier). Espaces **réordonnables par glisser-déposer** (ex. mettre Studio en premier). Données isolées, thème de couleur par marque ; nom de l'espace coloré dans l'en-tête. **Consulting** garde ses 8 sujets ; **Studio et tout nouvel espace démarrent minimalistes** (équipe = Anthony seul, aucun sujet — on ajoute au fur et à mesure).
- Équipe par défaut : Anthony (CEO), Charlie, Florence, **Lorène** (Chef de projet · SEO, ex-« Moi », migration auto des données existantes).
- **Navigation latérale gauche rétractable** : les phases (Brainstorming, Matrice, Projets, Roadmap, Parking Lot) sont dans une colonne verticale à gauche, repliable via le bouton « «/» » (préférence conservée, repli auto < 720px). La barre horizontale du haut a été retirée.
- **Filtre par type** (Marketing, RH, Process, Commercial, Stratégie, Gestion, Studio) sur toutes les sections.
- 5 phases : Brainstorming (cartes draggables, clic = menu personnes, 📌 parking, 🗑 supprimer, **mode sélection multiple**) · Matrice Impact/Effort · Projets · Roadmap (Gantt **Mois/Semaines**, **années 2026-2030**, zoom 1/2/3 mois, fiche latérale, **liaison de projets**, **menu Exporter ▾** = Texte/CSV/Excel/PDF) · Parking Lot (liège + post-it, **qui porte l'idée** au clic, **fausses punaises** décoratives).
- **Sauvegarde blindée** : `localStorage` prioritaire (clé `anf_ws4`), témoin « 💾 Enregistré » dans l'en-tête, **bannière d'alerte** si le navigateur bloque le stockage (mode privé). `window.storage` en repli uniquement.
- **Animations** : entrée de phase en cascade, barres Gantt qui poussent, survols, modales en fondu (désactivées si `prefers-reduced-motion`).
- Dépôt git poussé sur GitHub (branche `main`).

## À clarifier
- Logos officiels (`logo-consulting.png`, `logo-studio.png`) à déposer dans le dossier pour remplacer le mark SVG (l'utilisateur n'a pas encore fourni les fichiers).

## En attente / à faire
- *(rien de bloquant)*

## Historique des modifications
| # | Date | Modification |
|---|------|--------------|
| 1 | 2026-06-10 | Équipe éditable (prénom / rôle / couleur, ajout / retrait) |
| 2 | 2026-06-10 | Parking Lot (tableau de post-it) |
| 3 | 2026-06-10 | Carte de priorisation Impact × Effort (glisser-déposer) |
| 4 | 2026-06-10 | Gantt interactif + fiche latérale (statut, intervenants, tâches, dates) |
| 5 | 2026-06-10 | Persistance localStorage + docs (README, anfama-workshop.md) |
| 6 | 2026-06-10 | Ajout CLAUDE.md + HANDOFF.md (règle de suivi) |
| 7 | 2026-06-10 | 3 espaces multi-marques (Groupe / Consulting / Studio), données isolées |
| 8 | 2026-06-10 | Thème de marque par espace (bleu / orange / teal) + logo en-tête |
| 9 | 2026-06-10 | Filtres Gantt : vue Mois ↔ Semaines, zoom 1–2 mois, clic mois = drill |
| 10 | 2026-06-10 | Suppression du bloc de stats (brainstorming) |
| 11 | 2026-06-10 | Parking lot : texture liège réaliste + post-it épinglés / empilés |
| 12 | 2026-06-10 | Cartes interactives : glisser-réorganiser + menu d'ajout de personnes au clic |
| 13 | 2026-06-10 | Gantt : sélecteur Vue Mois/Semaines réuni dans un menu déroulant |
| 14 | 2026-06-10 | Bouton 🗑 supprimer sur les cartes du brainstorming |
| 15 | 2026-06-10 | Suppression de la barre des prénoms (voters) au-dessus des cartes |
| 16 | 2026-06-10 | Filtre par type (catégorie) sur toutes les sections |
| 17 | 2026-06-10 | Renommage : Priorisation → Matrice Impact/Effort · Parking → Parking Lot |
| 18 | 2026-06-10 | Gantt : ajout de la vue 3 mois (1/2/3 mois) |
| 19 | 2026-06-10 | Espaces réduits à 2 (Consulting + Studio), retrait de Groupe |
| 20 | 2026-06-10 | Espaces dynamiques : bouton « ＋ » pour créer un espace (nom + couleur) |
| 21 | 2026-06-11 | Bouton 🗑 déplacé à droite du bouton 📌 sur les cartes |
| 22 | 2026-06-11 | Mode sélection multiple : ☑ Sélectionner / Tout sélectionner / Supprimer N |
| 23 | 2026-06-11 | Gantt : années 2026-2030, sélecteur Année toujours visible (vue Mois et Semaines) |
| 24 | 2026-06-11 | Gantt : vue Mois filtrée par année (12 mois affichés), drag adapté à la fenêtre visible |
| 25 | 2026-06-11 | MAJ automatique HANDOFF (multiple de 5) |
| 26 | 2026-06-11 | Suppression du logo « anfama. » dans l'en-tête (sous-titre agrandi) |
| 27 | 2026-06-11 | Nouvel espace créé via « ＋ » = complètement vierge (aucun sujet pré-chargé) |
| 28 | 2026-06-11 | Animations : entrée de phase en cascade, barres Gantt qui poussent, survols (cartes, post-it, avatars), modales |
| 29 | 2026-06-11 | Nom de l'espace dans l'en-tête coloré avec la couleur de l'espace |
| 30 | 2026-06-11 | Suppression d'espaces : ✕ au survol des onglets (confirmation, garde dernier espace) — MAJ auto HANDOFF |
| 31 | 2026-06-11 | Export CSV de la roadmap (séparateur ;, BOM UTF-8 pour Excel français) |
| 32 | 2026-06-11 | Post-it : clic sur le prénom = menu équipe pour choisir qui porte l'idée (multi-personnes) |
| 33 | 2026-06-11 | Gantt : lier des projets entre eux (trait pointillé) ; déplacer l'un déplace les liés en gardant les écarts |
| 34 | 2026-06-11 | Retrait des boutons de navigation inter-sections (Prioriser/Retour/Projets/Roadmap) — onglets suffisent |
| 35 | 2026-06-11 | MAJ automatique HANDOFF (multiple de 5) |
| 36 | 2026-06-11 | Liens Gantt plus visibles (halo blanc + pastilles), tracés aussi en vue Semaines, redessin au scroll/resize |
| 37 | 2026-06-11 | Liens Gantt : tracé en angle droit (carré) partant du bout des barres, carrés aux extrémités |
| 38 | 2026-06-11 | Liens Gantt : routage finish-to-start (bout→début selon la position), descend toujours (jamais vers le haut) |
| 39 | 2026-06-11 | Liens Gantt façon ClickUp : décrochage + angles arrondis + flèche à l'arrivée |
| 40 | 2026-06-11 | Liens Gantt : canal vertical dans l'espace libre / contournement — ne passe plus sur les barres — MAJ auto HANDOFF |
| 41 | 2026-06-11 | Définition des projets : tous les sujets s'affichent (création directe sans passer par la Matrice) |
| 42 | 2026-06-11 | Parking Lot : liège clair et fin + cadre en bois clair (d'après photo de référence), texte/bouton adaptés |
| 43 | 2026-06-11 | Roadmap : réordonner les lignes par glisser (poignée ⠿ sur la barre de gauche), vues Mois ET Semaines |
| 44 | 2026-06-11 | Vue Semaines : barres déplaçables/redimensionnables (parité totale avec la vue Mois), clic = fiche, liens |
| 45 | 2026-06-11 | Export : bouton unique « Exporter ▾ » → menu déroulant avec 4 formats (Texte, CSV, Excel XLS, PDF) — MAJ auto HANDOFF |
| 46 | 2026-06-11 | Sauvegarde blindée : localStorage prioritaire au chargement, témoin « 💾 Enregistré », bannière d'alerte si stockage bloqué |
| 47 | 2026-06-11 | Membre « Moi » renommé « Lorène » (Chef de projet · SEO) — défaut + migration auto des données existantes (votes/responsables/tâches) |
| 48 | 2026-06-11 | Studio + nouveaux espaces démarrent minimalistes (équipe = Anthony seul, aucun sujet) ; Consulting inchangé |
| 49 | 2026-06-11 | Espaces réordonnables par glisser-déposer (onglets de marque) |
| 50 | 2026-06-11 | Navigation latérale gauche rétractable (remplace la barre du haut), préférence conservée, auto-repli < 720px — MAJ auto HANDOFF |
| 51 | 2026-06-11 | Roadmap : barre de tri plus compacte + menu Exporter au-dessus (z-index 300) |
| 52 | 2026-06-11 | Parking Lot : 3 fausses punaises décoratives sur le tableau en liège |

## Compteur de modifications
- **Total : 52**
- Dernière mise à jour automatique du handoff : modification n°50
- Prochaine mise à jour automatique : modification n°55
