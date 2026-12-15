# Analyse VFX — Zone d'onde aquatique harmonique (portée musicale, orbe clé de sol et pulsations)

## 1. Source

- **Lien** : `https://vm.tiktok.com/ZN8X4gHfr/` (URL résolue : `https://www.tiktok.com/@motionshape/video/7316695978197732614`)
- **Passage analysé** : `00:28.40` à `00:34.16` `[mesuré]` (frames 710 à 854).
  - **Origine temporelle de la fiche (`0 ms`)** : `00:28.56` de la vidéo (frame 714), apparition de la brume lumineuse initiale sur le sol. Les frames `710–713` (`-160 ms` à `-40 ms`) montrent le personnage seul avant déclenchement `[mesuré]`.
  - **Durée active du VFX** : `5360 ms` (`0 ms` à `5360 ms`, soit `00:28.56` à `00:33.92`, disparition complète des dernières gouttelettes à la frame 848) `[mesuré]`.
- **Résolution source** : `1110 × 576 px` (`H = 576 px`, `W = 1110 px`) `[mesuré]`.
- **Cadence d'origine** : `25 images/s` (`40 ms/frame`) `[mesuré]`.
- **Cadence d'extraction** : `25 images/s` (cadence native intégrale ; supérieure au minimum de `15 images/s`) `[mesuré]`.
- **Repère d'échelle (personnage)** :
  - Caméra totalement fixe sur tout le passage ; hauteur personnage `H_perso = 48–52 px` (`~8,5 % H`, partie lumineuse mesurée `38 px` à `f714` `[mesuré]`, silhouette complète avec jambes `~50 px` `[estimé]`).
- **Images de référence** (`reference/`) : `0000ms.png`, `0320ms.png`, `0960ms.png`, `1440ms.png`, `1520ms.png`, `1680ms.png`, `1840ms.png`, `2320ms.png`, `4960ms.png`.

---

## 2. Résumé

Zone d'effet aquatique et musicale ultra-élégante : un bassin circulaire en verre/mercure liquide bordé d'une portée musicale à 5 lignes se forme au sol, élève sur une colonne d'eau une sphère translucide renfermant une clé de sol (`𝄞`), puis un faisceau vertical la plonge au centre du bassin pour déclencher 4 pulsations harmoniques régulières faisant onduler la portée et jaillir des couronnes d'écume cyan.  
- **Rôle en jeu** : compétence de zone de soutien/soin ou de dégâts rythmiques périodiques (*DoT / HoT* à 4 ticks espacés de `~1,0 s`, style ARPG vue isométrique).
- **Style** : anime élégant / liquide-verre irisé (Unreal Engine), privilégiant la finesse des reflets spéculaires (`#FFFFFF` sur verre sombre `#262623`), une portée musicale graphique animée en onde sinusoïdale et de subtiles touches arc-en-ciel sans surcharge lumineuse.

---

## 3. Chronologie

| Phase | Début (ms) | Fin (ms) | Durée (ms) | Ce qui se passe |
| --- | ---: | ---: | ---: | --- |
| **1. Anticipation — Brume & bassin miroir** | `0` | `520` | `520` `[mesuré]` | Un halo gris-blanc doux au sol (`0 ms`) s'organise en anneau d'eau miroir ceinturé par une portée musicale circulaire à 5 lignes (`240–520 ms`). |
| **2. Élévation — Colonne d'eau & orbe clé de sol** | `560` | `1440` | `880` `[mesuré]` | Une colonne liquide verticale bleu-blanc soulève une sphère translucide (diamètre `~2,8× H_perso` `[mesuré]`) jusqu'à `y≈95` (`960 ms`), entourée d'un ruban d'eau hélicoïdal, d'une croix lumineuse et de notes de musique (`♪`, `♫`) flottantes ; la colonne s'affine et lâche l'orbe à son apogée (`1440 ms`). |
| **3. Impact — Pilier de plongée vertical** | `1520` | `1560` | `40–80` `[mesuré]` | Un faisceau vertical strié bleu glacé (`#94C4F9` / `#FFFFFF`, `19,8 % W` `[mesuré]`) tombe brutalement du haut de l'écran pour précipiter l'orbe au cœur du bassin. |
| **4. Maintien — Pulsation harmonique n° 1** | `1600` | `2600` | `1000` `[mesuré]` | Flash d'écume cyan au centre (`1680 ms`, `#2B7CF7` / `#FFFFFF`) poussant une couronne de vagues liquides et faisant onduler la portée musicale en 3–4 crêtes sinusoïdales (`1840 ms`, `h = 60,4 % H` `[mesuré]`), puis retour au calme miroir (`2040–2600 ms`) avec l'orbe clé de sol flottant au centre. |
| **5. Maintien — Pulsation harmonique n° 2** | `2640` | `3560` | `920` `[mesuré]` | Cycle identique (`+1040 ms` après le 1er) : flash cyan (`2640 ms`) → vague + ondulation de la portée (`2720–3040 ms`) → retour au bassin calme (`3080–3560 ms`). |
| **6. Maintien — Pulsation harmonique n° 3** | `3600` | `4600` | `1000` `[mesuré]` | Cycle identique (`+960 ms` après le 2e) : flash cyan (`3680 ms`) → vague + ondulation de la portée (`3760–4000 ms`) → retour au bassin calme (`4080–4600 ms`). |
| **7. Final & Dissipation — Pulsation n° 4 & évaporation** | `4640` | `5360` | `720` `[mesuré]` | Ultime flash cyan (`4720 ms`) qui dissout l'orbe central (`4800 ms`) et lance une dernière vague annulaire creuse (`4960–5120 ms`) se brisant en fines gouttelettes spéculaires jusqu'à disparition totale à `5360 ms` `[mesuré]`. |

