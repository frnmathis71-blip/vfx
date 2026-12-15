# Analyse VFX — Cataclysme abyssal (crâne spectral, vortex et météore du vide)

## 1. Source

- **Lien** : `https://vm.tiktok.com/ZN8X4gHfr/` (URL résolue : `https://www.tiktok.com/@motionshape/video/7316695978197732614`)
- **Passage analysé** : `00:07.16` à `00:14.76` `[mesuré]` (frames 179 à 369).
  - **Origine temporelle de la fiche (`0 ms`)** : `00:07.48` de la vidéo (frame 187), apparition du crâne spectral et de ses pics radiaux. Les frames `179–186` (`-320 ms` à `-40 ms`) montrent la posture de préparation du personnage sans VFX `[mesuré]`.
  - **Durée active du VFX** : `6520 ms` (`0 ms` à `6520 ms`, soit `00:07.48` à `00:14.00`, disparition totale du cratère à la frame 350) `[mesuré]`.
- **Résolution source** : `1110 × 576 px` (`H = 576 px`, `W = 1110 px`) `[mesuré]`.
- **Cadence d'origine** : `25 images/s` (`40 ms/frame`) `[mesuré]`.
- **Cadence d'extraction** : `25 images/s` (cadence native intégrale ; supérieure au minimum de `15 images/s`) `[mesuré]`.
- **Repère d'échelle (personnage = `180 cm`)** :
  - Avant dézoom (`-320 ms` à `0 ms`, frame 180) : `H_perso = 70 px` (`12,2 % H`) `[mesuré]` → `1 px ≈ 2,57 cm` `[estimé]`.
  - Après dézoom (`3000–6520 ms`, frame 305) : `H_perso ≈ 55 px` (`~9,5 % H`, corps entier visible à gauche du cratère ; partie haute lumineuse mesurée `29 px` `[mesuré]`) `[estimé]` → `1 px ≈ 3,27 cm` `[estimé]`.
  - **Cotes clés converties en `cm`** `[estimé]` : crâne spectral `650 × 665 cm` ; colonne d'appel largeur `360 cm` ; vortex au sol diamètre `~2700 cm` ; météore sphérique descendant diamètre `900 cm` (chute sur `~1100 cm`) ; dôme abyssal diamètre `2000 cm` × hauteur `1760 cm` ; vortex d'anneaux interne `1080 cm` ; éclairs radiaux longueur `915 cm` ; éclats cristallins `40–90 cm` ; cratère d'obsidienne diamètre au sol `1765 cm` ; galaxie spirale interne `1060 cm`.
- **Images de référence** (`reference/`) : `0000ms.png`, `0120ms.png`, `0320ms.png`, `1320ms.png`, `2240ms.png`, `2960ms.png`, `3360ms.png`, `3680ms.png`, `4720ms.png`, `6000ms.png`.

---

## 2. Résumé

Compétence ultime de zone abyssale en trois temps continus : une explosion de crâne spectral et de fumée bleu nuit ouvre un immense vortex spiralé surmonté de rayons célestes irisés, puis une sphère du vide descend du ciel et s'écrase en un dôme d'obsidienne translucide plein d'anneaux électriques et d'éclats cristallins, laissant une galaxie spirale sombre tournoyant au sol.  
- **Rôle en jeu** : compétence ultime AoE circulaire à très large rayon (style ARPG / action-RPG vue trois-quarts) avec phase d'appel/aspiration gravitationnelle (vortex), télégraphe vertical lisible (chute de la sphère) et zone de contrôle/dégâts persistante (cratère galactique).
- **Style** : dark fantasy cosmique / anime stylisé sous Unreal Engine, fondé sur un fort contraste entre noir abyssal opaque (`#090A0F` / `#191B32`) et émissifs bleu-électrique / blanc HDR (`#7197FA` / `#FFFFFF`) rehaussés de dispersion chromatique.

---

## 3. Chronologie

