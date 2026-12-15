# Analyse VFX — Fissure de foudre cramoisi et explosions en chaîne

## 1. Source

- **Lien** : `https://vm.tiktok.com/ZN8X4gHfr/` (URL résolue : `https://www.tiktok.com/@motionshape/video/7316695978197732614`)
- **Passage analysé** : `00:23.20` à `00:28.36` `[mesuré]` (frames 580 à 709 ; la frame 579 à `00:23.16` est un flash de montage d'une seule image hors effet).
  - **Origine temporelle de la fiche (`0 ms`)** : `00:23.20` de la vidéo (frame 580), où l'aura cramoisi du personnage et la vignette rouge d'écran sont déjà actives `[mesuré]`.
  - **Durée active du VFX** : `4800 ms` (`0 ms` à `4800 ms`, soit `00:23.20` à `00:28.00`, extinction complète des 3 cratères à la frame 700 ; l'aura passive et la vignette rouge restent présentes jusqu'à la coupe `5160 ms`) `[mesuré]`.
- **Résolution source** : `1110 × 576 px` (`H = 576 px`, `W = 1110 px`) `[mesuré]`.
- **Cadence d'origine** : `25 images/s` (`40 ms/frame`) `[mesuré]`.
- **Cadence d'extraction** : `25 images/s` (cadence native intégrale ; supérieure au minimum de `15 images/s`) `[mesuré]`.
- **Repère d'échelle (personnage)** :
  - Avant dézoom (`0 ms`, frame 580) : `H_perso = 106 px`, soit `18,4 % H` `[mesuré]`.
  - Après dézoom massif (`2320–4800 ms`, frame 676) : `H_perso = 52 px`, soit `9,0 % H` `[mesuré]` (facteur de dézoom `~2,0×` `[mesuré]`).
- **Images de référence** (`reference/`) : `0000ms.png`, `1120ms.png`, `1360ms.png`, `1680ms.png`, `2320ms.png`, `2720ms.png`, `2800ms.png`, `3120ms.png`, `3840ms.png`, `4560ms.png`.

---

## 2. Résumé

Compétence ultime démoniaque/volcanique en deux actes : sous une vignette rouge persistante, le personnage lévite dans un tourbillon de flammes écarlates et de pétales noirs, balaie le sol d'un fin laser incandescent et d'éclairs magenta-blanc pour creuser une tranchée de lave, puis fait exploser la fissure en une réaction en chaîne de feu, d'épines d'encre noire et d'épais nuages de fumée rouge sang laissant trois cratères de braise.  
- **Rôle en jeu** : compétence ultime linéaire à retardement (style ARPG vue trois-quarts) : balayage de marquage/dégâts initiaux en ligne droite suivi d'une détonation séquentielle à très forts dégâts de zone le long de la tranchée.
- **Style** : anime dark-crimson / foudre-magma stylisé (Unreal Engine), mêlant lignes de vitesse manga noires, éclairs rose-magenta fluo (`#FE68D6`), flammes orange-rouge saturées et fumées rouge sang très opaques (`#F90E10` / `#160300`).

---

## 3. Chronologie

| Phase | Début (ms) | Fin (ms) | Durée (ms) | Ce qui se passe |
| --- | ---: | ---: | ---: | --- |
| **1. Anticipation — Aura cramoisi & vignette rouge** | `0` | `720` | `720` `[mesuré]` | Vignette rouge animée aux 4 coins de l'écran et aura cramoisi autour du personnage immobile au sol (`H_perso = 18,4 % H`). |
| **2. Montée — Lévitation & tourbillon écarlate** | `720` | `1240` | `520` `[mesuré]` | Le personnage bondit en lévitation en haut à gauche, englouti dans une sphère tourbillonnante de flammes rouge vif (`#FE160C`) et de pétales/éclats noirs (`#220A04`), tandis que la caméra dézoome fortement (`×2,0`). |
| **3. Impact 1 — Balayage laser & foudre magenta** | `1280` | `1920` | `640` `[mesuré]` | Des lignes de vitesse manga noires encadrent l'écran ; un fin laser orange-blanc et plusieurs arcs d'éclairs magenta-blanc (`#FE68D6` / `#FFFFFF`) balaient le sol de gauche à droite en creusant une tranchée bouillonnante de lave et de projections. |
| **4. Maintien intermédiaire — Sillon incandescence & atterrissage** | `1960` | `2680` | `720` `[mesuré]` | Les éclairs cessent et le personnage retombe au sol (`2320 ms`) ; la tranchée reste gravée au sol (`72,4 % W × 34,4 % H` `[mesuré]`) comme une balafre noire parcourue d'un fil de magma brillant (`#FFEBD2` / `#EE0B16`). |
| **5. Impact 2 — Détonation en chaîne (Feu + Encre + Distorsion)** | `2720` | `2920` | `200` `[mesuré]` | Une boule de feu amorce la détonation à gauche (`2720 ms`) et se propage en cascade sur toute la ligne (`2800 ms`), projetant des flammes orange-rouge (`78,9 % W × 79,5 % H`), des épines noires radiales et une forte distorsion/réfraction ondulant la grille au sol. |
| **6. Maintien — Panaches de fumée rouge sang** | `2960` | `3520` | `560` `[mesuré]` | Le feu bascule instantanément en 3 énormes panaches globuleux de fumée rouge sang et noire (`81,1 % W × 79,5 % H` `[mesuré]`) criblés d'étincelles blanches/dorées, abaissant la luminance globale à `68,5` (`-21,5` vs début `[mesuré]`). |
| **7. Dissipation — Trois cratères de braise** | `3560` | `4800` | `1240` `[mesuré]` | La fumée rouge se disperse en voiles de cendres noires/rouges ascendantes, dévoilant 3 nœuds de cratères fissurés incandescents (`#FFF8F5` / `#FF4336`) qui rétrécissent et s'éteignent totalement à `4800 ms` `[mesuré]`. |

---

## 4. Couches (de l'arrière vers l'avant)

### Couche 1 — Décal de tranchée volcanique et 3 cratères fissurés au sol
- **Type** : decals projetés au sol (tranchée linéaire + 3 nœuds de cratères fissurés).
- **Forme, texture, blend mode** :
  - **Tranchée linéaire** (`1360–2720 ms`) : bande sombre creusée `804 × 198 px` (`72,4 % W × 34,4 % H`, `~15,5× H_perso` en longueur `[mesuré à 2320 ms]`) parcourue d'une ligne de magma centrale `#FFEBD2` / `#EE0B16`, `Translucent` + `Additive`.
  - **3 cratères fissurés** (`2800–4800 ms`) : 3 impacts circulaires alignés (`diamètre ~220–260 px` chacun = `40 % H` `[mesuré sur 3840ms.png]`), réseau de fissures radiales incandescentes sur socle noir `#190B0A`, `Translucent` + `Additive`.
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` tranchée (`1360 ms`) remplacée par `3` cratères (`2000 ms`, contraction finale par érosion `4200–4800 ms`).
- **Vitesse, direction, gravité, rotation** : statiques au sol, axe quasi horizontal incliné de `~+5°` vers la droite `[mesuré]`, gravité `0`.
- **Couleurs hex et opacité** : suie `#100000` / `#190B0A`, fissures cœur `#FFF8F5` / `#FFEBD2`, bords `#FF4336` / `#EE0B16` `[mesuré]`. Opacité `85 % → 0 %` à `4800 ms`.
- **Début / fin et courbe** : `1360–4800 ms` `[mesuré]`, refroidissement et érosion `ease-in-out`.

### Couche 2 — Distorsion / Réfraction au sol (détonation en chaîne)
- **Type** : distorsion (mesh plan/sphère `Translucent` avec `Refraction`).
- **Forme, texture, blend mode** : forte ondulation brisée/turbulente visible sur toutes les lignes blanches de la grille sous l'explosion (`2800ms.png`), décalage `±8 à ±16 px` `[mesuré]`.
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` bande d'onde le long de la fissure (`~90 % W × 55 % H`), vie `~240 ms` (`2720–2960 ms` `[mesuré]`).
- **Couleurs hex et opacité** : pure réfraction incolore (IOR `1,04–1,07` `[supposé]`).
- **Début / fin et courbe** : `2720–2960 ms` `[mesuré]`, pic brutal à `2800 ms` puis décroissance `ease-out`.

### Couche 3 — Tourbillon aérien cramoisi et pétales/flammèches noirs (Personnage)
- **Type** : particules (sprites de flammes écarlates + sprites/meshes de pétales déchirés noir-rouge).
- **Forme, texture, blend mode** : aura sphérique dense de flammes rouges (`diamètre ~210 px` = `36 % H` `[mesuré à 1120 ms]`, `Additive` / `Translucent`) mêlée à `30–50` éclats/pétales irréguliers noir-cramoisi (`10–24 px` `[mesuré]`, `Masked` / `Translucent`).
- **Nombre d'éléments, durée de vie, taille début/fin** : flux continu autour du personnage (`0–2640 ms` et résidu jusqu'à `5160 ms`), vie individuelle `400–700 ms` `[estimé]`.
- **Vitesse, direction, gravité, rotation** : orbite tourbillonnante rapide autour du personnage puis chute de traînée lors de l'atterrissage (`2000–2560 ms`), gravité faible.
- **Couleurs hex et opacité** : `#FE160C` (flamme), `#FF9F84` (cœur chaud), `#220A04` (pétales sombres) `[mesuré]`.
- **Début / fin et courbe** : `0–5160 ms` (pic `800–2000 ms`) `[mesuré]`.

### Couche 4 — Laser de découpe et éclairs fourchus magenta-blanc (Impact 1)
- **Type** : `1` ruban/cylindre laser droit + `2–4` rubans d'éclairs fourchus haute fréquence + particules de projection de lave au point d'impact glissant.
- **Forme, texture, blend mode** :
  - **Laser de découpe** : ligne droite ultra-fine (`épaisseur 6–14 px` `[mesuré sur 1360ms.png et 1680ms.png]`) reliant le personnage en lévitation au front de la tranchée, cœur `#FFFFFF`, bord `#FF522B`, `Additive`.
  - **Éclairs magenta-blanc** : `2–4` arcs brisés épais (`12–28 px` avec halo `[mesuré]`) jaillissant à la fois vers le bord gauche hors-champ et le long de la tranchée jusqu'au bord droit, cœur `#FFFFFF` et aura `#FE68D6` `[mesuré]`, `Additive`.
  - **Projections de magma** : gerbe continue de gouttes orange vif (`#FF522B` / `#FFEBD2`) et de pierres sombres `#521508` au point d'impact mobile.
- **Nombre d'éléments, durée de vie, taille début/fin** : balayage actif `640 ms` (`1280–1920 ms` `[mesuré]`) ; les éclairs se régénèrent intégralement à chaque frame (`40 ms`).
- **Vitesse, direction, gravité, rotation** : point d'impact au sol glissant de `x≈460` (`1360 ms`) à `x≈1100` (`1840 ms`) en `480 ms`, soit `~1330 px/s` `[mesuré]`.
- **Début / fin et courbe** : `1280–1920 ms` `[mesuré]`, apparition instantanée (`step`), coupure nette à `1920 ms`.

### Couche 5 — Explosion en chaîne (Flammes, épines noires, fumée rouge sang et cendres)
- **Type** : particules multi-émetteurs (flammes radiales + épines d'encre noire + gros volumes de fumée opaque rouge sang + étincelles + rubans de cendres).
- **Forme, texture, blend mode** :
  - **Déflagration de feu** (`2720–2920 ms`) : 3 noyaux explosifs successifs en cascade (`876 × 458 px` = `78,9 % W × 79,5 % H` `[mesuré à 2800 ms]`), langues de feu directionnelles `#FEFFFF` → `#FF522B` → `#F8221B`, `Additive`.
  - **Épines d'encre noire** (`2760–2920 ms`) : gerbes radiales de traits/éclaboussures acérées `#200800` (`longueur 120–260 px` `[mesuré sur 2800ms.png]`), `Translucent` / `Masked` (opacité `90 %`).
  - **Panaches de fumée rouge sang** (`2920–3680 ms`) : `45–70` sprites volumétriques denses répartis en 3 lobes (`900 × 458 px` = `81,1 % W × 79,5 % H` `[mesuré à 3120 ms]`), texture nuageuse très contrastée rouge sang `#F90E10` et ombre noire `#160300` `[mesuré]`, `Translucent` (opacité `85–95 %` `[estimé]`).
  - **Étincelles & cendres ascendantes** (`2800–4560 ms`) : `40–60` points brillants `#FFFFFF` / `#FFEBD2` (`Additive`) et `30–50` flocons/cendres noirs et rouges (`Translucent`) s'élevant lentement au-dessus des 3 cratères (`3560–4400 ms`).
- **Vitesse, direction, gravité, rotation** : explosion radiale rapide (`800–1500 px/s` `[estimé]`) freinée net par `drag` élevé pour former les nuages stationnaires de fumée rouge ; cendres ascendantes à `60–120 px/s` `[estimé]`.
- **Début / fin et courbe** : `2720–4560 ms` `[mesuré]`, décalage en vague gauche → droite d'environ `80–120 ms` entre le 1er et le 3e lobe `[mesuré]`.

### Couche 6 — Vignette rouge animée et lignes de vitesse manga (Screen-Space)
- **Type** : shaders Post-Process / overlay plein écran.
- **Forme, texture, blend mode** :
  - **Vignette rouge sang** (`0–5160 ms`) : brume cramoisi `#C6221C` / `#A72013` `[mesuré]` pulsant aux 4 coins (couvrant `~15–20 %` des bords de l'écran), `Additive` / `Screen`.
  - **Lignes de vitesse manga noires** (`1320–2120 ms`) : couronne radiale de traits pointus noirs `#100000` convergeant depuis les 4 coins vers le centre (profondeur `~12–18 %` depuis chaque bord `[mesuré sur 1680ms.png]`), `Translucent` opaque.
- **Nombre d'éléments, durée de vie, taille début/fin** : `2` overlays plein écran (`100 % W × 100 % H`).
- **Début / fin et courbe** : vignette `0–5160 ms`, lignes de vitesse `1320–2120 ms` `[mesuré]`, apparition/disparition en `ease-out` rapide (`80 ms`).

---

## 5. Caméra et sensation

- **Mouvement de caméra** : **dézoom spectaculaire `×2,0`** (`H_perso` passe de `106 px` à `52 px` `[mesuré]`) entre `720 ms` et `2000 ms`, doublé d'un glissement du personnage de `x=424` vers `x=222` afin d'exposer toute la longueur de la tranchée (`804 px`) et les 3 explosions successives.
- **Tremblement de caméra** : vibrations soutenues durant le balayage laser/foudre (`1280–1920 ms`, `±4–8 px` `[estimé]`), puis **choc explosif fort en vague à `2720–3040 ms` (`±10–16 px` `[estimé]`)**.
- **Dynamique de luminance** : pic lumineux chaud sur la foudre magenta (`105,1` à `1280 ms` `[mesuré]`), suivi d'un contraste sombre marqué lors de l'éclosion de la fumée rouge sang opaque (`68,5` à `3120 ms` `[mesuré]`), qui fait briller les étincelles blanches comme des braises dans la nuit.
- **Bloom** : bloom intense sur les arcs magenta-blanc (`#FE68D6`) et les cœurs de flamme (`#FEFFFF`), nul sur la fumée rouge sang et les lignes de vitesse noires (maintenant un rendu graphique net).

---

## 6. Pourquoi ça marche

1. **Contraste de palette électrique vs volcanique** : associer des éclairs **rose-magenta fluo `#FE68D6`** (très vifs, électriques) au laser orange-rouge pendant l'Acte 1, puis basculer sur du **feu pur + fumée rouge sang sombre** à l'Acte 2 évite la monotonie d'un effet « tout rouge ».
2. **Double cadrage cinématique (lignes de vitesse + dézoom `×2,0`)** : les traits manga noirs dans les coins pendant le balayage aérien renforcent instantanément l'urgence du tir, tandis que le dézoom `×2,0` révèle l'ampleur titanesque des 3 explosions.
3. **Transition instantanée feu additif → fumée opaque rouge sang** : en `160 ms` (`2800–2960 ms`), l'explosion lumineuse laisse place à d'épais volumes sombres `#160300` bordés de rouge sang `#F90E10` et ponctués de fines étincelles blanches — signature très reconnaissable des gros effets anime modernes.
4. **Pause de tension avant la réaction en chaîne** : les `720 ms` de calme relatif (`1960–2680 ms`) où seule la balafre de magma rougeoie au sol pendant que le personnage retombe rendent la détonation en cascade (`2720 ms`) beaucoup plus satisfaisante.

---

## 7. Recette (Unreal Engine — Niagara, Materials, Post-Process, Decals)

1. **Post-Process Vignette cramoisi & Lignes de vitesse manga (`0,00–5,16 s`)**
   - Créer un `Post-Process Material` combinant :
     - un masque radial `RadialGradientExponential` inversé multiplié par un bruit qui défile lentement, teinté `#C6221C` (actif en continu) ;
     - un masque polaire `PolarCoordinates` de pics noirs haute fréquence (`Step` dur) mélangé en alpha noir (`#100000`) aux 4 coins entre `1,32 s` et `2,12 s` via un `Material Parameter Collection` (`SpeedLinesAlpha`).

2. **Balayage laser + Éclairs magenta (`1,28–1,92 s`)**
   - Utiliser un point cible animé (`TargetPos`) qui glisse de `X=0` à `X=800 cm` en `0,48 s` :
     - `Niagara Beam` fin et rectiligne (`Width = 10 cm`, `#FFFFFF` / `#FF522B`) entre la main du personnage et `TargetPos`.
     - `3` `Niagara Ribbons` électriques (`Jitter Position` haute amplitude renouvelé chaque frame, cœur `#FFFFFF` + halo `#FE68D6` en `Additive`) reliant le personnage à `TargetPos` et à 1–2 points hors-champ à gauche.
     - Émetteur de projections de lave + `Deferred Decal` de tranchée qui s'allonge dynamiquement derrière `TargetPos` (masque U progressif `0 → 1`).

3. **Détonation en chaîne 3 lobes + Distorsion + Fumée rouge sang (`2,72–3,68 s`)**
   - Instancier `3` émetteurs identiques décalés dans l'espace (tous les `~260 cm` le long de la tranchée) et dans le temps (`+0 ms`, `+50 ms`, `+100 ms` à partir de `2,72 s`) :
     - *Feu directionnel* (`Additive`, `0,20 s`) : sprites flammes étirées `#FEFFFF → #FF522B → #F8221B`.
     - *Épines noires* (`Masked`/`Translucent`, `0,16 s`) : sprites de gerbes acérées `#200800` projetées radialement.
     - *Réfraction* (`Translucent`, `Opacity = 0`, `Refraction = 1,06` sur normale bruitée, `0,24 s`) posée au sol.
     - *Fumée rouge sang* (`Translucent`, `0,75 s`) : `18–22` sprites nuageux par lobe avec shader bicolore (`Lerp` entre `#160300` au cœur et `#F90E10` en érosion/bordure par `Particle Color` + `Blackbody/Gradient Map`), `Drag = 4,5`, et `20` étincelles blanches `Additive`.

4. **Trois cratères de braise & cendres (`2,80–4,80 s`)**
   - `3` `Deferred Decals` placés sous les lobes (`#190B0A` base sombre + masque de fissures radiales émissif `#FFF8F5 → #FF4336 → #000000` entre `3,40 s` et `4,80 s`), surmontés d'un émetteur de fins rubans/flocons de cendres sombres s'élevant lentement (`Velocity Z = +80`).

5. **Caméra & Lumières**
   - Interpolation `SpringArm` `×2,0` entre `0,72 s` et `2,00 s`, `CameraShake` fort sur `1,28–1,92 s` et `2,72–3,04 s`, et `PointLight` rouge-orange suivant `TargetPos` puis flashant sur les 3 explosions.

---

## 8. Critères de réussite

1. **Double encadrement visuel pendant le balayage** : sur une capture à `1680 ms`, les coins de l'écran affichent des lignes de vitesse noires nettes par-dessus la vignette rouge pendant que le laser droit et les éclairs magenta-blanc `#FE68D6` fendent le sol.
2. **Tranchée incandescente lisible avant l'explosion** : à `2320 ms`, le sillon noir parcouru d'une ligne de magma brillante s'étend sur `~72 %` de la largeur de l'écran après le retour au sol du personnage.
3. **Explosion hybride feu + épines noires + réfraction** : à `2800 ms`, les flammes orange-rouge sont mêlées d'épines noires opaques et les lignes de la grille sous la déflagration sont nettement ondulées par la réfraction.
4. **Fumée rouge sang volumineuse à 3 lobes** : à `3120 ms`, trois gros panaches sombres rouge sang (`~80 % W × 80 % H`) dominent l'écran et font ressortir les étincelles blanches sans aspect « délavé » additif.
5. **Trois cratères distincts et refroidissement propre** : à `3840 ms`, 3 cratères fissurés incandescents alignés restent visibles sous les cendres ascendantes avant de disparaître intégralement à `4800 ms`.

---

## 9. Incertitudes

- **État initial exact avant `0 ms`** : la coupe de montage commence alors que la vignette rouge et l'aura cramoisi du personnage sont déjà actives ; la rampe d'apparition initiale de cette aura passive n'est pas visible dans la vidéo.
- **Étendue exacte hors-champ à droite** : le 3e lobe d'explosion et le bout droit de la tranchée dépassent le bord droit du cadre (`x > 1110 px`), leur longueur réelle totale peut donc être supérieure de `~10–15 %` `[estimé]`.
- **Cadence sub-frame des éclairs** : à `25 fps` (`40 ms/frame`), la géométrie des arcs magenta change à chaque frame ; en `60 fps`, il conviendra de rafraîchir le bruit tous les `2–3 frames` (`~33–50 ms`) pour conserver le même rythme nerveux sans clignotement excessif.
