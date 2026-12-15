# Analyse VFX — Entaille cyclonique cosmique bleue (ralenti temporel, combo interne et fouet en croissant)

## 1. Source

- **Lien** : `https://vm.tiktok.com/ZN8XVn2Mj/` (URL résolue : `https://www.tiktok.com/@shirou1x/video/7711682833076456734`)
- **Passage analysé** : `00:00.25` à `00:07.50` (même effet d'environ `1,95 s` montré sous 3 angles de caméra : vue de dessus `00:00.25–00:02.30`, vue 3/4 isométrique `00:02.90–00:04.85`, vue de profil rasant `00:05.70–00:07.50`) `[mesuré]`.
  - **Origine temporelle de la fiche (`0 ms`)** : début de l'effet sur l'angle 3/4 principal (`00:02.90` de la vidéo, soit `#000` à 60 fps ; équivalent à `00:05.70` en vue profil).
  - **Durée active du VFX** : `1950 ms` (`0 ms` à `1950 ms`) `[mesuré]`.
- **Résolution utile (viewport 3D recadré sans panneaux d'interface)** : `590 × 470 px` (`x = 310..900, y = 755..1225` dans la source `1080 × 1920`) `[mesuré]`.
- **Cadence d'origine** : `60 images/s` (`16,67 ms/frame`) `[mesuré]`.
- **Cadence d'extraction** : `60 images/s` (cadence native intégrale requise car durée `< 2 s`) `[mesuré]`.
- **Repère d'échelle (personnage)** :
  - Vue de profil (`p3 #000`) : `H_perso = 68 px` (`14,5 % H`) `[mesuré]`.
  - Vue 3/4 (`p2 #042`) : empreinte personnage `~85–98 px` (`18–20 % H`) `[mesuré]`.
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

## 7. Recette (Unreal Engine — Niagara, Materials)

1. **Contrôle de dilatation temporelle dans Niagara (`0,00–1,95 s`)**
   - Créer un `Niagara System` (`NS_CosmicCycloneSlash`) avec un paramètre `User.CycloneTimeScale` (ou une courbe de `Rotation Rate` / `UV Panner Speed` intégrée) suivant le profil : `1,0` (`0,00–0,20 s`) → **`0,05`** (`0,20–1,58 s`) → **`1,8`** (`1,60–1,95 s`).
   - Appliquer ce multiplicateur uniquement aux émetteurs de la couronne externe (disque tourbillon, croissant principal, aiguilles figées), tout en laissant les émetteurs du combo interne tourner à vitesse `1,0`.

2. **Cyclone horizontal & Croissant double-couche (`0,10–1,95 s`)**
   - *Disque interne* : mesh anneau/disque à `Z = +80 cm` (`~0,8× H_perso`), shader `Translucent` polaire avec bruit spiralé `#2E4CBE` / `#000712`.
   - *Croissant principal* : mesh ruban arc `240°` en `Additive` (`#FFFFFF` / `#4869DD` HDR `×6`, pointe effilée par masque UV) + un second ruban identique décalé de `-15°` en `Translucent` **noir pur `#000000`** activé surtout lors du fouet final (`1,60–1,80 s`).
   - *Aiguilles 3D* : `3` sprites verticaux étirés cyan (`Additive`) + `2` sprites/meshes d'aiguilles obliques noires (`Masked`, `#001929`) figés sur le périmètre.

3. **Arches d'encre noire & gribouillis verticaux (`0,85–1,85 s`)**
   - Mesh hémisphère creux (`SM_InkArch`) à matériau `Translucent` / `Masked` : bord supérieur en noir opaque `#001929` découpé par un bruit dur (`Step`), moitié inférieure en voile blanc-gris doux (`opacité 35 %`), animé en `Scale` rapide (`0,5 → 1,2`) sur `4` impulsions (`0,85`, `1,05`, `1,30`, `1,75 s`).
   - Émetteur de `4` sprites verticaux de traits zigzag noirs (`Masked`, durée `0,08 s`) apparaissant autour du dôme à chaque coupe.

4. **Rafale interne en X, Nova stellaire et Étoiles (`0,85–1,95 s`)**
   - Émetteur de `4` sprites d'entailles linéaires (`0,85–1,20 s`, orientations aléatoires en X, `#FFFFFF` / `#4869DD`, durée `0,08 s`).
   - À `1,25 s`, sprite `Facing Camera` d'étoile à 8–10 branches pointues (`#FFFFFF` / `#4B6AD3`, durée `0,25 s`, `Scale 0,2 → 1,1 → 0,0`).
   - Émetteur de `20` petites étoiles 4 branches en orbite ralentie puis éjectées radialement à `1,60 s`, plus une `PointLight` bleue `#3656B6` sous le personnage.

---

## 8. Critères de réussite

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