| Phase | Début (ms) | Fin (ms) | Durée (ms) | Ce qui se passe |
| --- | ---: | ---: | ---: | --- |
| Pré-animation | `-320` | `-40` | `280` `[mesuré]` | Le personnage lève les bras et amorce l'invocation au centre de l'écran. |
| **1. Impact initial — Crâne spectral & onde de choc** | `0` | `400` | `400` `[mesuré]` | Un crâne blanc-bleu (`44,8 % H` à `120 ms` `[mesuré]`) jaillit avec 8–10 pics radiaux (`0 ms`), déclenche une onde déchiquetée plein écran et un anneau de fumée bleu nuit (`80–240 ms`), puis se fracture en éclats osseux lumineux (`240–360 ms`). |
| **2. Transition — Pilier d'appel céleste** | `280` | `840` | `560` `[mesuré]` | Une colonne d'énergie bleue s'élève du centre vers le haut de l'écran pendant que la fumée initiale se dissipe. |
| **3. Maintien — Vortex spiralé & rayons célestes** | `880` | `2440` | `1560` `[mesuré]` | Des courants bleu-blanc tourbillonnent au sol en sens anti-horaire sur toute la largeur du cadre (`880–1600 ms`), puis s'intensifient sous un faisceau conique de rayons célestes irisés descendant du haut de l'écran (`1800–2440 ms`, pic luminance `+76,0 / 255` à `2240 ms` `[mesuré]`) avec réfraction ondulée du sol. |
| **4. Anticipation acte 2 — Chute du météore du vide** | `2480` | `3200` | `720` `[mesuré]` | Une sphère sombre bleu-violet (`diamètre ~280 px` = `48 % H` `[mesuré]`) zébrée d'éclairs blancs entre par le haut de l'écran et descend jusqu'au sol (légèrement à droite du personnage). |
| **5. Impact majeur — Dôme abyssal & anneaux électriques** | `3240` | `4160` | `920` `[mesuré]` | L'impact assombrit l'arène et déploie un gigantesque dôme sphérique noir translucide étoilé (`w = 612 px`, `h = 538 px` = `93,4 % H` `[mesuré]`), renfermant un vortex d'anneaux concentriques empilés, 4–6 éclairs radiaux droits et une couronne de fragments cristallins cyan/noirs en lévitation. |
| **6. Maintien — Cratère galactique au sol** | `4200` | `5800` | `1600` `[mesuré]` | Le dôme disparaît (`4160–4240 ms`) en révélant un cratère circulaire noir mat (`70,8 % H` `[mesuré]`) contenant une galaxie spirale bleu-violet (`44,1 % H` `[mesuré]`) en rotation anti-horaire régulière. |
| **7. Dissipation — Érosion du cratère** | `5800` | `6520` | `720` `[mesuré]` | Les bras spiraux s'éteignent et le disque d'obsidienne s'érode par plaques radiales jusqu'à opacité `0 %` à `6520 ms` `[mesuré]`. |

---

## 4. Couches (de l'arrière vers l'avant)

### Couche 1 — Cratère d'obsidienne et galaxie spirale au sol
- **Type** : decal / mesh plat circulaire au sol (double couche : masque noir mat + shader spirale émissive).
- **Forme, texture, blend mode** :
  - Disque externe sombre irrégulier (bords découpés en roche fracturée), `540 × 408 px` (`48,6 % W × 70,8 % H`, `~7,4× H_perso` `[mesuré à 4720 ms]`), `Translucent` (opacité `90 %` `[estimé]`).
  - Spirale interne à 4–5 bras en coordonnées polaires (`PolarCoordinates` + bruit tourbillonnant en rotation), `324 × 254 px` (`44,1 % H` `[mesuré]`), `Additive`.
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` cratère + `1` spirale ; durée `2320 ms` (`4200–6520 ms` `[mesuré]`), taille stable `100 % → 95 %` puis érosion alpha `[mesuré]`.
- **Vitesse, direction, gravité, rotation** : statique au sol, rotation anti-horaire de la spirale `~90–120°/s` `[estimé]`, gravité `0`.
- **Couleurs hex et opacité au fil du temps** : cratère `#090A0F` (opacité `0 % → 90 % → 0 %`), bras spiraux `#7197FA` et cœur `#FBFFFF` `[mesuré]` (opacité `100 %` de `4240 à 5760 ms`, puis `100 % → 0 %` sur `5800–6520 ms`).
- **Début / fin et courbe** : `4200–6520 ms` `[mesuré]`, apparition instantanée sous le dôme, érosion finale `ease-in-out` `[estimé]`.

