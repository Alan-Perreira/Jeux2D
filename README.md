# BLADE vs GUN — Expo (single-file)

Jeu de combat 2D **1 vs 1** (Samouraï vs Gunner) en **React Native + Expo** basé sur le template **blank**.  
Contrainte respectée : **tout le jeu est dans un seul fichier** `blade-vs-gun-2/App.js` (aucune librairie de jeu, aucune image/asset externe).

## Où est le code ?

- `c:\wamp64\www\Jeux\blade-vs-gun-2\App.js` : tout le jeu (constants, état, boucle 60fps, rendu, contrôles, écrans).
- `c:\wamp64\www\Jeux\blade-vs-gun-2\app.json` : force l’orientation paysage via `orientation: "landscape"`.

## Arborescence (dans `App.js`)

Comme il n’y a **qu’un seul fichier**, l’arborescence correspond aux **fonctions/composants** qui y sont définis.

### Fonctions principales

1. `getFloorY(screenH)`
   - Calcule la position du sol en fonction de la hauteur écran (`FLOOR_STRIP_H`).

2. `createGameState()`
   - Initialise `gameRef.current` (positions, vitesses, PV, états d’attaque, liste des balles, et les touches).
   - La taille (`W`, `H`, `floorY`) vient de `Dimensions.get('window')`.

3. `step()`
   - La “boucle de jeu” appelée par `setInterval(..., 16)` (≈ 60fps).
   - Lit :
     - `keysRef.current` pour les directions maintenues (gauche/droite, pression continue)
     - `gameRef.current.keys` pour les actions one-shot/ponctuelles (saut, attaque sabre, tir)
   - Met à jour :
     - Physique : gravité + saut + collision avec le sol + clamp des bords
     - Collision personnages : AABB + séparation (ils se “bloquent”)
     - Combat :
       - Sabre : si `keys.p1a` et pas déjà en attaque, dégâts si distance < `MELEE_RANGE`
       - Pistolet : si `keys.p2f` et cooldown OK, spawn d’une balle (max `MAX_BULLETS`)
     - Balle → collision : si overlap avec le Samouraï, le Samouraï perd `GUNNER_DAMAGE` et la balle disparaît
   - Termine la partie quand un PV tombe à 0, appelle :
     - `setWinner(...)`, `setScreen('over')`, puis `stopLoop()`
   - Appelle `forceDraw()` pour déclencher un rerender React (sinon l’écran ne se mettrait pas à jour).

### Contrôle du cycle de vie (state/screens)

Dans `App`, on garde :

- `screen` : `'menu' | 'game' | 'over'`
- `winner` : `'samurai' | 'gunner' | null`
- `gameRef.current` : l’état mutable du jeu utilisé dans `step()`
- `keysRef.current` : état mutable des touches “maintenues”
- `loopRef.current` : ID du `setInterval`

Fonctions :

1. `startGame()`
   - Crée `gameRef.current = createGameState()`
   - Lance `setInterval(step, FRAME_MS)`
   - Passe sur `screen = 'game'`

2. `stopLoop()`
   - Stoppe le `setInterval` (quand fin de partie ou retour menu)

3. `revanche()`
   - Relance le match (appelle `startGame()`).

4. `toMenu()`
   - Stop la boucle, efface l’état, revient à l’écran menu.

### Composants React (rendu)

1. `Menu({ onStart })`
   - Affiche “BLADE vs GUN” + bouton “⚔️ COMBATTRE”

2. `GameOverView({ winner, onRevanche, onMenu })`
   - Texte : `SAMOURAÏ GAGNE ! 🏆` ou `GUNNER GAGNE ! 🏆`
   - Boutons : `REVANCHE`, `MENU`

3. `GameView({ g, onKey, setKeyRef })`
   - Rendu de :
     - background + sol
     - barres de vie (largeur proportionnelle aux PV)
     - personnages (Samouraï + Gunner)
     - balles (jusqu’à la limite)
     - touches bas de l’écran (2 joueurs)

4. `Pad({ label, onPressIn, onPressOut })`
   - Bouton “tactile” pour simuler une pression continue (changement de couleur au press).

5. `SamuraiRender({ s, swordRot })` et `GunnerRender({ gn, flashOp })`
   - Dessinent les formes avec `View` / `StyleSheet` :
     - rectangles/carrés pour tête + corps
     - sabre rotatif pendant l’attaque
     - flash blanc du pistolet pendant le tir

## Relations / appels (qui appelle quoi)

- `App` rend :
  - `Menu` quand `screen === 'menu'`
  - `GameView` quand `screen === 'game'`
  - `GameOverView` quand `screen === 'over'`
- Les boutons du menu → appellent `startGame()`
- Les pads du `GameView` :
  - Gauche/droite → mettent à jour `keysRef.current` (pression continue)
  - Saut / attaque / tir → appellent `onKey(...)` qui modifie `gameRef.current.keys`
- La boucle `setInterval(step, 16ms)` :
  - lit ces touches
  - calcule physique + collisions + dégâts
  - force le rerender (`forceDraw`) pour que l’animation soit fluide

## Comment le jeu fonctionne (règles)

- **Physique** :
  - Gravité constante vers le bas
  - Sol en bas (`floorY`) → si collision sol : `vy = 0` et `grounded = true`
  - Personnages bloqués dans l’écran (clamp `x` entre 0 et `W - CHAR_W`)
  - Collision entre joueurs : AABB + séparation pour éviter de se superposer

- **Attaque Samouraï** :
  - Sabre si `distance < 80px` et si le joueur n’est pas déjà en attaque (`!s.attacking`)
  - Dégâts : `20 PV`

- **Attaque Gunner** :
  - Tir si cooldown respecté (`RELOAD_TIME = 800ms`)
  - Dégâts : `12 PV`
  - Balle : cercle 10x10 en `#F39C12`, avance horizontalement, disparaît :
    - au bord
    - ou au contact du Samouraï
  - Limite simultanée : `MAX_BULLETS = 5`

- **Fin de partie** :
  - Le premier à tomber à `0 PV` perd → affichage Game Over + `stopLoop()`

## Comment lancer l’app (Expo Go)

1. Ouvre le bon dossier :

```bash
cd c:\wamp64\www\Jeux\blade-vs-gun-2
```

2. Installe les dépendances :

```bash
npm install
```

3. Lance Expo :

```bash
npx expo start
```

4. Scanne le QR code avec **Expo Go**.

Orientation : `app.json` force le **paysage**.
