# Refonte visuelle de la page d'accueil — design court

**Statut** : approuvé par l'utilisateur (direction « A + B » confirmée en conversation).

## Intention et pourquoi

La page d'accueil suit déjà la bonne structure pour une marketplace (recherche
dans le hero → catégories → offres → confiance → CTA prestataire — validé par
le pattern « marketplace-directory »). Le problème n'est pas structurel : c'est
la composition visuelle qui est interchangeable avec n'importe quel template
SaaS. Deux symptômes précis :
1. Le hero combine un fond bleu nuit avec deux halos flous (orange en haut à
   droite, blanc en bas à gauche) — une composition extrêmement répandue.
2. Trois sections consécutives répètent le même gabarit « icône en haut, titre,
   texte, répété N fois en grille uniforme » (Réassurance, Comment ça marche,
   Catégories), sans rupture de rythme en descendant la page.

Les deux vraies photos d'événement (`hero-event-wide.jpg`,
`hero-event-closeup.jpg`) ne sont utilisées que dans le hero — alors qu'elles
sont justement ce qui distingue une vraie marketplace sénégalaise d'un
template générique.

## Goals / non-goals / anti-goals

**Goals**
- Casser la composition « hero sombre + orbes flous » par quelque chose de
  spécifique au produit.
- Introduire une rupture de rythme entre les sections à grille uniforme.
- Réutiliser les deux photos réelles au-delà du hero, dans au moins une
  section supplémentaire, pour ancrer la page dans un contexte réel.

**Non-goals**
- Ne pas toucher à la palette (`nuit`/`orange`/`ivoire`) ni à la typographie
  (Inter) — fixées par `docs/UX.md`.
- Ne pas changer la structure de navigation ni les parcours (recherche,
  catégories, CTA prestataire restent aux mêmes endroits).
- Ne pas retoucher les illustrations SVG des catégories (`src/assets/placeholders.ts`) :
  elles sont délibérément abstraites et aux couleurs de la marque plutôt que
  des photos génériques — c'est un choix déjà assumé, pas un défaut à corriger.

**Anti-goals** (ce qui ferait échouer la refonte même si elle « marche »)
- Fabriquer une photo, un témoignage ou un chiffre qui n'existe pas.
- Ajouter de l'ornement qui ralentit le mobile (CLAUDE.md : mobile d'abord,
  testé à 320 px) ou casse le scroll horizontal.
- Un hero qui prend 100vh et repousse le contenu réel hors du premier écran.

## Contraintes

- Deux seules photos réelles disponibles aujourd'hui (pas d'outil de
  génération d'image dans cette session) : `hero-event-wide.jpg`,
  `hero-event-closeup.jpg`. Tout usage supplémentaire de ces photos est une
  réutilisation (recadrage, superposition), pas une nouvelle photo.
- `prefers-reduced-motion` respecté (déjà une règle du projet).
- Un seul composant d'icônes : Lucide (déjà en place, rien à changer).

## Approches (rappel de la conversation)

- **A — Casser le hero générique** : remplacer les halos flous par un
  traitement propre au produit ; varier le rythme des sections suivantes.
- **B — Réinjecter la photographie** : réutiliser les deux photos réelles
  au-delà du hero ; grille de catégories plus asymétrique (bento) plutôt que
  10 cartes identiques.
- **Choix** : les deux, combinées — c'est la combinaison hero+répétition qui
  donne l'effet template, et le matériau réel (photos, catégories, villes)
  existe déjà pour s'en détacher.

## Ce qui est décidé (le « comment »)

1. **Hero** : retirer les deux halos flous (`blur-3xl`). Les remplacer par une
   photo pleine largeur en fond de section (`hero-event-wide.jpg`, assombrie
   par un dégradé `nuit` en superposition pour garder le texte lisible), au
   lieu du bloc image isolé à droite actuel. Le texte, les CTA et la carte de
   recherche gardent leur position et leur rôle.
2. **Réassurance** (4 points actuels) : passer d'une grille 4 colonnes
   uniforme à une disposition asymétrique 2 colonnes — un panneau photo
   (`hero-event-closeup.jpg`, recadré) à côté d'une liste resserrée des 4
   points, plutôt que 4 blocs identiques en ligne.
3. **Comment ça marche** (3 étapes) : garder les 3 étapes mais sur un fond
   `ivoire` plutôt que blanc, pour créer une rupture de ton avec les sections
   voisines (actuellement tout en blanc/ivoire alterné de façon peu
   perceptible).
4. **Catégories** : passer d'une grille 5 colonnes strictement égales à une
   disposition bento — 2 premières catégories (les plus demandées :
   chaises, tentes) en tuiles plus grandes, le reste en tuiles standard.
   Implémentation CSS Grid avec `grid-column`/`grid-row` span, pas de
   nouvelle dépendance.
5. **Devenir prestataire** (bandeau final) : ajouter la photo
   `hero-event-wide.jpg` en fond (recadrée, assombrie) derrière le bloc
   actuellement en navy plein, pour casser l'uniformité des blocs de couleur
   pleine qui se répètent dans la page (hero + ce bandeau).

## Ce qui reste au charge du développeur (moi, à l'implémentation)

- Valeurs exactes de dégradé/opacité pour garder un contraste texte ≥ 4.5:1
  sur les photos en fond (vérifié visuellement avant livraison, pas deviné).
- Répartition exacte des spans de la grille bento des catégories (quelles 2
  catégories en grande tuile — proposition : les 2 premières de la liste
  triée, à confirmer si l'utilisateur a une préférence).
- Si l'utilisateur veut plus de photos réelles au-delà des deux existantes
  (ex. DJ, traiteur, sécurité en situation), je peux fournir des prompts de
  génération comme pour les deux photos actuelles — non bloquant pour cette
  itération.