### Couche 2 — Distorsion / Réfraction au sol (pic des rayons célestes)
- **Type** : distorsion (`Translucent` + `Refraction` sur plan/dôme écran).
- **Forme, texture, blend mode** : ondulations concentriques/sinusoïdales visibles sur les lignes de la grille (voir `2240ms.png`, côté droit), amplitude `±5 à ±10 px` `[mesuré]`.
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` champ plein écran (`100 % W × 100 % H`), durée `~560 ms` (`1920–2480 ms` `[mesuré]`).
- **Vitesse, direction, gravité, rotation** : ondes mobiles lentes (`~200 px/s` `[estimé]`), gravité `0`.
- **Couleurs hex et opacité** : incolore (pure réfraction, IOR `1,03–1,05` `[supposé]`).
- **Début / fin et courbe** : `1920–2480 ms` `[mesuré]`, courbe en cloche centrée sur `2240 ms`.

### Couche 3 — Fumée sombre bleu nuit (explosion initiale)
- **Type** : particules (sprites billboard de fumée épaisse).
- **Forme, texture, blend mode** : nuages sombres opaques à bords vaporeux (`Translucent`, alpha blend, non additif).
- **Nombre d'éléments, durée de vie, taille début/fin** : `24–36` sprites en anneau radial `[estimé]`, vie `500–700 ms`, taille `1,2× H_perso → 3,8× H_perso` `[estimé]`.
- **Vitesse, direction, gravité, rotation** : projection radiale à `450–700 px/s` freinée par forte traînée `[estimé]`, gravité `0`, rotation lente `±25°/s`.
- **Couleurs hex et opacité** : `#363E51` à `#4B4A4F` `[mesuré]`, opacité `0 % → 75 % → 0 %` `[estimé]`.
- **Début / fin et courbe** : `80–680 ms` `[mesuré]`, expansion `ease-out`.

### Couche 4 — Onde de choc spectrale déchiquetée et crâne spectral (Acte 1)
- **Type** : sprite/mesh de crâne (avec masque de fracture/dissolution) + mesh couronne d'onde radiale + particules d'éclats.
- **Forme, texture, blend mode** :
  - Crâne stylisé frontal lumineux (`252 × 258 px` = `44,8 % H`, `3,6× H_perso` `[mesuré à 120 ms]`), `Additive` avec léger contour de dispersion chromatique.
  - Onde radiale en couronne de langues électriques bleu-blanc couvrant `> 100 % W` (`> 1100 px` `[mesuré à 120 ms]`), `Additive`.
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` crâne (`0–360 ms`, échelle `35 % → 100 %` en `80 ms`, puis fragmentation en `~15` morceaux à `240–360 ms` `[mesuré]`) + `1` onde radiale (`0–480 ms`, `20 % → 140 % W` `[mesuré]`).
- **Vitesse, direction, gravité, rotation** : crâne statique centré sur le personnage ; onde en expansion radiale `~2200 px/s` `[estimé]` ; gravité `0`.
- **Couleurs hex et opacité** : cœur `#FFFFFF`, halo `#7599EE` / `#6C7EE3` `[mesuré]`, opacité `100 %` (`80–200 ms`) → `0 %` (`360–480 ms`).
- **Début / fin et courbe** : `0–480 ms` `[mesuré]`, éclatement `ease-out` très vif.