---

## 4. Couches (de l'arrière vers l'avant)

### Couche 1 — Bassin annulaire en eau/verre sombre et centre obscur
- **Type** : mesh anneau 3D plat/légèrement bombé au sol (shader eau stylisée à reflets spéculaires forts / MatCap verre-mercure).
- **Forme, texture, blend mode** : anneau circulaire à deux bords nets (`330 × 272 px` en perspective isométrique, soit `29,7 % W × 47,2 % H`, diamètre `~6,6× H_perso` `[mesuré à 2320 ms]`), centre rempli d'un disque gris-noir doux (`#262623` `[mesuré]`) et anneau périphérique en liquide très brillant avec reflets blancs nets `#FFFFFF` et teinte bleu acier `#658DC2` `[mesuré]`. Blend mode : `Translucent` avec `Refraction` légère et fort `Specular`/`MatCap`.
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` bassin, vie `5280 ms` (`80–5360 ms` `[mesuré]`), expansion `0 → 100 %` (`80–400 ms`), stable jusqu'à `5040 ms`, effacement en gouttelettes (`5040–5360 ms`).
- **Vitesse, direction, gravité, rotation** : statique au sol, vagues de normal map glissant radialement vers l'extérieur, gravité `0`.
- **Couleurs hex et opacité** : fond `#262623` / `#2D3337`, reflets `#FFFFFF`, teinte `#658DC2` `[mesuré]`, opacité `75–85 %` `[estimé]`.
- **Début / fin et courbe** : `80–5360 ms` `[mesuré]`, apparition `ease-out`, disparition par érosion `ease-in`.

### Couche 2 — Portée musicale circulaire ondulante (5 lignes)
- **Type** : mesh cylindre bas / ruban circulaire vertical à 5 lignes parallèles animé par déformation sinusoïdale de sommets (`World Position Offset`).
- **Forme, texture, blend mode** : bande translucide ceinturant exactement le bord externe du bassin (`diamètre 330 px` = `29,7 % W` `[mesuré]`) portant **5 lignes blanches fines parallèles** (`portée musicale`) et quelques notes gravées ; au repos elle rase le sol (`hauteur ~12 px`), et lors de chaque pulsation (`1840 ms`, `2800 ms`, `3840 ms`, `4960 ms`) son bord supérieur **se soulève en vague sinusoïdale (`+70 à +90 px`, soit `hauteur totale 60,4 % H` `[mesuré sur 1840ms.png]`)** avec 3 à 4 crêtes harmoniques. Blend mode : `Additive` / `Translucent`.
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` couronne de portée, durée `5000 ms` (`240–5240 ms` `[mesuré]`).
- **Vitesse, direction, gravité, rotation** : rotation lente autour de l'axe vertical `~25–40°/s` `[estimé]`, ondulation verticale synchronisée sur les 4 beats (`période ~1000 ms` `[mesuré]`).
- **Couleurs hex et opacité** : lignes `#FFFFFF` avec halo `#8AB9F1` `[mesuré]`, opacité `65 %` au repos → `100 %` sur chaque vague → `0 %` à `5240 ms` `[estimé]`.
- **Début / fin et courbe** : `240–5240 ms` `[mesuré]`, crêtes en `ease-out` rapide (`160 ms`) puis retour amorti (`320 ms`).

