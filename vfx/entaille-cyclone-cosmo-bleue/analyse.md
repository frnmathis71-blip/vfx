# Analyse VFX — Entaille cyclonique cosmique bleue (ralenti temporel, combo interne et fouet en croissant)

## 1. Source

- **Lien** : `https://vm.tiktok.com/ZN8XVn2Mj/` (URL résolue : `https://www.tiktok.com/@shirou1x/video/7711682833076456734`)
- **Passage analysé** : `00:00.25` à `00:07.50` (même effet d'environ `1,95 s` montré sous 3 angles de caméra : vue de dessus `00:00.25–00:02.30`, vue 3/4 isométrique `00:02.90–00:04.85`, vue de profil rasant `00:05.70–00:07.50`) `[mesuré]`.
  - **Origine temporelle de la fiche (`0 ms`)** : début de l'effet sur l'angle 3/4 principal (`00:02.90` de la vidéo, soit `#000` à 60 fps ; équivalent à `00:05.70` en vue profil).
  - **Durée active du VFX** : `1950 ms` (`0 ms` à `1950 ms`) `[mesuré]`.
- **Résolution utile (viewport 3D recadré sans panneaux d'interface)** : `590 × 470 px` (`x = 310..900, y = 755..1225` dans la source `1080 × 1920`) `[mesuré]`.
- **Cadence d'origine** : `60 images/s` (`16,67 ms/frame`) `[mesuré]`.
- **Cadence d'extraction** : `60 images/s` (cadence native intégrale requise car durée `< 2 s`) `[mesuré]`.
- **Repère d'échelle (personnage = `180 cm`)** :
  - Vue de profil (`p3 #000`) : `H_perso = 68 px` (`14,5 % H`) `[mesuré]` → `1 px ≈ 2,65 cm` `[estimé]`.
  - Vue 3/4 (`p2 #042`) : empreinte personnage `~85–98 px` (`18–20 % H`) `[mesuré]`.
  - **Cotes clés converties en `cm`** `[estimé]` : cyclone horizontal Ø `830–940 cm` suspendu à `Z = 145 cm` du sol ; croissant épaisseur ventre `48–74 cm` ; aiguilles cyan verticales hauteur `540 cm` ; traits d'encre noirs obliques longueur `450 cm` ; arche hémisphérique d'encre noire Ø `555 cm` × hauteur `430 cm` ; entailles en X longueur `475–635 cm` ; nova stellaire centrale Ø `720 cm` ; lumière ponctuelle au sol rayon `360 cm`.
- **Images de référence** (`reference/`) : 7 images chronologiques vue 3/4 (`0000ms.png`, `0150ms.png`, `0450ms.png`, `0950ms.png`, `1300ms.png`, `1650ms.png`, `1750ms.png`) + 3 images vue de profil rasant (`0450ms-profil.png`, `1050ms-profil.png`, `1300ms-profil.png`).

---

## 2. Résumé

Combo d'entaille d'épée à dilatation temporelle stylisé anime : un coup circulaire initial lance un large anneau cyclonique bleu-blanc qui se fige presque totalement en ralenti dans les airs tandis que le personnage exécute une rafale de coups croisés internes soulignés par des arches d'encre noire et un éclat stellaire central, avant que le cyclone ne reprenne sa vitesse en un fouet en croissant qui se referme brutalement.  
- **Rôle en jeu** : compétence signature d'épéiste rapide (style *Judgement Cut* / anime combat 3D) combinant contrôle de zone circulaire (`~4–5× H_perso`), multi-coups internes rapides et coup de grâce à la reprise du temps.
- **Style** : anime stylisé « ink & plasma » haut contraste (reproductible sous Unreal Engine Niagara + Shaders), opposant des croissants blancs HDR bordés de bleu cobalt (`#2E4CBE` / `#4869DD`) à des traits calligraphiques et arches d'encre noir-bleu (`#000712` / `#001929`).

---

## 3. Chronologie

| Phase | Début (ms) | Fin (ms) | Durée (ms) | Ce qui se passe |
| --- | ---: | ---: | ---: | --- |
| **1. Anticipation & déclenchement** | `0` | `150` | `150` `[mesuré]` | Le personnage bondit vers l'avant et déclenche une première entaille circulaire 360° blanche et cyan aveuglante (`150 ms`, pic luminance `+24,0` `[mesuré]`) projetant des volutes blanches et des gouttelettes verticales. |
| **2. Maintien en ralenti (*Time-Freeze*)** | `150` | `850` | `700` `[mesuré]` | L'anneau cyclonique (`53,2 % W × 58,7 % H` en 3/4, suspendu à `~0,8× H_perso` du sol en profil `[mesuré]`) **ralentit quasi à l'arrêt** (`TimeScale ≈ 0,05–0,10` `[estimé]`) : croissant brillant blanc-bleu, tourbillon interne bleu galaxie, `2–3` aiguilles verticales cyan et `2` traits d'encre noirs obliques figés en l'air (`0450ms-profil.png`). |
| **3. Rafale interne & arches d'encre noire** | `850` | `1200` | `350` `[mesuré]` | Toujours sous le cyclone figé, le personnage porte `3 à 4` taillades croisées ultra-rapides au centre (`0950ms.png`, flash en X `#FFFFFF` / `#4869DD`), entouré d'un **dôme/arche hémisphérique bordé d'encre noire** et de gribouillis verticaux noirs stylisés (`1050ms-profil.png`). |
| **4. Impact final — Nova stellaire centrale** | `1250` | `1550` | `300` `[mesuré]` | Une explosion radiale en étoile à 8–10 branches blanc-bleu (`46,1 % W × 34,9 % H` `[mesuré à 1300 ms]`, luminance `+14,5` `[mesuré]`) détone au centre du personnage pendant qu'une dernière grande arche d'encre noire pulse autour de lui. |
| **5. Reprise du temps & fouet en croissant** | `1600` | `1950` | `350` `[mesuré]` | L'anneau cyclonique **reprend brusquement pleine vitesse** (`1650 ms`), son croissant blanc-cyan fouette de `270°` dans le sens horaire en traînant une bordure noire acérée (`1650ms.png` → `1750ms.png`), puis s'affine en ruban bleu fin et s'éteint avec des étincelles blanches à `1950 ms` `[mesuré]`. |

---

## 4. Couches (de l'arrière vers l'avant)

### Couche 1 — Éclairage ponctuel au sol
- **Type** : lumière (`PointLight` centrée sous le personnage).
- **Forme, texture, blend mode** : reflet diffus circulaire bleu-violet directement visible sur le sol sombre sous le personnage en vue profil (`1050ms-profil.png`, diamètre `~2,0× H_perso` `[estimé]`).
- **Couleurs hex et opacité** : bleu-indigo `#3656B6` / `#2E4CBE` `[mesuré]`, intensité pulsant sur les pics (`150 ms`, `950 ms`, `1300 ms`).
- **Début / fin et courbe** : `50–1900 ms` `[mesuré]`.

### Couche 2 — Disque tourbillonnaire cosmique bleu (Intérieur du cyclone)
- **Type** : mesh disque / tore aplati horizontal placé à `~0,8× H_perso` du sol (shader UV polaire de plasma tourbillonnant).
- **Forme, texture, blend mode** : nappe circulaire `314 × 276 px` en 3/4 (`53,2 % W × 58,7 % H`, `~4,6× H_perso` en largeur `[mesuré à 450 ms]`), texture de volutes sombres/bleues spiralées avec vide central sombre, `Translucent` / `Additive`.
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` disque, vie `1750 ms` (`150–1900 ms` `[mesuré]`), expansion rapide `40 % → 100 %` (`100–250 ms`), taille constante en ralenti, dissolution `1650–1900 ms`.
- **Vitesse, direction, gravité, rotation** : rotation rapide (`~540°/s` `[estimé]`) de `0 à 200 ms`, puis **ralentie à `~15–30°/s` (`TimeScale ×0,05`)** de `250 à 1550 ms`, puis reprise rapide à `1600 ms` `[mesuré]`.
- **Couleurs hex et opacité** : `#2E4CBE` / `#171FA6` (tourbillon) sur ombres `#000712` `[mesuré]`, opacité `70 %` (`250–850 ms`) → `40 %` (`1000–1550 ms`) → `0 %` (`1900 ms`) `[estimé]`.
- **Début / fin et courbe** : `150–1900 ms` `[mesuré]`, courbe de vitesse en « créneau de ralenti ».

### Couche 3 — Croissant d'entaille principal (Bordure extérieure du cyclone)
- **Type** : mesh ruban circulaire effilé (arc de `~220°–260°`) à double shader (blanc-cyan additif + queue d'encre noire).
- **Forme, texture, blend mode** : croissant lumineux effilé encerclant le disque (`diamètre ~314–354 px` = `5,2× H_perso` `[mesuré sur 0450ms.png et 0450ms-profil.png]`), épaisseur maximale `18–28 px` au ventre et effilée en pointe, doublé à la reprise (`1650–1750 ms`) d'un bord noir opaque `#000000` dans son sillage (`1650ms.png`). Blend mode : `Additive` (corps lumineux) + `Translucent` (traînée noire).
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` croissant principal (`100–1950 ms`) + `1` fin arc secondaire en fin de course (`1800–1950 ms`) `[mesuré]`.
- **Vitesse, direction, gravité, rotation** : même courbe de dilatation temporelle que la couche 2 : fouet initial (`100–200 ms`), gel quasi complet en haut-gauche (`250–1550 ms`), puis **fouet final horaire de `270°` en `200 ms` (`1600–1800 ms`, `~1350°/s` `[mesuré]`)**.
- **Couleurs hex et opacité** : cœur `#FFFFFF` / `#FCFFFF`, aura `#4869DD` / `#549CCE`, bordure d'ombre `#000000` `[mesuré]`, opacité `100 % → 0 %` à `1950 ms`.
- **Début / fin et courbe** : `100–1950 ms` `[mesuré]`.

### Couche 4 — Aiguilles verticales cyan et traits d'encre obliques figés (Vue 3D)
- **Type** : particules / meshes plans verticaux et obliques (`Velocity Aligned` figés par le ralenti).
- **Forme, texture, blend mode** :
  - `2–3` fines aiguilles d'énergie cyan-blanc s'élevant verticalement depuis le cyclone jusqu'à `~3,0× H_perso` de haut (`0450ms-profil.png`, `#FFFFFF` / `#488FB6`, `Additive`).
  - `2` traits noirs rigides en pointe (`longueur ~2,5× H_perso`, `#001929` / `#000000`, `Translucent` opaque) projetés en diagonale haut-droite depuis le bord du croissant (`0450ms-profil.png` et `1050ms-profil.png`).
- **Nombre d'éléments, durée de vie, taille début/fin** : `5–6` éléments majeurs maintenus figés `~1200 ms` (`250–1500 ms` `[mesuré]`).
- **Début / fin et courbe** : `250–1550 ms` `[mesuré]`, figés durant le ralenti puis évaporés à la reprise du temps.

### Couche 5 — Dôme / Arches d'encre noire & gribouillis électriques (Combo interne)
- **Type** : mesh hémisphère/arche stylisée (shader *cel-shaded / ink outline* + dégradé blanc en partie basse) + sprites d'éclairs gribouillés noirs.
- **Forme, texture, blend mode** :
  - **Arche hémisphérique** (`850–1850 ms`) : dôme creux entourant le personnage (`diamètre ~210 px` = `3,1× H_perso`, hauteur `~2,4× H_perso` `[mesuré sur 1050ms-profil.png]`), silhouette supérieure tracée en **encre noir-bleu déchirée `#001929`** et base remplie d'un voile blanc-gris translucide qui se dissout vers le haut, `Translucent` / `Masked`.
  - **Éclairs noirs verticaux** : `3–5` motifs en zigzag verticaux noirs (`#000712`, voir gauche de `1050ms-profil.png`), `Masked`, clignotant à chaque coup du combo interne (`850–1850 ms`, vie `50–100 ms`).
- **Nombre d'éléments, durée de vie, taille début/fin** : `3–4` pulsations successives d'arches (`850`, `1050`, `1300`, `1750 ms` `[mesuré]`), chaque arche s'ouvrant en `~150–250 ms`.
- **Début / fin et courbe** : `850–1850 ms` `[mesuré]`, expansion `ease-out` brève puis érosion alpha.

### Couche 6 — Entailles en X, Nova stellaire centrale et étincelles étoilées
- **Type** : sprites de coupes lumineuses orientées + sprite starburst radial 8–10 branches + particules d'étoiles 4 branches et points blancs.
- **Forme, texture, blend mode** :
  - **Taillades en X** (`850–1200 ms`) : `3–4` traits croisés ultra-vifs centrés sur le personnage (`longueur ~180–240 px`, `#FFFFFF` / `#4869DD`, voir `0950ms.png`), vie unitaire `65–100 ms` `[mesuré]`, `Additive`.
  - **Nova stellaire** (`1250–1500 ms`) : étoile rayonnante à 8–10 pics aigus (`272 × 164 px` = `46,1 % W × 34,9 % H` `[mesuré à 1300 ms]`), cœur `#FFFFFF` / bords `#4B6AD3` / `#244DA8` `[mesuré]`, `Additive`.
  - **Étoiles 4 branches & étincelles** (`0–1950 ms`) : `15–25` petites étoiles scintillantes (`6–14 px`, `#FFFFFF` / `#549CCE`) orbitant lentement dans le cyclone puis éjectées en fin d'effet.
- **Début / fin et courbe** : `0–1950 ms` `[mesuré]`, éclats internes en `step` puis fondu `ease-out` très vif (`100–150 ms`).

---

## 5. Caméra et sensation

- **Mouvement de caméra** : caméra statique sur chacun des 3 angles de démonstration (aucun zoom forcé dans le VFX lui-même ; la sensation de cinématique vient entièrement de la **modulation de `TimeScale` des particules**).
- **Tremblement de caméra** : aucun tremblement caméra dans l'éditeur de démonstration (recommandé en jeu Unreal : micro-secousses sur chaque taillade interne `900–1200 ms` et choc sec sur `150 ms` et `1300 ms`).
- **Dynamique de luminance (vue 3/4, base `29,4 / 255`)** :
  - Pic 1 (entaille initiale `150 ms`) : `53,3` (`+24,0`) `[mesuré]`.
  - Palier de ralenti (`450–750 ms`) : retombée posée à `35,9–37,9` (`+6,5 à +8,6`) `[mesuré]`.
  - Pic 2 (nova centrale `1250–1300 ms`) : `43,9` (`+14,5`) `[mesuré]`.
- **Bloom** : bloom propre et ciblé sur les cœurs blancs `#FFFFFF` (croissant, taillades en X, nova centrale), laissant parfaitement secs et opaques les traits et arches d'encre noire `#000000` / `#001929`.

---

## 6. Pourquoi ça marche

1. **Modulation de vitesse (`TimeScale` / *Hitstop* sur l'anneau externe)** : figer presque totalement le grand cyclone extérieur pendant `1,3 s` tandis que le personnage enchaîne des coups à vitesse normale à l'intérieur, puis relâcher brutalement le cyclone dans un fouet de `270°` en `200 ms`, crée une dynamique anime digne d'un combat de boss.
2. **Double lecture horizontale + verticale en 3D** : combiner un disque horizontal flottant (`~0,8× H_perso`) avec des arches hémisphériques noires et des aiguilles verticales élancées garantit que l'effet reste spectaculaire aussi bien vu du dessus que de profil rasant.
3. **Mariage encre noire calligraphique + plasma blanc-bleu** : les zigzags noirs verticaux, les 2 aiguilles noires diagonales, les arches cerclées d'encre et la traînée noire derrière le fouet final empêchent le bleu/blanc de paraître générique et renforcent l'aspect tranchant.
4. **Clarté de la silhouette du personnage** : le centre du cyclone reste sombre et aéré pendant le ralenti (`450 ms`), rendant chaque mouvement d'épée du personnage parfaitement lisible avant la nova finale (`1300 ms`).

---

## 7. Recette (Unreal Engine 5.8 — Niagara, un émetteur par couche)

Système unique `NS_EntailleCycloneCosmoBleue` (`Duration = 1,95 s`, échelle `H_perso = 180 cm`, plan du cyclone à `Z = 145 cm` `[estimé]`). Paramètre système `User.CycloneTimeScale(t)` : `1,0` (`0,00–0,20 s`) → **`0,05`** (`0,20–1,58 s`, ralenti temporel) → **`1,8`** (`1,60–1,95 s`, reprise en fouet). Émetteurs classés par ordre d'importance :

1. **`NE_03_CroissantPrincipal` (Couche 3 — Croissant blanc-bleu + bordure noire de fouet, `0,10–1,95 s`)**
   - **Spawn** : `Spawn Burst Instantaneous = 1` (croissant lumineux + croissant noir décalé de `-15°`) à `t = 0,10 s` + `Spawn Burst = 1` (fin arc secondaire) à `t = 1,80 s`.
   - **Modules** : `Initialize Particle` (`Lifetime = 1,85 s`, position `Z = 145 cm`), `Scale Mesh Size` (Ø `880 cm`, épaisseur ventre `60 cm` `[estimé]`), `Update Mesh Orientation` (`Rotation Rate Z = -750°/s * User.CycloneTimeScale`, produisant le fouet de `270°` en `0,20 s` à la reprise `1,60–1,80 s`), `Scale Color`.
   - **Renderer** : `Mesh Renderer` (`SM_CrescentArc240` ×2).
   - **Matériau** : `M_CosmicCrescent` (`Additive`, `#FFFFFF / #FCFFFF` cœur HDR `×8`, bord `#4869DD / #549CCE`), `M_CrescentBlackTrail` (`Translucent`, **noir `#000000`**, opacité `0,90` activée surtout sur `1,60–1,80 s`).
   - **Courbes** : `Scale(t)` `0,4 → 1,0` (`0,10–0,20 s`), stable en ralenti, affinement `1,0 → 0,15` (`1,80–1,95 s`) ; `BlackTrailAlpha(t)` `0,2` (`0,20–1,55 s`) → `0,95` (`1,60–1,78 s`) → `0,0` (`1,90 s`).

2. **`NE_02_DisqueTourbillon` (Couche 2 — Disque cosmique bleu interne, `0,15–1,90 s`)**
   - **Spawn** : `Spawn Burst Instantaneous = 1` à `t = 0,15 s`.
   - **Modules** : `Initialize Particle` (`Lifetime = 1,75 s`, `Z = 140 cm`), `Scale Mesh Size` (Ø `350 → 830 cm` `[estimé]`), `Update Mesh Orientation` (`Rotation Rate Z = -540°/s * User.CycloneTimeScale`), `Dynamic Material Parameters` (`SwirlPan * User.CycloneTimeScale`).
   - **Renderer** : `Mesh Renderer` (`SM_FlatRingDisk`).
   - **Matériau** : `M_CosmicSwirlDisk` (`Translucent`/`Additive`, `PolarCoordinates` + bruit spiralé `#2E4CBE / #171FA6` sur creux `#000712`, centre évidé).
   - **Courbes** : `Opacity(t)` : `0,70` (`0,25–0,85 s`) → `0,40` (`1,00–1,55 s`) → `0,0` (`1,90 s`, `ease-out`).

3. **`NE_05_ArchesEncreNoire` (Couche 5 — Dômes d'encre noire & zigzags verticaux du combo interne, `0,85–1,85 s`)**
   - **Spawn** : `Spawn Burst = 1` (arche) + `Spawn Burst = 4` (zigzags verticaux) à `t = 0,85 s`, `1,05 s`, `1,30 s` et `1,75 s` (vitesse normale `1,0`, hors ralenti).
   - **Modules** : `Initialize Particle` (`Lifetime = 0,22 s` arche ; `0,08 s` zigzags), `Scale Mesh Size` (arche Ø `280 → 555 cm`, hauteur `430 cm` `[estimé]`), `Shape Location` (Ring rayon `260 cm` pour les zigzags), `Dynamic Material Parameters` (`InkErosion`).
   - **Renderer** : `Mesh Renderer` (`SM_InkHemisphereArch`) + `Sprite Renderer` (`Facing Y-Locked` pour les zigzags noirs).
   - **Matériau** : `M_InkArch` (`Translucent`/`Masked`, couronne haute **noir-bleu `#001929`** à découpe `Step` dure + moitié basse voile blanc-gris `opacité 0,35`), `M_BlackZigzag` (`Masked`, `#000712`).
   - **Courbes** : `ArchScale(Age)` `0,5 → 1,15` (`ease-out`) ; `InkErosion(Age)` `0,0` (`0–0,5`) → `1,0` (`1,0`).

4. **`NE_06_ComboX_NovaEtEtoiles` (Couche 6 — Entailles en X, nova 8–10 branches & étoiles 4 branches, `0,00–1,95 s`)**
   - **Spawn** : `Spawn Burst = 1` entaille X à `0,85`, `0,95`, `1,08`, `1,18 s` ; `Spawn Burst = 1` nova centrale à `1,25 s` ; `Spawn Burst = 20` petites étoiles 4 branches à `0,10 s`.
   - **Modules** : `Initialize Particle` (`Lifetime = 0,09 s` X-slash ; `0,25 s` nova ; `1,85 s` étoiles), `Scale Sprite Size` (X-slash `550 × 80 cm` ; nova Ø `720 cm` ; étoiles `16–36 cm` `[estimé]`), `Vortex Force * User.CycloneTimeScale` sur les étoiles puis impulsion radiale `800 cm/s` à `1,60 s`.
   - **Renderer** : `Sprite Renderer` (`Facing Camera`, rotations aléatoires sur X-slash).
   - **Matériau** : `M_XSlash` (`Additive`, `#FFFFFF / #4869DD` HDR `×10`), `M_StarburstNova` (`Additive`, 8–10 pics `#FFFFFF / #4B6AD3 / #244DA8` HDR `×12`), `M_FourPointStar` (`Additive`, `#FFFFFF / #549CCE`).
   - **Courbes** : `NovaScale(Age)` `0,2 → 1,1` (`0,0–0,25`, `ease-out`) → `0,0` (`1,0`, `ease-in`).

5. **`NE_04_Aiguilles3D` & `NE_01_LumiereSol` (Couches 4 & 1 — Aiguilles figées & lumière au sol)**
   - **Spawn** : `NE_04` : `Spawn Burst = 3` (aiguilles verticales cyan) + `Spawn Burst = 2` (traits obliques noirs) à `t = 0,25 s` ; `NE_01` : `Spawn Burst = 1` (`Light`, `0,05–1,90 s`).
   - **Modules** : `NE_04` : `Lifetime = 1,30 s`, `Scale Sprite Size` (aiguilles cyan `40 × 540 cm` ; traits noirs `25 × 450 cm` inclinés `+30°` `[estimé]`), mouvement figé par `User.CycloneTimeScale` ; `NE_01` : `Light Radius = 360 cm` à `Z = 60 cm`.
   - **Renderer** : `Sprite Renderer` (`Velocity/Custom Aligned` pour aiguilles) + `Light Renderer` (`#3656B6 / #2E4CBE`).
   - **Matériau** : `M_CyanNeedle` (`Additive`, `#FFFFFF / #488FB6`), `M_InkNeedle` (`Masked`, `#001929 / #000000`).
   - **Courbes** : `NeedleAlpha(t)` `1,0` (`0,25–1,50 s`) → `0,0` (`1,60 s`) ; `LightIntensity(t)` pics à `0,15 s`, `0,95 s` et `1,30 s`.

---

## 8. Critères de réussite

> **Vérification du rendu** : contrôler uniquement les captures PNG générées dans `rendus/` et les paramètres documentés dans `parametres.md` (ne pas ouvrir les fichiers `.uasset`).

1. **Ralenti temporel immédiatement perceptible** : entre `250 ms` et `1550 ms`, le grand croissant bleu-blanc et ses aiguilles restent quasi figés en l'air pendant que les coups internes claquent à vitesse normale.
2. **Lisibilité 3D de profil** : vu de profil (`1050 ms`), on distingue clairement l'élévation du cyclone horizontal (`~0,8× H_perso`), les aiguilles cyan montant haut dans le ciel, les 2 aiguilles noires diagonales et l'arche hémisphérique bordée d'encre noire autour du personnage.
3. **Contraste encre noire vs blanc HDR** : les gribouillis noirs verticaux, le contour de l'arche et la traînée noire du fouet final restent franchement noirs (non délavés par le bloom bleu).
4. **Double pic lumineux net** : les captures à `150 ms` (ouverture 360°) et `1300 ms` (nova stellaire à 8–10 branches au centre) forment deux pics blancs nets encadrant la séquence.
5. **Reprise en fouet propre (`1600–1950 ms`)** : le croissant externe reprend brusquement sa rotation sur `270°` en `~200 ms` avant de s'affiner et disparaître complètement à `1950 ms`.

---

## 9. Incertitudes

- **Moteur source vs moteur cible** : la vidéo source provient d'un éditeur tiers (visible dans les panneaux latéraux ignorés lors du recadrage) ; la recette ci-dessus traduit intégralement les techniques visuelles (modulation de vitesse, arches d'encre, rubans croissants, particules) en pipeline natif Unreal Engine (Niagara + Material Editor).
- **Taille absolue en centimètres** : le personnage étant stylisé (proportions compactes), toutes les dimensions sont référencées en multiples de `H_perso` (`~4,6–5,2× H_perso` de diamètre pour le cyclone) ; pour un personnage Unreal standard de `180 cm`, cela correspond à un diamètre d'environ `800–900 cm` (à ajuster selon la portée gameplay souhaitée `[supposé]`).
- **Effet de caméra en jeu réel** : la vidéo de démonstration ayant une caméra éditeur fixe, aucun *Camera Shake* ni *FOV punch* n'a pu être mesuré directement.