### Couche 5 — Colonne d'appel verticale et vortex spiralé géant (Acte 1b)
- **Type** : mesh cylindrique vertical (colonne) + meshes/rubans spiraux au sol + cône de rayons célestes (`God-Rays`).
- **Forme, texture, blend mode** :
  - **Colonne verticale** (`280–840 ms`) : faisceaux fins ascendants (`largeur ~140 px` = `24 % H` `[mesuré]`), `Additive`.
  - **Vortex au sol** (`880–2440 ms`) : anneaux/rubans courbes tournoyants couvrant `~95 % W × 85 % H` `[mesuré]`, texture de traînées plasma étirées, `Additive`.
  - **Rayons célestes descendants** (`1800–2440 ms`) : cône de 6–10 rayons divergents depuis le sommet central vers le sol (`100 % H` `[mesuré sur 2240ms.png]`) avec franges arc-en-ciel bleu-violet-rose sur les bords, `Additive`.
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` colonne + `12–18` rubans de vortex + `1` cône de 8 rayons ; durée totale `2160 ms` (`280–2440 ms` `[mesuré]`).
- **Vitesse, direction, gravité, rotation** : vortex en rotation anti-horaire `~180–240°/s` avec aspiration centripète `[estimé]`, rayons en défilement UV descendant rapide, gravité `0`.
- **Couleurs hex et opacité** : `#F8FAFF` / `#FFFFFF` (cœur), `#6882EA` / `#85A5F0` (vortex/rayons) `[mesuré]`, franges chromatiques cyan/magenta sur les rayons (`2240ms.png`). Pic d'opacité `100 %` à `2240 ms` (`delta luminance +76,0` `[mesuré]`), fondu à `0 %` à `2480 ms`.
- **Début / fin et courbe** : `280–2480 ms` `[mesuré]`, montée `ease-in` (`880–2240 ms`), coupure rapide `ease-out` (`2240–2480 ms`).

### Couche 6 — Sphère météore du vide (Acte 2 — Chute)
- **Type** : mesh sphère 3D (shader Fresnel + noyau interne) + rubans d'éclairs de surface + croissant d'aura.
- **Forme, texture, blend mode** : sphère de diamètre `276–298 px` (`47,9 % H`, `~5,0× H_perso` `[mesuré à 2960 ms]`). Intérieur sombre translucide (`#191B32` / `#484247` `[mesuré]`) avec noyau diffus rose-violet, bord Fresnel ultra-brillant `#FFFFFF` / `#7C88F7` `[mesuré]` et 2–3 arcs électriques blancs sinueux collés à la surface. Blend mode : `Translucent` (corps sombre) + `Additive` (bordure & éclairs).
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` sphère principale + `3` arcs de surface + `1` croissant orbital ; vie `720 ms` (`2480–3200 ms` `[mesuré]`), taille quasi constante (`100 % → 92 %` en perspective `[mesuré]`).
- **Vitesse, direction, gravité, rotation** : descente verticale du haut de l'écran (`y≈0`) au sol (`y≈330`) en `720 ms`, soit `~460 px/s` en légère décélération/accélération `[mesuré]`, rotation lente des éclairs.
- **Couleurs hex et opacité** : cœur sombre `#484247` / `#191B32`, rim `#7C88F7`, éclairs `#FFFFFF` `[mesuré]`, opacité `90 %` constante jusqu'à l'impact.
- **Début / fin et courbe** : `2480–3200 ms` `[mesuré]`, trajectoire quasi linéaire avec léger rebond/compression au contact (`3200–3240 ms`).

### Couche 7 — Dôme abyssal étoilé, vortex d'anneaux et éclairs radiaux (Acte 2 — Impact)
- **Type** : mesh hémisphère 3D (dôme sombre Fresnel + starfield intérieur) + meshes d'anneaux concentriques empilés + rubans d'éclairs droits + particules 3D de cristaux/roches.
- **Forme, texture, blend mode** :
  - **Dôme sombre** : sphère/hémisphère `612 × 538 px` (`55,1 % W × 93,4 % H`, `~9,8× H_perso` `[mesuré à 3680 ms]`), bordure Fresnel bleu-blanc lumineuse `#5D7EF4` → `#FFFFFF`, intérieur sombre `#191B32` parsemé de micro-étoiles blanches (`Translucent` / `AlphaComposite` `[estimé]`).
  - **Vortex d'anneaux internes** : 5 à 7 anneaux horizontaux empilés en cône inversé au centre du dôme (`diamètre ~330 px` = `57 % H` `[mesuré]`), `Additive`.
  - **Éclairs radiaux** : 4 à 6 rayons électriques droits tirés du centre jusqu'à la paroi du dôme (`longueur ~280 px` `[mesuré]`) avec points d'impact brillants sur la coque, `Additive`.
  - **Débris cristallins & roches** : `25–35` éclats (`12–28 px` `[mesuré sur 3680ms.png]`), les uns bleu-cyan lumineux (`#85D4FF` `[estimé]`), les autres noir obsidienne (`#191B32`), en orbite basse sur le périmètre du dôme.
