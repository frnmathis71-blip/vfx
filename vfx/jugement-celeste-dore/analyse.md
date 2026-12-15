# Analyse VFX — Jugement céleste doré (implosion, onde, pilier et sceau runique)

## 1. Source

- **Lien** : `https://vm.tiktok.com/ZN8X4gHfr/` (URL résolue : `https://www.tiktok.com/@motionshape/video/7316695978197732614`)
- **Passage analysé** : `00:14.84` à `00:23.12` `[mesuré]` (frames 371 à 578 ; la frame 370 à `00:14.80` est un flash de montage d'une seule image hors effet).
  - **Origine temporelle de la fiche (`0 ms`)** : `00:15.16` de la vidéo (frame 379), déclenchement de l'aura d'aspiration radiale dorée. Les frames `371–378` (`-320 ms` à `-40 ms`) montrent le personnage immobile avant le lancement `[mesuré]`.
  - **Durée active du VFX** : `7600 ms` (`0 ms` à `7600 ms`, soit `00:15.16` à `00:22.76`, disparition complète du sceau calciné à la frame 569) `[mesuré]`.
- **Résolution source** : `1110 × 576 px` (`H = 576 px`, `W = 1110 px`) `[mesuré]`.
- **Cadence d'origine** : `25 images/s` (`40 ms/frame`) `[mesuré]`.
- **Cadence d'extraction** : `25 images/s` (cadence native intégrale ; supérieure au minimum de `15 images/s`) `[mesuré]`.
- **Repère d'échelle (personnage)** :
  - `H_perso = 72 px` (`12,5 % H`) au repos (`f375`) et `H_perso = 70 px` (`12,2 % H`) pendant l'AoE finale (`f489`) `[mesuré]` — échelle quasi constante, la caméra effectuant principalement un panoramique vers la droite pour centrer le sceau.
- **Images de référence** (`reference/`) : `0000ms.png`, `0400ms.png`, `1280ms.png`, `2320ms.png`, `2760ms.png`, `3080ms.png`, `3680ms.png`, `4400ms.png`, `5640ms.png`, `6960ms.png`.

---

## 2. Résumé

Compétence ultime sacrée/céleste en quatre mouvements : une aspiration radiale dorée plein écran charge la lame avant un coup vertical projetant une onde en croissant dorée au sol, qui déclenche une convergence de faisceaux célestes, un pilier de lumière glacé-doré tombant du ciel et l'éclosion d'un sceau runique octogonal projetant une fontaine de lances lumineuses avant de noircir en cendres.  
- **Rôle en jeu** : compétence ultime combinant charge personnelle, projectile linéaire au sol (onde tranchante) et zone d'effet sacrée persistante à la cible (pilier + cercle magique AoE).
- **Style** : fantasy céleste anime haut de gamme (Unreal Engine), reposant sur un contraste or métallique/champagne (`#FDE5BF`, `#E3D4A6`) + accent bleu glacé bref (`#B0DAEA`) sur fond assombri (`#281E1E`) et encre noire pure (`#000000`) à la dissipation.

---

## 3. Chronologie

| Phase | Début (ms) | Fin (ms) | Durée (ms) | Ce qui se passe |
| --- | ---: | ---: | ---: | --- |
| Pré-animation | `-320` | `-40` | `280` `[mesuré]` | Le personnage est en garde au centre du cadre (`x=535, y=268`). |
| **1. Anticipation — Aspiration radiale dorée** | `0` | `1440` | `1440` `[mesuré]` | L'arène s'assombrit en périphérie ; des rubans dorés métalliques affluent de 360° sur tout l'écran vers le personnage cerclé d'un anneau de poussière au sol (`0–1200 ms`), clôturé par un flash stellaire horizontal doré (`1280 ms`) puis extinction (`1440 ms`). |
| **2. Préparation — Saut & traînée de lame** | `1440` | `2120` | `680` `[mesuré]` | Le personnage bondit dans l'obscurité ambiante (`delta luminance -22,6` `[mesuré]`) avec une fine traînée d'arme orange-or (`1680–2040 ms`). |
| **3. Acte 2 — Coup vertical & onde en croissant** | `2160` | `2960` | `800` `[mesuré]` | Un grand arc d'épée doré vertical (`2160–2480 ms`) frappe le sol en créant un fin pilier ascendant (`2240–2560 ms`), une brûlure fissurée dorée au point de départ et une onde bombée en croissant (`28,8 % H` `[mesuré]`) qui glisse vers la droite avec sillage de fumée et d'étincelles. |
| **4. Convergence céleste sur cible** | `3000` | `3600` | `600` `[mesuré]` | L'onde s'arrête à `x≈615` ; `6–8` fins faisceaux dorés convergent du ciel vers un foyer incandescent entouré d'un anneau sombre éclaté, puis se rétractent en un point brillant (`3600 ms`). |
| **5. Impact majeur — Pilier céleste** | `3680` | `3880` | `200` `[mesuré]` | Un épais pilier vertical blanc à bord bleu glacé (`#B0DAEA`) tombe du haut de l'écran (`3680 ms`), vire à l'or chaud (`3760 ms`) et éclate en couronne radiale au sol. |
| **6. Maintien — Sceau runique & fontaine de lances** | `3920` | `6640` | `2720` `[mesuré]` | Un sceau astrolabe octogonal doré (`308 × 196 px` cœur géométrique, `636 × 328 px` avec halo `[mesuré]`) s'ouvre au sol et projette continuellement des dizaines de fines lances lumineuses dorées et des étincelles blanc-bleu vers le ciel sur fond d'arène assombri (`delta -18,8` `[mesuré]`). |
| **7. Dissipation — Sceau en encre noire & érosion** | `6640` | `7600` | `960` `[mesuré]` | L'émissif doré s'éteint (`6640–6840 ms`), laissant le motif exact du sceau et de son anneau oblique en **noir pur `#000000`** sur le sol (`6840–7240 ms`), qui s'efface ensuite par fragmentation jusqu'à `0 %` à `7600 ms` `[mesuré]`. |

---

## 4. Couches (de l'arrière vers l'avant)

### Couche 1 — Assombrissement d'ambiance (Post-Process / Vignette)
- **Type** : shader Post-Process (baisse d'exposition / vignette chaude sombre).
- **Forme, texture, blend mode** : voile plein écran (`100 % W × 100 % H`) abaissant la luminance moyenne de `88,2` à `65,6` (`-22,6`) pendant le saut et à `69,4` (`-18,8`) pendant le maintien du sceau `[mesuré]`.
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` passe post-process active sur deux fenêtres (`0–1600 ms` et `3520–6640 ms` `[mesuré]`).
- **Couleurs hex et opacité** : teinte brun-noir `#281E1E` / `#312216` `[mesuré]`, intensité `0 % → 35 % → 0 %` `[estimé]`.
- **Début / fin et courbe** : `0–6640 ms` (avec éclaircie brève à `2160–3160 ms`) `[mesuré]`, transitions douces `ease-in-out`.

### Couche 2 — Décal de brûlure au départ & Sceau runique astrolabe au sol
- **Type** : decals / meshes plans collés au sol (double état : émissif métallique doré → encre noire mate `#000000`).
- **Forme, texture, blend mode** :
  - **Brûlure de lancement** (`2320–3360 ms`) : ovale sombre `#251B10` (`~140 × 60 px` `[mesuré sur 2760ms.png]`) traversé d'une fissure électrique dorée `#FDE5BF`, `Translucent` + `Additive`.
  - **Sceau runique octogonal** (`3920–7600 ms`) : astrolabe complexe à 8 médaillons périphériques (dont un grand médaillon emblématique au premier plan), cercles concentriques de glyphes et **un anneau elliptique oblique** traversant le sceau ; géométrie nette `308 × 196 px` (`27,7 % W × 34,0 % H`, `~4,4× H_perso` en largeur `[mesuré sur 6960ms.png]`). Blend mode : `Translucent` (base sombre `#000000` / `#312216`) + passe `Additive` émissive dorée (`#F7C092` / `#FFFFFF` `[mesuré]`).
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` sceau, durée `3680 ms` (`3920–7600 ms` `[mesuré]`), ouverture rapide `30 % → 100 %` (`3920–4080 ms`) puis taille fixe `[mesuré]`.
- **Vitesse, direction, gravité, rotation** : statique au sol (`0` gravité), légère rotation lente des cercles intérieurs `~10–20°/s` `[estimé]`.
- **Couleurs hex et opacité au fil du temps** :
  - `3920–6560 ms` : émissif or-champagne `#F7C092` et points spéculaires `#FFFFFF` sur fond sombre `#312216` `[mesuré]`.
  - `6640–7240 ms` : émissif tombe à `0 %`, révélant l'encre noire `#000000` (`opacité ~85–90 %` `[estimé]`).
  - `7240–7600 ms` : érosion alpha par zones jusqu'à `0 %` `[mesuré]`.
- **Début / fin et courbe** : `3920–7600 ms` `[mesuré]`, apparition `ease-out`, refroidissement `ease-in`, érosion linéaire.

### Couche 3 — Aspiration radiale dorée et anneau de poussière (Acte 1)
- **Type** : mesh dôme/tunnel UV polaire (rubans d'aspiration plein écran) + anneau de poussière au sol + sprite étoile horizontale.
- **Forme, texture, blend mode** :
  - **Rubans d'aspiration** (`0–1280 ms`) : 16–24 nappes liquides/métalliques convergeant des bords de l'écran vers le centre (`100 % W × 100 % H` `[mesuré sur 0400ms.png]`), texture de bruit étiré radialement avec bordure brillante `#FFFFFF` / `#E3D4A6` et creux sombres `#281E1E`, `Additive` + couche sombre `Translucent`.
  - **Anneau de poussière au sol** (`0–1400 ms`) : anneau circulaire doux autour du personnage (`diamètre ~290 px` = `50 % H` `[mesuré sur 0400ms.png]`), `Translucent` gris-crème, opacité `~40 %` `[estimé]`.
  - **Flash horizontal de fin de charge** (`1240–1400 ms`) : croix lumineuse à très longue barre horizontale (`~65 % W` `[mesuré sur 1280ms.png]`), `#FFFFFF` / `#E3D4A6`, `Additive`.
- **Nombre d'éléments, durée de vie, taille début/fin** : durée `1440 ms` (`0–1440 ms` `[mesuré]`).
- **Vitesse, direction, gravité, rotation** : flux centripète rapide (`UV panning` vers le centre à `~2,5 rayons/s` `[estimé]`), gravité `0`.
- **Début / fin et courbe** : `0–1440 ms` `[mesuré]`, établissement `ease-out` (`80 ms`), maintien vibrant, contraction finale sur le flash de `1280 ms`.

### Couche 4 — Arc de coupe vertical et onde en croissant dorée (Acte 2)
- **Type** : mesh ruban d'épée (slash 270°) + mesh dôme/croissant mobile + particules de poussière et d'étincelles.
- **Forme, texture, blend mode** :
  - **Arc d'épée** (`2160–2560 ms`) : ruban courbe vertical doré (`hauteur ~230 px` = `40 % H` `[mesuré]`) accompagné d'une fine colonne lumineuse verticale (`largeur ~28 px` `[mesuré]`), `#DFA986` / `#FFFFFF`, `Additive`.
  - **Onde en croissant** (`2320–2960 ms`) : dôme/bouclier parabolique brillant (`184 × 166 px` = `28,8 % H`, `2,6× H_perso` `[mesuré à 2760 ms]`), texture de vagues lumineuses `#FDE5BF` / `#FFFFFA`, `Additive`, traînant un panache de fumée gris-or (`Translucent`, `15–25` sprites `[estimé]`) et `30–50` micro-étincelles dorées.
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` arc (`400 ms`) + `1` onde croissant (`640 ms`, grandit de `15 % H → 29 % H` `[mesuré]`).
- **Vitesse, direction, gravité, rotation** : translation vers la droite (`x≈380 → x≈620` en `~560 ms`, soit `~430 px/s` `[mesuré]`), gravité `0`.
- **Début / fin et courbe** : `2160–2960 ms` `[mesuré]`, décélération légère (`ease-out`) à l'arrivée sur la cible.

### Couche 5 — Faisceaux convergents et grand pilier céleste (Actes 3 & 4)
- **Type** : meshes cylindriques/rubans inclinés (`6–8` faisceaux convergents) + `2` meshes cylindriques coaxiaux verticaux (pilier principal) + sprites d'éclatement au sol.
- **Forme, texture, blend mode** :
  - **Faisceaux convergents** (`3000–3600 ms`) : `6–8` rayons fins tombant en cône inversé sur le foyer central (`largeur 10–24 px` chacun `[mesuré]`), `#FDE5BF` / `#FFFFFF`, `Additive`, plus couronne de poussière sombre au sol.
  - **Grand pilier céleste** (`3680–3880 ms`) : colonne verticale massive descendant du haut de l'écran (`y=0 → y=340`, largeur cœur `~70 px`, halo `~130 px` = `23 % H` `[mesuré sur 3680ms.png]`), présentant une **bordure bleu glacé `#B0DAEA`** sur cœur `#FFFFFF` à `3680 ms`, puis basculant en **or chaud `#D1C18C` / `#F7C092`** à `3760 ms` `[mesuré]`, `Additive`. Couronne d'éclatement radiale au pied (`largeur ~420 px` = `73 % H` `[mesuré]`).
- **Nombre d'éléments, durée de vie, taille début/fin** : faisceaux `600 ms`, pilier principal `200 ms` (`3680–3880 ms` `[mesuré]`, largeur `100 % → 15 %` en `200 ms`).
- **Vitesse, direction, gravité, rotation** : descente quasi instantanée (`≤ 40 ms`), défilement UV descendant très rapide, gravité `0`.
- **Début / fin et courbe** : `3000–3880 ms` `[mesuré]`, impact `step`, extinction du pilier `ease-out`.

### Couche 6 — Fontaine de lances lumineuses et étincelles ascendantes (Acte 5)
- **Type** : particules (sprites très étirés `Velocity Aligned` / meshes lances fines + points lumineux).
- **Forme, texture, blend mode** : `35–60` rayons/lances très fins et effilés (`épaisseur 3–10 px`, `longueur 120–380 px` = `21–66 % H` `[mesuré sur 4400ms.png]`) jaillissant en couronne conique (`angle 0° à ±45°` par rapport à la verticale) depuis toute la surface du sceau, accompagnés de `20–30` points lumineux ronds dont certains légèrement bleutés (`#6C7EAA` `[mesuré]`) et de volutes de brume dorée basse. Blend mode : `Additive`.
- **Nombre d'éléments, durée de vie, taille début/fin** : flux continu (`~40–60 particules/s` `[estimé]`), vie individuelle `350–650 ms` `[estimé]`, étirement vertical rapide puis affinement à `0`.
- **Vitesse, direction, gravité, rotation** : ascension rapide (`600–1200 px/s` `[estimé]`), gravité négative ou nulle (`accélération ascendante`), alignées sur le vecteur vitesse.
- **Couleurs hex et opacité** : pointe `#FFFFFF`, traînée `#F7C092` / `#E3D4A6`, micro-accents `#6C7EAA` `[mesuré]`, opacité `0 % → 100 % → 0 %`.
- **Début / fin et courbe** : `3920–6840 ms` `[mesuré]` (les dernières fines flammèches persistent jusqu'à `7100 ms`), densité maximale `4100–5800 ms` puis décroissance `ease-out`.

---

## 5. Caméra et sensation

- **Mouvement de caméra** : caméra à focale stable (`H_perso = 72 px → 70 px`, quasi aucun dézoom `[mesuré]`), avec un **panoramique fluide vers la droite** entre `2320 ms` et `3680 ms` pour suivre la course de l'onde en croissant et replacer le personnage à gauche (`x=126`) afin d'offrir tout le cadre au sceau runique (`x=640`).
- **Tremblement de caméra** : vibrations fines pendant l'aspiration (`0–1200 ms`, `±1–2 px` `[estimé]`), choc bref au coup vertical (`2240 ms`, `±4–6 px` `[estimé]`), et **secousse lourde verticale à l'impact du pilier céleste (`3680–3920 ms`, `±8–12 px` `[estimé]`)**.
- **Dynamique de luminance (base neutre = `88,2 / 255`)** :
  - L'effet repose sur un **contraste inversé volontaire** : plutôt que de blanchir tout l'écran, il assombrit fortement l'arène (`-22,6` à `1440 ms`, `-18,8` à `5640 ms` `[mesuré]`) pour faire briller les fins traits d'or métallique et le pilier blanc-bleu comme des bijoux lumineux.
- **Bloom** : bloom modéré mais très ciblé sur les pointes HDR blanches (cœur du pilier, nœuds du sceau, pointes des lances) pour préserver la finesse géométrique des glyphes de l'astrolabe.

---

## 6. Pourquoi ça marche

1. **Assombrissement ambiant au service de la finesse** : baisser l'exposition de l'arène (`-19 à -23` points de luminance) permet à des traits très fins (lances de `4 px`, glyphes du sceau) d'éclater visuellement sans devoir recourir à un bloom baveux.
2. **Contraste température bref sur le pilier (`3680 ms`)** : injecter un bord **bleu glacé `#B0DAEA`** durant 1 à 2 images au milieu d'un effet 95 % doré crée une sensation d'énergie divine ultra-chaude (« feu blanc-bleu ») avant le retour à l'or royal.
3. **Sceau en relief double lecture (or métallique → encre noire)** : au lieu de faire disparaître le cercle magique par simple fondu additif, couper d'abord l'émissif pour révéler la silhouette **noir pur `#000000`** ancre l'incantation dans le sol comme une marque brûlée indélébile avant son effacement.
4. **Chorégraphie lisible en 4 étapes** : aspiration centripète → coup + projectile horizontal → convergence verticale → fontaine ascendante : chaque phase inverse la direction dominante du mouvement (vers l'intérieur → droite → bas → haut), maintenant une dynamique constante sur `7,6 s`.

---

## 7. Recette (Unreal Engine — Niagara, Materials, Post-Process, Decals)

1. **Sceau runique double état (Deferred Decal ou Mesh plan Niagara, `3,92–7,60 s`)**
   - Créer une texture haute résolution (2048²) d'astrolabe octogonal (cercles concentriques, 8 médaillons périphériques, anneau oblique) avec deux canaux : `R` = silhouette complète (pour la base sombre), `G` = masque des gravures lumineuses, `B` = masque de bruit cellulaire d'érosion.
   - Matériau `Translucent` / `Deferred Decal` : `BaseColor = #000000`, `Opacity = R * Smoothstep(ErosionParam, B)` (`7,24–7,60 s`), `Emissive = G * Color(#F7C092 -> #FFFFFF) * EmissiveIntensityCurve` (`10,0` de `3,92` à `6,00 s`, puis chute à `0,0` à `6,72 s`).
   - Ajouter un 2e plan superposé en `Additive` pour les cercles intérieurs en rotation lente (`15°/s`) et le halo doré.

2. **Fontaine de lances lumineuses (`3,92–6,84 s`)**
   - Émetteur Niagara `Sprite Renderer` avec `Alignment = Velocity Aligned`, `Spawn Rate = 55/s`, `Shape Location = Cylinder/Ring` calé sur le rayon du sceau (`~150 cm`), `Add Velocity in Cone` vers `+Z` (angle demi-cône `35°`, vitesse `600–1200`), `Scale Sprite Size by Speed` très allongé (`X = 0,08`, `Y = 3,5`).
   - Second petit émetteur de micro-étincelles rondes (`15/s`) dont `15 %` prennent la teinte bleu-froid `#6C7EAA` pour reproduire le scintillement céleste.

3. **Pilier céleste et faisceaux convergents (`3,00–3,88 s`)**
   - `6–8` rubans/cylindres fins inclinés convergeant vers la cible (`3,00–3,60 s`) avec `Scale Width` décroissant vers le foyer.
   - À `3,68 s`, activer `2` cylindres verticaux coaxiaux (`Additive`) : cœur `#FFFFFF` + enveloppe Fresnel dont la couleur passe par courbe de `#B0DAEA` (`3,68 s`) à `#F7C092` (`3,76 s`), couplés à un burst radial de `25` traits dorés au pied du pilier.

4. **Aspiration radiale dorée et post-process sombre (`0,00–1,44 s`)**
   - Mesh cône/disque centré sur le personnage (UV polaires) avec texture de bruit liquide étiré en `Panner` centripète rapide (`Speed V = +2,5`), shader bicolore combinant un masque sombre `Translucent` (`#281E1E`) et des crêtes spéculaires dorées (`#E3D4A6` / `#FFFFFF`) ; + anneau de poussière `Translucent` au sol + sprite croix horizontale à `1,28 s`.
   - `PostProcessVolume` (ou `Blendable`) abaissant `Auto Exposure Bias` de `-0,5 à -0,8 EV` `[estimé]` sur `0,00–1,60 s` et `3,52–6,64 s`.

5. **Arc vertical et onde en croissant (`2,16–2,96 s`)**
   - Mesh ruban d'arc 270° (`Additive`, `#DFA986`) + mesh dôme parabolique avancé par `Timeline` sur `0,64 s` en `ease-out`, portant un émetteur suiveur de fumée douce (`Translucent`) et un `Deferred Decal` de fissure dorée au point de départ.

---

## 8. Critères de réussite

1. **Aspiration 360° contrastée** : à `400 ms`, des filaments or-métallique convergent de tous les bords vers le personnage cerclé d'un anneau de poussière, sur un fond visiblement assombri.
2. **Onde en croissant lisible avec sillage** : à `2760 ms`, l'onde dorée bombée (`~29 % H`) progresse vers la droite en laissant derrière elle une brûlure fissurée au départ et une traînée de fumée lumineuse.
3. **Bascule bleu glacé → or sur le pilier** : à `3680 ms`, le pilier vertical tombant du ciel présente une frange bleu clair `#B0DAEA` nette autour de son cœur blanc avant de passer à l'or chaud 80 ms plus tard.
4. **Finesse du sceau astrolabe** : à `4400 ms`, les 8 médaillons périphériques, les cercles de glyphes et la couronne conique de 35+ fines lances dorées montant jusqu'en haut de l'écran sont nets (sans halo blanc uniforme).
5. **Transition or → encre noire avant disparition** : à `6960 ms`, le sceau complet (y compris son anneau elliptique oblique) reste visible en noir pur `#000000` sur le sol sans aucun émissif doré, puis s'érode totalement d'ici `7600 ms`.
6. **Contraste ambiant maîtrisé** : les captures à `1440 ms` et `5640 ms` montrent une arène sensiblement plus sombre qu'au repos, faisant ressortir les blancs/ors fins.

---

## 9. Incertitudes

- **Résolution exacte des glyphes du sceau** : en `1110×576` compressé H.264, les inscriptions internes exactes des médaillons ne sont pas lisibles au pixel près (et ne doivent pas être copiées ; des motifs géométriques/runiques originaux équivalents suffisent).
- **Durée sub-frame du flash bleu du pilier** : à `25 fps` (`40 ms/frame`), la teinte bleu glacé n'apparaît pleinement que sur `f471–f472` (`~40–80 ms`) ; sa courbe exacte en `60 fps` est estimée.
- **Géométrie 3D de l'anneau oblique du sceau** : sur `6960ms.png`, l'anneau elliptique traversant le sceau pourrait être soit peint en perspective dans la texture 2D du décal, soit un fin mesh 3D incliné posé sur le cercle.
- **Hauteur exacte du saut personnage et vitesse caméra** : mesurées en screen-space (`px`), non convertibles en centimètres Unreal sans FOV caméra exact.