### Couche 3 — Colonne d'élévation, ruban liquide et pilier de plongée (Acte 1)
- **Type** : mesh cylindre vertical + ruban hélicoïdal liquide + mesh de faisceau strié vertical.
- **Forme, texture, blend mode** :
  - **Colonne d'eau ascendante** (`560–1440 ms`) : fin faisceau cylindrique (`largeur ~28 px` `[mesuré sur 0960ms.png]`) entouré d'un voile liquide torsadé en hélice reliant le bassin à l'orbe, `#FFFFFF` cœur / `#8AB5FF` bord `[mesuré]`, `Additive` + `Translucent`.
  - **Pilier de plongée** (`1520–1560 ms`) : `3–5` bandes verticales lumineuses parallèles descendant du haut de l'écran (`w = 220 px`, `h = 356 px` = `61,8 % H` `[mesuré sur 1520ms.png]`), `#FFFFFF` / `#94C4F9` `[mesuré]`, `Additive`.
- **Nombre d'éléments, durée de vie, taille début/fin** : colonne `880 ms`, pilier d'impact `~80 ms` (`1520–1560 ms` `[mesuré]`).
- **Vitesse, direction, gravité, rotation** : flux UV ascendant sur la colonne (`560–1440 ms`), puis descente instantanée sur le pilier (`1520 ms`), gravité `0`.
- **Début / fin et courbe** : `560–1560 ms` `[mesuré]`.

### Couche 4 — Rayon prismatique vertical discret (bord arrière du bassin)
- **Type** : sprite/mesh plan vertical étroit (`Additive`).
- **Forme, texture, blend mode** : fin rai de lumière vertical (`largeur ~25–35 px`, `hauteur ~180–240 px` = `35 % H` `[mesuré sur 2320ms.png]`) s'élevant depuis le bord supérieur droit du bassin avec un délicat dégradé arc-en-ciel vertical (jaune-or/rose/vert/cyan pâle), `Additive`.
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` rai principal (plus 1–2 reflets très légers à gauche lors de l'élévation), vie `~4200 ms` (`400–4600 ms` `[mesuré]`).
- **Couleurs hex et opacité** : spectre pastel doux (or-pêche pâle, vert d'eau, bleu ciel `#8AB5FF`), opacité très subtile `20–30 %` `[estimé]`.
- **Début / fin et courbe** : `400–4600 ms` `[mesuré]`, fade-in/fade-out très doux.

### Couche 5 — Orbe aquatique avec clé de sol (`𝄞`) et notes flottantes
- **Type** : mesh sphère 3D (shader bulle de savon/verre sombre Fresnel irisé) + sprite clé de sol interne + particules sprites de notes de musique (`♪`, `♫`).
- **Forme, texture, blend mode** :
  - **Sphère** : diamètre `144 px` en élévation (`25,0 % H` `[mesuré à 960 ms]`, ramené à `~95 px` = `16,5 % H` une fois posée au centre du bassin `[mesuré sur 2320ms.png]`), intérieur sombre translucide `#383B48` / `#262623`, bord Fresnel brillant `#8AB5FF` / `#FFFFFF` avec subtils reflets irisés bulle de savon (`Translucent` + `Additive`).
  - **Clé de sol (`𝄞`)** : glyphe blanc pur `#FFFFFF` centré dans la sphère, cerclé d'une couronne de `6–8` minuscules notes blanches en orbite (`2320ms.png`), `Additive`.
  - **Notes ascendantes** : `6–12` sprites de notes (`♪`, `♫`, `8–16 px` `[mesuré sur 0960ms.png et 1840ms.png]`), `#FFFFFF`, s'élevant doucement autour de l'orbe et du bassin (`40–90 px/s` `[estimé]`, vie `700–1200 ms`).
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` orbe (`560–4800 ms` `[mesuré]`), dissoute dans la 4e pulsation à `4760–4800 ms`.
- **Vitesse, direction, gravité, rotation** : monte de `y=340 → y=95` entre `560` et `1440 ms` (`~280 px/s` en `ease-out`), plonge instantanément au centre à `1520 ms`, puis oscille très légèrement verticalement (`±4 px` `[estimé]`) jusqu'à `4800 ms`.
- **Début / fin et courbe** : `560–4800 ms` `[mesuré]`.

### Couche 6 — Couronnes d'écume cyan et vagues d'éclaboussures (4 pulsations)
- **Type** : particules / meshes annulaires d'éclaboussures liquides + sprites d'écume brillante + gouttelettes.
- **Forme, texture, blend mode** : à chaque battement (`1600`, `2640`, `3600`, `4640 ms`), un **disque d'écume cyan-blanc bouillonnant** (`#FFFFFF` centre, `#2B7CF7` / `#8AB9F1` franges `[mesuré à 1680 ms]`) s'ouvre du centre vers le bord externe en `~360 ms`, projetant une couronne d'eau transparente découpée en nappes fluides (voir `1840ms.png`) et quelques fines gouttelettes périphériques. Blend mode : `Additive` (flash cyan) + `Translucent` (nappes d'eau spéculaires).
- **Nombre d'éléments, durée de vie, taille début/fin** : `4` impulsions espacées de `~1000 ms` (`1600`, `2640`, `3600`, `4640 ms` `[mesuré]`), durée individuelle `~440 ms`, diamètre `20 % → 100 %` du bassin (`65 px → 330 px` `[mesuré]`).
- **Vitesse, direction, gravité, rotation** : expansion radiale `ease-out` (`~550 px/s` initial `[estimé]`), gravité nulle sur la vague au sol, légère retombée sur les gouttes.
- **Couleurs hex et opacité** : `#FFFFFF` → `#2B7CF7` → `#8AB9F1` `[mesuré]`, opacité `100 %` au centre (`T+80 ms`) → `0 %` en atteignant la portée (`T+440 ms`).
- **Début / fin et courbe** : `1600–5120 ms` `[mesuré]`, 4 cycles réguliers à `1,0 Hz`.