- **Nombre d'éléments, durée de vie, taille début/fin** : vie `920 ms` (`3240–4160 ms` `[mesuré]`). Le dôme s'expanse de `45 % H` (`3240 ms`) à `93,4 % H` (`3680 ms`) puis se dissipe sur place (`3960–4160 ms`) `[mesuré]`.
- **Vitesse, direction, gravité, rotation** : expansion du dôme en `ease-out` (`~600 px/s` initial), anneaux internes en rotation rapide `~240°/s` `[estimé]`, débris en légère sustentation (gravité faible/nulle puis retombée à `4000 ms`).
- **Couleurs hex et opacité** : dôme `#191B32` (opacité `80 % → 0 %`), anneaux & éclairs `#FFFFFF` / `#5D7EF4` `[mesuré]` (opacité `100 % → 0 %`).
- **Début / fin et courbe** : `3240–4160 ms` `[mesuré]`, expansion `ease-out` (`3240–3680 ms`), extinction des anneaux puis du dôme en `ease-in` (`3880–4160 ms`).

---

## 5. Caméra et sensation

- **Mouvement de caméra** : dézoom progressif et léger déplacement de cadrage entre l'acte 1 (`H_perso = 70 px`, personnage centré) et l'acte 2 (`H_perso ≈ 55 px`, personnage décalé à gauche pour laisser le cratère de `612 px` occuper le centre-droit ; facteur de dézoom `~1,25×` `[estimé]`).
- **Tremblement de caméra** : secousse courte à l'explosion du crâne (`0–160 ms`, `±4–6 px` `[estimé]`), vibration sourde croissante sous les rayons célestes (`1800–2360 ms`, `±2–4 px` `[estimé]`), puis **choc lourd à l'impact de la sphère (`3240–3480 ms`, `±8–14 px` `[estimé]`)**.
- **Dynamique de luminance (base neutre = `86,7 / 255`)** :
  - Pic crâne (`120 ms`) : `136,0` (`+49,3`) `[mesuré]`.
  - Pic rayons célestes (`2240 ms`) : `162,7` (`+76,0`) `[mesuré]`.
  - **Assombrissement dramatique sur l'impact du dôme & le cratère (`3240–5800 ms`)** : la luminance chute jusqu'à `75,1` (`-11,6` sous la base `[mesuré]`), créant une sensation de « trou noir / vide aspirant la lumière ».
- **Bloom & aberration chromatique** : bloom HDR marqué sur le crâne, le sommet des rayons célestes et les éclairs du dôme ; franges prismatiques bien visibles sur les rayons descendants (`2240ms.png`) et sur l'onde initiale (`0120ms.png`).

---

## 6. Pourquoi ça marche

1. **Narration visuelle en 3 actes enchaînés** : l'icône immédiate du crâne (identité maléfique/nécromantique en `120 ms`), suivie de l'invocation céleste (vortex + rayons) puis du châtiment physique (chute du météore + dôme + cratère) rend chaque seconde lisible sans surcharge confuse.
2. **Inversion lumineuse entre l'Acte 1 et l'Acte 2** : l'Acte 1 culmine dans une surexposition blanche/irisée (`+76`), tandis que l'Acte 2 bascule dans l'obscurité dense d'un dôme noir étoilé et d'un cratère d'obsidienne (`-11,6`), renouvelant complètement la lecture visuelle à mi-parcours.
3. **Profondeur volumétrique du dôme du vide** : combiner une coque sphérique sombre semi-transparente avec un champ d'étoiles interne, des anneaux concentriques étagés en hauteur et des éclairs qui frappent la paroi intérieure donne l'illusion d'une véritable poche dimensionnelle 3D.
4. **Détails périphériques physiques** : les petits éclats cristallins cyan/noirs flottant autour de la base du dôme et les nuages de fumée bleu nuit ancrent l'énergie cosmique dans le sol de l'arène.

---

## 7. Recette (Unreal Engine 5.8 — Niagara, un émetteur par couche)

Système unique `NS_CataclysmeAbyssal` (`Duration = 6,52 s`, échelle `H_perso = 180 cm`, centre au sol `Z = 0 cm`). Émetteurs classés par ordre d'importance :

1. **`NE_07_DomeAbyssal` (Couche 7 — Dôme sombre étoilé, anneaux, éclairs & cristaux, `3,24–4,16 s`)**
   - **Spawn** : `Spawn Burst Instantaneous` à `t = 3,24 s` : `1` dôme, `6` anneaux empilés, `5` rayons d'éclairs radiaux, `30` éclats cristallins/roches.
   - **Modules** : `Initialize Particle` (`Lifetime = 0,92 s`), `Scale Mesh Size` (dôme Ø `900 → 2000 cm`, hauteur `1760 cm` `[estimé]` ; anneaux Ø `600–1080 cm`), `Update Mesh Orientation` (`Rotation Rate Z = 180–260°/s` décalé par anneau), `Beam Emitter Setup` (éclairs centre → paroi `915 cm` avec `Jitter Position`), `Shape Location` (Torus rayon `950 cm`) + `Vortex Force` faible sur les cristaux (`40–90 cm`).
   - **Renderer** : `Mesh Renderer` (`SM_VoidDome`, `SM_VortexRing`, `SM_RockCrystal`) + `Ribbon Renderer` (éclairs radiaux `Width = 25–45 cm`).
   - **Matériau** : `M_VoidDome` (`Translucent`, `BaseColor = #191B32`, `Starfield` en `ViewSpace`, `Fresnel Exp = 4,0` émissif `#5D7EF4 → #FFFFFF`), `M_VortexRing` (`Additive`, `#FFFFFF` / `#5D7EF4`), `M_CrystalDebris` (`Opaque`/`Emissive`, mixte `#191B32` et cyan `#85D4FF`).
   - **Courbes** : `DomeScale(t)` : `3,24 s → 0,45`, `3,68 s → 1,0` (`ease-out`) ; `DomeOpacity(t)` : `0,80` (`3,24–3,88 s`) → `0,0` (`4,16 s`, `ease-in`).