---

## 5. Caméra et sensation

- **Mouvement de caméra** : **caméra totalement fixe** sur toute la séquence (`H_perso` et grille au sol strictement immobiles `[mesuré]`), ce qui accentue la pureté chorégraphique et musicale de la zone.
- **Tremblement de caméra** : aucun tremblement visible (ou imperceptible `< 1 px` `[mesuré]`) — sensation fluide, harmonieuse et apaisante plutôt que brutale.
- **Dynamique de luminance (base neutre = `87,5 / 255`)** : variation très mesurée et raffinée : pics doux et réguliers de `+8,2` à `+9,6 / 255` sur le pilier (`1520 ms`) et les 4 pulsations cyan (`1680`, `2640`, `3680`, `4720 ms`) `[mesuré]`, sans jamais aveugler l'écran.
- **Bloom** : bloom fin et sélectif sur le cœur de l'orbe, le pilier vertical, la clé de sol et les 4 éclats d'écume cyan, préservant la netteté chirurgicale des 5 lignes de la portée musicale.

---

## 6. Pourquoi ça marche

1. **Fusion visuelle « eau + musique » immédiatement iconique** : transformer le bord d'un bassin d'eau en une **portée musicale circulaire à 5 lignes** qui vibre physiquement à chaque battement rend le thème musical lisible instantanément sans texte ni UI.
2. **Cadence métronomique à `1,0 Hz` (`~1000 ms` par pulsation)** : les 4 battements très réguliers (`1600`, `2640`, `3600`, `4640 ms`) avec alternance nette « éclat cyan animé (`400 ms`) / calme miroir (`600 ms`) » donnent au joueur une lecture temporelle parfaite des ticks de soin ou de dégâts.
3. **Contraste de matériaux (verre-mercure sombre vs écume cyan HDR)** : le bassin miroir très sombre (`#262623`) aux reflets blancs ciselés empêche l'effet d'être fade sur un sol gris neutre, et fait jaillir les 4 éclats cyan `#2B7CF7` et la clé de sol blanche.
4. **Délicatesse des micro-accents irisés** : le discret rai prismatique vertical sur le bord du bassin et les reflets « bulle de savon » de l'orbe apportent une richesse chromatique subtile qui élève la qualité perçue.

---

## 7. Recette (Unreal Engine — Niagara, Materials)

1. **Bassin liquide miroir & Portée musicale ondulante (`0,08–5,36 s`)**
   - *Bassin* : mesh anneau UV polaires au sol, matériau `Translucent` utilisant une `Normal Map` d'ondes concentriques en `Panner` radial + `MatCap` (ou `ReflectionVector` sur cubemap sombre à forts points blancs) + `BaseColor = #262623` et `Fresnel` `#658DC2 → #FFFFFF`.
   - *Portée musicale* : mesh cylindre ouvert sans couvercle entourant le bassin ; texture alpha de `5` fines lignes horizontales nettes (`Additive` / `Translucent`). Dans le `Vertex Shader` (`World Position Offset`), déplacer `Z` de `sin(Angle * 4 + Time * 6) * WaveAmplitude * (1 - V)` où `WaveAmplitude` est pilotée par une courbe à 4 pics calés à `1,68 s`, `2,68 s`, `3,68 s`, `4,72 s`.