2. **`NE_01_CratereGalaxie` (Couche 1 — Cratère d'obsidienne & spirale galactique, `4,20–6,52 s`)**
   - **Spawn** : `Spawn Burst Instantaneous = 1` à `t = 4,20 s` (couche obsidienne + couche spirale).
   - **Modules** : `Initialize Particle` (`Lifetime = 2,32 s`, `Sprite Size = 1765 × 1765 cm` cratère / `1060 × 1060 cm` spirale `[estimé]`), `Dynamic Material Parameters` (`TwistSpeed = 105°/s`, `CraterErosion`).
   - **Renderer** : `Decal Renderer` (ou `Sprite Renderer` `Custom Facing Z-Up`).
   - **Matériau** : `M_ObsidianCrater` (`Deferred Decal`/`Translucent`, `#090A0F`, opacité `0,90` érodée par masque radial) + `M_SpiralGalaxy` (`Additive`, `PolarCoordinates` + torsion spirale 4–5 bras, `#7197FA → #FBFFFF`).
   - **Courbes** : `SpiralEmissive(t)` : `1,0` (`4,24–5,76 s`) → `0,0` (`6,52 s`) ; `CraterErosion(t)` : `0,0` (`4,20–5,80 s`) → `1,0` (`6,52 s`, `ease-in-out`).

3. **`NE_04_CraneSpectral` (Couche 4 — Crâne spectral, fragmentation & onde radiale, `0,00–0,48 s`)**
   - **Spawn** : `Spawn Burst Instantaneous = 1` (crâne + onde radiale) à `t = 0,00 s` + `Spawn Burst = 15` (éclats osseux) à `t = 0,24 s`.
   - **Modules** : `Initialize Particle` (`Lifetime = 0,36 s` crâne, `0,48 s` onde), `Scale Sprite Size` (crâne `230 → 655 cm` en `0,08 s`, onde `500 → 3500 cm` `[estimé]`), `Dynamic Material Parameters` (`VoronoiFracture`).
   - **Renderer** : `Sprite Renderer` (`Facing Camera` crâne + `Custom Facing Z-Up` onde radiale).
   - **Matériau** : `M_SpectralSkull` (`Additive`, silhouette crâne stylisée `#FFFFFF` / `#7599EE`, érodée par masque Voronoï), `M_JaggedShockwave` (`Additive`, pics électriques polaires + légère frange RGB).
   - **Courbes** : `SkullScale(t)` `0,35 → 1,0` (`0,00–0,08 s`, `ease-out`) ; `VoronoiFracture(t)` `0,0` (`0,00–0,20 s`) → `1,0` (`0,36 s`).

4. **`NE_05_VortexRayonsCelestes` (Couche 5 — Colonne d'appel, vortex au sol & god-rays irisés, `0,28–2,48 s`)**
   - **Spawn** : `Spawn Burst = 1` colonne (`0,28 s`), `Spawn Rate = 14/s` rubans vortex (`0,88–2,20 s`), `Spawn Burst = 1` cône 8 rayons (`1,80 s`).
   - **Modules** : `Initialize Particle` (`Lifetime = 0,56 s` colonne, `0,90 s` rubans, `0,68 s` rayons), `Shape Location` (anneau rayon `1350 cm`), `Vortex Force` (`Strength = 900`, sens anti-horaire `210°/s`) + `Point Attraction Force`, `Scale Mesh Size` (colonne largeur `360 cm`, vortex Ø `2700 cm` `[estimé]`).
   - **Renderer** : `Mesh Renderer` (`SM_CallColumn`, `SM_GodRaysCone`) + `Ribbon Renderer` (rubans vortex).
   - **Matériau** : `M_GodRaysPrismatic` (`Additive`, 3 samples texture rayons décalés `U ±0,015` pour dispersion cyan/magenta, `#85A5F0 / #FFFFFF`), `M_VortexRibbon` (`Additive`, `#6882EA / #F8FAFF`).
   - **Courbes** : `GodRaysAlpha(t)` : `1,80 s → 0`, `2,24 s → 1,0` (`ease-in`), `2,48 s → 0` (`ease-out`).

5. **`NE_06_MeteoreVide` (Couche 6 — Sphère du vide descendante, `2,48–3,20 s`)**
   - **Spawn** : `Spawn Burst Instantaneous = 1` à `t = 2,48 s` (sphère sombre + coque éclairs).
   - **Modules** : `Initialize Particle` (`Lifetime = 0,72 s`, position initiale `Z = 1500 cm`), `Linear Velocity` (`Z = -1530 cm/s` `[estimé]`), `Scale Mesh Size` (Ø `900 cm` `[estimé]`).
   - **Renderer** : `Mesh Renderer` (`SM_Sphere` + `SM_Sphere_103pct`).
   - **Matériau** : `M_VoidOrb` (`Translucent`, `#191B32` / `#484247`, `Fresnel` `#7C88F7 → #FFFFFF`) + `M_OrbLightning` (`Additive`, arcs blancs `#FFFFFF`).
   - **Courbes** : `ZPos(t)` linéaire `1500 → 450 cm` (`2,48–3,20 s`), légère compression squash `Z × 0,85` à `3,20 s`.

6. **`NE_03_FumeeNuit`, `NE_02_RefractionSol` & `NE_00_LumiereAmbiance` (Couches 3, 2 & ambiance)**
   - **Spawn** : `NE_03` : `Spawn Burst = 30` à `t = 0,08 s` ; `NE_02` : `Spawn Burst = 1` à `t = 1,92 s` ; `NE_00` : `Spawn Burst = 1` (`Light`, `0,00–6,00 s`).
   - **Modules** : `NE_03` : `Lifetime = 0,60 s`, `Add Velocity` radiale `1300 cm/s`, `Drag = 4,0`, `Scale Sprite Size` (`220 → 680 cm` `[estimé]`) ; `NE_02` : `Lifetime = 0,56 s`, `Scale Mesh Size = 2800 cm`.
   - **Renderer** : `Sprite Renderer` (fumée `#363E51`, `Translucent`), `Mesh Renderer` (plan réfraction `IOR = 1,04`), `Light Renderer` (`Radius = 2500 cm`, couplé à un `PostProcess` baissant l'exposition sur `3,24–5,80 s` + `CameraShake` à `0,08 s` et `3,24 s` + `SpringArm ×1,25`).
   - **Matériau** : `M_DarkSmoke` (`Translucent`, `#363E51`), `M_GroundRefract` (`Translucent`, `Opacity = 0`, `Refraction = 1,04`).
   - **Courbes** : `Refract(t)` cloche centrée à `2,24 s` ; `LightIntensity(t)` pics à `0,12 s`, `2,24 s`, `3,36 s`.

---

## 8. Critères de réussite

> **Vérification du rendu** : contrôler uniquement les captures PNG générées dans `rendus/` et les paramètres documentés dans `parametres.md` (ne pas ouvrir les fichiers `.uasset`).

1. **Lisibilité immédiate du crâne** : sur une capture à `120 ms`, la silhouette du crâne blanc-bleu (`~45 % H`) est parfaitement identifiable au centre de la fumée bleu nuit et de l'onde radiale déchiquetée.
2. **Rayons célestes chromatiques + réfraction** : à `2240 ms`, les rayons descendants présentent des bordures irisées cyan/magenta et les lignes du sol en périphérie sont visiblement ondulées.
3. **Sphère du vide contrastée** : pendant la chute (`2960 ms`), la sphère présente un cœur sombre net (non blanc uni) cerclé d'un bord Fresnel éclatant et parcouru d'éclairs blancs.
4. **Dôme 3D translucide et riche** : à `3680 ms`, le dôme noir (`~93 % H`) laisse voir les micro-étoiles internes, les anneaux empilés, les éclairs frappant la paroi et la couronne de cristaux cyan/noirs à la base.
5. **Contraste de luminance Acte 1 vs Acte 2** : le pic des rayons (`2240 ms`) surexpose nettement la scène alors que le cratère (`4720 ms`) crée une zone de noir profond plus sombre que le sol neutre.
6. **Galaxie spirale fluide et dissipation propre** : entre `4240 ms` et `5760 ms`, la spirale bleue tourne régulièrement à l'intérieur du cratère noir, puis s'érode complètement sans coupure brutale d'ici `6520 ms`.

---

## 9. Incertitudes

- **Cadence native du rendu original** : la source à `25 fps` (`40 ms/frame`) limite la précision sur les micro-flashs d'impact à `0 ms` et `3240 ms` ainsi que sur la fréquence haute du tremblement caméra.
- **Origine exacte du haut des rayons et de la sphère** : le sommet du cône de rayons (`2240 ms`) et le point d'apparition de la sphère (`2480 ms`) se situent hors-champ au-dessus du bord supérieur du cadre (`y < 0`).
- **Nature exacte de l'assombrissement global à `3240 ms`** : la baisse de luminance mesurée (`-11,6`) peut provenir soit d'un `Post-Process` (vignette/exposition), soit simplement de la surface noire opaque du dôme et du cratère couvrant ~30 % de l'image.
- **Échelle absolue en centimètres Unreal** : non mesurable sans connaître la taille exacte du personnage en monde 3D ; toutes les proportions sont donc référencées en `% H` et multiples de `H_perso`.