2. **Orbe bulle de savon + Clé de sol (`0,56–4,80 s`)**
   - Mesh sphère `Translucent` avec `BaseColor = #262623`, `Fresnel` (Exponent `3,0`) multiplié par un `Thin Film / Iridescence LUT` subtil (`#8AB5FF` / rose / or pâle) et fort spéculaire blanc.
   - Placer à l'intérieur un sprite `Facing Camera` portant la clé de sol `#FFFFFF` (HDR `×3`) + un émetteur Niagara d'orbite de `8` micro-notes (`Vortex/Orbital Velocity`) et un émetteur de `8–10` notes ascendantes (`Velocity Z = +60`).
   - Animer la hauteur `Z` de l'orbe par courbe : montée `ease-out` (`0,56–1,44 s`), chute quasi instantanée (`1,52 s`), flottement sinusoïdal lent (`1,60–4,76 s`).

3. **Colonne d'élévation & Pilier de plongée (`0,56–1,56 s`)**
   - Cylindre fin `Additive` (`#8AB5FF` / `#FFFFFF`) entouré d'un mesh ruban hélicoïdal translucide (`0,56–1,44 s`), puis à `1,52 s` activation pendant `0,08 s` d'un cylindre vertical large à texture de `4` bandes lumineuses verticales (`#94C4F9` / `#FFFFFF`).

4. **Système des 4 pulsations d'écume cyan (`1,60–5,12 s`)**
   - Dans Niagara, configurer un `Spawn Burst Instantaneous` en boucle de `4` cycles espacés de `1,00 s` (départ `1,60 s`) déclenchant à chaque tick :
     - un disque d'écume radiale (`Additive`, texture de caustiques/écume cellulaire qui s'expanse de `20 % → 100 %` en `0,40 s`, couleur `#FFFFFF → #2B7CF7 → #8AB9F1`) ;
     - une couronne de nappes liquides `Translucent` spéculaires qui s'ouvrent jusqu'à la portée et retombent ;
     - au 4e tick (`4,64 s`), déclencher la disparition de l'orbe et l'érosion en gouttelettes du bassin (`5,04–5,36 s`).

5. **Rai prismatique vertical (`0,40–4,60 s`)**
   - Simple plan vertical (`Sprite` / `Mesh`) posé sur le bord arrière du bassin en `Additive` (`opacité 25 %`), dégradé vertical doux + texture de spectre arc-en-ciel horizontal très subtil.

---

## 8. Critères de réussite

1. **Portée musicale lisible et animée** : sur une capture de pulsation (`1840 ms`), les 5 lignes parallèles de la portée circulaire sont clairement discernables et forment des vagues sinusoïdales en relief au-dessus du bassin.
2. **Clé de sol nette dans l'orbe miroir** : sur une capture calme (`2320 ms`), l'orbe central sombre présente un bord Fresnel irisé et renferme une clé de sol blanche parfaitement lisible entourée de petites notes.
3. **Colonne d'élévation puis pilier strié** : à `960 ms`, l'orbe est suspendu en hauteur au bout d'une colonne d'eau entourée d'un ruban liquide ; à `1520 ms`, un faisceau vertical strié bleu glacé traverse l'orbe vers le centre du bassin.
4. **Rythme régulier à 4 pulsations (`~1,0 s`)** : 4 éclats d'écume cyan (`#2B7CF7` / `#FFFFFF`) se succèdent à intervalle régulier d'environ `1000 ms`, séparés chacun par un retour au calme miroir sombre.
5. **Contraste subtil sans surexposition** : la scène garde une exposition stable (aucun flash blanc plein écran) avec le discret rai prismatique vertical visible sur le bord arrière du bassin.

---

## 9. Incertitudes

- **Rendu exact des reflets environnementaux (MatCap vs Planar Reflection)** : la vidéo ne permet pas de savoir si les reflets blancs brillants sur l'eau sombre viennent d'un simple `MatCap` stylisé (le plus probable et le moins coûteux en jeu) ou d'une cubemap de scène dédiée.
- **Durée exacte du pilier de plongée (`1520 ms`)** : il n'est pleinement visible que sur `1–2` frames à `25 fps` (`40–80 ms`) ; sa courbe d'apparition/disparition en `60 fps` est estimée.
- **Audio synchronisé** : l'effet évoque clairement des battements musicaux à `~60 BPM` (`1,0 s/beat`), mais l'analyse porte uniquement sur l'image (pas d'analyse audio).
