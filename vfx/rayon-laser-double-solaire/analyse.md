# Analyse VFX — Rayon laser double (bleu puis supernova solaire)

## 1. Source

- **Lien** : `https://vm.tiktok.com/ZN8X4gHfr/` (URL résolue : `https://www.tiktok.com/@motionshape/video/7316695978197732614`)
- **Passage analysé** : `00:00.20` à `00:07.08` `[mesuré]` (frames 5 à 177 sur 855 au total ; les 5 premières frames `00:00.00–00:00.16` sont un flash de montage TikTok hors effet).
  - **Origine temporelle de la fiche (`0 ms`)** : `00:00.64` de la vidéo (frame 16), premier instant où un pixel VFX apparaît sur le personnage. La posture de préparation du personnage précède de `-440 ms` à `-40 ms` (`00:00.20–00:00.60`) `[mesuré]`.
  - **Durée active du VFX** : `6040 ms` (de `0 ms` à `6040 ms`, soit `00:00.64` à `00:06.68`) `[mesuré]`.
- **Résolution source** : `1110 × 576 px` (`H = 576 px`, `W = 1110 px`) `[mesuré]`.
- **Cadence d'origine** : `25 images/s` (`40 ms` par image) `[mesuré]`.
- **Cadence d'extraction** : `25 images/s` (cadence native intégrale, 174 images inspectées ; supérieure au minimum requis de `15 images/s`) `[mesuré]`.
- **Repère d'échelle (personnage = `180 cm`)** :
  - Avant dézoom (`-440 ms` à `1200 ms`) : `H_perso = 73 px` (`12,7 % H`) `[mesuré]` → `1 px ≈ 2,47 cm` `[estimé]`.
  - Phase rayon bleu (`1240–2600 ms`) : `H_perso ≈ 64 px` `[estimé]` → `1 px ≈ 2,81 cm` `[estimé]`.
  - Après dézoom/recul (`3480 ms` à `6040 ms`) : `H_perso = 56 px` (`53–59 px`, `9,7 % H`) `[mesuré]` → `1 px ≈ 3,21 cm` `[estimé]`.
  - **Cotes clés converties en `cm`** `[estimé]` : orbe de charge cœur `140 cm` / anneau `195 cm` / sphère externe `515 cm` ; rayon bleu longueur `2070 cm`, diamètre solide `340 cm` (tube interne `225 cm`, cœur `80 cm`, pétales bouche `560 cm`, pointe `420 cm`) ; sphère transition `520 cm` / halo irisé `970 cm` / croix `920–1470 cm` ; *impact frame* `> 1800 cm` ; méga rayon solaire longueur `3040 cm`, diamètre solide `540–580 cm` (gaine `385 cm`, cœur `115–155 cm`, veine sombre `13–32 cm`, pétales bouche `835 cm`, pointe `610 cm`) ; tranchée magma `2390 × 480 cm` ; anneau de recul rayon `290 → 1280 cm`.
  - Axe de tir à l'écran : de bas-gauche vers haut-droite, incliné à `+23° à +25°` au-dessus de l'horizontale `[mesuré]`.
- **Images de référence** (`reference/`) : `0000ms.png`, `0520ms.png`, `1240ms.png`, `1840ms.png`, `2760ms.png`, `3120ms.png`, `3520ms.png`, `3800ms.png`, `4160ms.png`, `4920ms.png`, `5240ms.png`, `5640ms.png`.

---

## 2. Résumé

Compétence ultime de faisceau énergétique en deux actes continus : le personnage charge une sphère cyan avant de projeter un rayon plasma bleu turbulent, puis concentre une étoile solaire chromatique suivie d'un bref temps mort qui détone en une onde de choc stylisée encre noire/blanc et un méga rayon solaire-cosmique pulsant qui calcine le sol.  
- **Rôle en jeu** : compétence ultime / canalisation linéaire à zone d'effet rectangulaire (style ARPG / action-RPG vue isométrique trois-quarts), combinant phase de pression initiale (rayon bleu), télégraphe de surcharge (étoile + pause) et explosion finale de dégâts massifs (méga rayon + zone de brûlure persistante).
- **Style** : anime stylisé haut contraste sur moteur temps réel (rendu de type *Genshin Impact* / *Honkai* / *Wuthering Waves* sous Unreal Engine), mêlant volumes plasma Fresnel doux, *impact frame* graphique à l'encre noire, dispersion chromatique irisée et veines sombres de contraste dans le faisceau.

---

## 3. Chronologie

| Phase | Début (ms) | Fin (ms) | Durée (ms) | Ce qui se passe |
| --- | ---: | ---: | ---: | --- |
| Pré-animation personnage | `-440` | `-40` | `400` `[mesuré]` | Le personnage pivote, saute légèrement et lève l'arme vers le haut-droite. Aucun VFX actif. |
| **1. Anticipation — Ignition & charge bleue** | `0` | `1200` | `1200` `[mesuré]` | Un flash cyan (`0 ms`) allume une sphère d'énergie concentrique stabilisée vers `200–1080 ms` (diamètre externe `2,9× H_perso`), puis un léger resserrement d'amorçage (`1120–1200 ms`) avant le tir. |
| **2. Impact — Tir du rayon bleu** | `1240` | `1400` | `160` `[mesuré]` | Projection quasi instantanée (en `≤ 40 ms` `[mesuré]`) d'un rayon bleu sur toute sa portée (`10,2× H_perso`), accompagnée d'une distorsion/réfraction plein écran ondulant la grille au sol, d'un pic de luminance globale (`+50,4 / 255` `[mesuré]`) et de pétales d'énergie rabattus vers l'arrière. |
| **3. Maintien — Rayon plasma bleu** | `1400` | `2600` | `1200` `[mesuré]` | Faisceau cylindrique stable (diamètre solide `1,9× H_perso`) avec noyau blanc-cyan turbulent, pointe étoilée crépitante, arcs électriques latéraux et nuages de poussière bleu-gris soufflés vers l'arrière. |
| **4. Transition — Extinction bleue & étoile solaire** | `2600` | `3360` | `760` `[mesuré]` | Le rayon bleu s'affine en aiguille et disparaît à `2960 ms` `[mesuré]`. Simultanément (`2600 ms`), une sphère dorée, un double croissant irisé arc-en-ciel et une croix stellaire 4 branches (`53,3 % H` en vertical `[mesuré]`) s'épanouissent à la bouche, puis basculent du doré vers le blanc-bleu froid à `3120 ms` avant de se contracter. |
| **5. Temps mort d'anticipation (silence visuel)** | `3400` | `3480` | `80–120` `[mesuré]` | Contraction quasi totale de l'étoile en un point lumineux (`< 0,3× H_perso`) pendant 3 images ; calme maximal juste avant la détonation. |
| **6. Impact — *Impact frame* encre & détonation** | `3520` | `3680` | `160` `[mesuré]` | Explosion radiale de pétales d'encre noire (`#0A0000`) sur flash crème/glace (`+112,3 / 255` de luminance globale à `3600 ms` `[mesuré]`) + réfraction plein écran + surgissement immédiat du méga rayon solaire sur toute la largeur de l'écran (`16,9× H_perso`). |
| **7. Maintien — Pic cosmique & rayon pulsant** | `3720` | `4880` | `1160` `[mesuré]` | De `3720 à 3920 ms`, un voile nébuleux lavande/doré et des étincelles prismatiques envahissent 100 % de l'écran tandis que des éclats sombres volent à l'arrière. De `3960 à 4880 ms`, le méga rayon (diamètre solide `3,0× H_perso`) pulse entre orange-feu et surtensions bleu-violet (`4120–4160 ms` et `4680–4760 ms`), parcouru d'une veine sombre centrale et d'éclairs bleus inférieurs. |
| **8. Fin de tir — Anneau de recul & coupure** | `4920` | `5160` | `240` `[mesuré]` | Un fin arc circulaire doré balaie l'arrière du personnage (`4920–5120 ms`), le faisceau se rétrécit en lance ambre concentrée (`4920–5120 ms`) et s'éteint brusquement à `5160 ms`, révélant la tranchée de magma incandescente au sol. |
| **9. Dissipation — Éclair résiduel & refroidissement magma** | `5160` | `6040` | `880` `[mesuré]` | Un dernier éclair fourchu blanc-bleu claque le long de la tranchée (`5240–5320 ms`, 3 images `[mesuré]`), puis les fissures de lave refroidissent de l'orange vif au rouge sombre (`5360–5760 ms`) et les plaques de suie s'effacent par érosion jusqu'à opacité `0 %` à `6040 ms` `[mesuré]`. |

---

## 4. Couches (de l'arrière vers l'avant)

### Couche 1 — Décal de sol calciné et fissures de magma
- **Type** : decal projeté au sol (ou série de meshes plans collés au sol) avec shader d'érosion/émissif.
- **Forme, texture, blend mode** : 4 à 5 motifs circulaires/irréguliers qui se chevauchent en ligne le long de l'axe du rayon, formant une bande de longueur `743 px` (`129 % H`, `13,3× H_perso` `[mesuré]`) sur largeur `149 px` (`25,8 % H`, `2,7× H_perso` `[mesuré]`). Texture de suie/cratère sombre (alpha érodé sur les bords) couplée à un masque de fissures de lave en réseau cellulaire/Voronoï. Blend mode : `Translucent` (ou `Deferred Decal` DBuffer Translucent Color/Emissive) `[estimé]`.
- **Nombre d'éléments, durée de vie, taille début/fin** : `5` segments modulaires alignés `[mesuré]` ; durée de vie visible `1120 ms` (`4920–6040 ms` `[mesuré]`, apparition masquée sous le rayon dès `~4600 ms` `[supposé]`) ; taille fixe (`100 % → 100 %` avec rétraction apparente par érosion alpha).
- **Vitesse, direction, gravité, rotation** : statique au sol (`0 px/s`), orienté à `+22,2°` `[mesuré]`, gravité `0`, rotation aléatoire par segment `[estimé]`.
- **Couleurs hex et opacité au fil du temps** :
  - Suie : `#180E0C` à `#2F2219` `[mesuré]`, opacité `0 %` (`< 4800 ms`) → `85 %` (`5160–5640 ms`) `[estimé]` → `0 %` (`6040 ms`) `[mesuré]`.
  - Fissures magma : `#FFCC93` (cœur chaud) et `#F05E25` (bord incandescent) à `5360 ms` `[mesuré]` → `#ECAB68` / `#DE6536` / `#9D3E20` à `5640 ms` `[mesuré]` → `#220906` (éteint) à `5840 ms` `[mesuré]`.
- **Début / fin et courbe** : `4920 ms` (début révélation) à `6040 ms` `[mesuré]` ; refroidissement émissif en `ease-out` (`5360–5840 ms`), disparition de la suie en `linéaire` / `smoothstep` (`5640–6040 ms`) `[estimé]`.

### Couche 2 — Éclairage dynamique projeté sur le sol
- **Type** : lumière (PointLight à la bouche + RectLight/chaîne de PointLights le long du faisceau).
- **Forme, texture, blend mode** : halo diffus circulaire au sol sous la charge (`rayon ~3,0× H_perso` `[estimé]`) puis bande lumineuse allongée sous chaque rayon (`largeur ~4,5× H_perso` `[estimé]`).
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` lumière de bouche (`0–5200 ms`) + `1` lumière allongée de faisceau (`1240–2920 ms` puis `3520–5160 ms`) `[supposé]`.
- **Vitesse, direction, gravité, rotation** : ancrée au personnage / à l'axe du rayon (`0` gravité).
- **Couleurs hex et opacité (intensité relative)** :
  - `0–1200 ms` : bleu cyan `#7DB4F3` `[mesuré]`, intensité douce (`delta luminance globale +12,4 / 255` `[mesuré]`).
  - `1240–2600 ms` : bleu électrique `#6AA2F1` `[mesuré]`, forte intensité (`delta +49 / 255` `[mesuré]`).
  - `2600–3480 ms` : doré chaud `#F6E0B6` → blanc-bleu `#EEF5FF` `[mesuré]`, intensité moyenne (`delta +12 à +24 / 255` `[mesuré]`).
  - `3520–4960 ms` : flash blanc-doré `#FEF7A7` (`delta +112,3 / 255` `[mesuré]`), puis orange-pêche `#F8D8A1` alternant avec teinte violacée `#9076C3` `[mesuré]`.
- **Début / fin et courbe** : `0–5200 ms` `[mesuré]` ; pics instantanés (`step` en `≤ 40 ms`) aux tirs (`1240 ms`, `3520 ms`), décroissances en `ease-out` `[mesuré]`.

### Couche 3 — Voile cosmique étoilé (pic supernova)
- **Type** : shader / overlay plein écran (Post-Process ou grand plan caméra additif) + particules d'étoiles fines.
- **Forme, texture, blend mode** : brume nébuleuse bi-ton (lavande-bleu `#AFA6CD` en bas/droite, halo doré `#BA9A88` en haut/gauche `[mesuré]`) parsemée de `150–250` micro-points lumineux blancs/dorés (`2–4 px` `[estimé]`). Blend mode : `Additive` / `Screen` `[estimé]`.
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` voile plein écran (`100 % W × 100 % H` `[mesuré]`) + `~200` micro-étoiles `[estimé]`, durée de vie `320 ms` (`3640–3960 ms` `[mesuré]`).
- **Vitesse, direction, gravité, rotation** : dérive radiale lente vers l'extérieur (`~80–150 px/s` `[estimé]`), gravité `0`.
- **Couleurs hex et opacité au fil du temps** : `#AFA6CD` (lavande) et `#BA9A88` (or brumeux) `[mesuré]` ; opacité `0 %` (`3600 ms`) → `65–75 %` (`3720–3800 ms`, voir `3800ms.png`) `[estimé]` → `0 %` (`3960 ms`) `[mesuré]`.
- **Début / fin et courbe** : `3640 ms` à `3960 ms` `[mesuré]` ; montée rapide (`ease-out` sur `80 ms`), fondu progressif (`ease-in-out` sur `160 ms`) `[estimé]`.

### Couche 4 — Fumées et nuages de poussière soufflés au sol
- **Type** : particules (sprites billboard / flipbook de fumée douce).
- **Forme, texture, blend mode** : volutes de fumée nuageuse à bords doux (texture de bruit Perlin/nuage basse fréquence, sub-UV animé `[supposé]`). Blend mode : `Translucent` (alpha blend) légèrement éclairé par le faisceau `[estimé]`.
- **Nombre d'éléments, durée de vie, taille début/fin** :
  - Phase 1 (bleu) : `20–35` sprites simultanés `[estimé]`, durée de vie `600–900 ms` `[estimé]`, taille `0,8× H_perso → 3,5× H_perso` (`10 % H → 44 % H` `[estimé]`).
  - Phase 2 (solaire) : `30–50` sprites simultanés `[estimé]`, durée de vie `700–1100 ms` `[estimé]`, taille `1,2× H_perso → 4,5× H_perso` (`12 % H → 45 % H` `[estimé]`).
- **Vitesse, direction, gravité, rotation** : soufflés latéralement depuis l'axe du rayon et projetés vers l'arrière derrière le personnage (direction `-205°` et perpendiculaire `±90°` au rayon), vitesse initiale `300–500 px/s` freinée par forte traînée aérodynamique (`drag`) `[estimé]`, gravité `0`, rotation lente `±15–30°/s` `[estimé]`.
- **Couleurs hex et opacité au fil du temps** :
  - Phase 1 : gris-bleu éclairé `#A6B8E2` près de la bouche, `#656877` en périphérie `[mesuré]`, opacité `0 % → 45 % → 0 %` `[estimé]`.
  - Phase 2 : brun-ocre chaud `#9A744F` / `#5A4D45` `[mesuré]`, opacité `0 % → 55 % → 0 %` `[estimé]`.
- **Début / fin et courbe** : Phase 1 `1280–3000 ms`, Phase 2 `3680–5440 ms` `[mesuré]` ; expansion `ease-out`, opacité en cloche asymétrique (`20 %` montée / `80 %` décroissance) `[estimé]`.

### Couche 5 — Orbe et anneaux de charge initiale (Phase 1)
- **Type** : combinaison mesh (sphère Fresnel), sprites (anneau net + flash central) et particules (filets d'aspiration).
- **Forme, texture, blend mode** :
  - Cœur sphérique blanc-cyan (`57 px` = `9,9 % H` = `0,78× H_perso` `[mesuré]`), `Additive`.
  - Anneau cyan net cerclant le cœur (`~80 px` = `1,1× H_perso` `[mesuré]`), `Additive`.
  - Sphère externe translucide Fresnel (`209 px` = `36,3 % H` = `2,86× H_perso` `[mesuré]`), `Additive` / `Translucent`.
  - 6–10 filets courbes courts tourbillonnant vers le centre `[estimé]`, `Additive`.
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` cœur + `1` anneau + `1` sphère externe + `~8` filets en boucle ; taille sphère externe `0,4× H_perso` (`0 ms`) → `2,9× H_perso` (`200–1080 ms`) → contraction à `2,1× H_perso` (`1160–1200 ms`) `[mesuré]`.
- **Vitesse, direction, gravité, rotation** : centré sur la bouche de l'arme, rotation des filets `~180–240°/s` `[estimé]`, gravité `0`.
- **Couleurs hex et opacité au fil du temps** : cœur `#F7FEFC` / `#FFFFFF`, anneau `#B8F4FD`, sphère externe `#AAE0F2` / `#7DB4F3` `[mesuré]`. Opacité sphère externe `0 % → 45 % → 60 %` (resserrement) → `0 %` à `1240 ms` `[estimé]`.
- **Début / fin et courbe** : `0 ms` à `1200 ms` `[mesuré]` ; croissance `ease-out` (`0–200 ms`), palier pulsant légèrement (`±5 %` `[estimé]`), contraction `ease-in` (`1080–1200 ms`) `[mesuré]`.

### Couche 6 — Distorsion / Réfraction plein écran (onde de choc)
- **Type** : distorsion (mesh d'onde sphérique/plan caméra ou shader `Translucent` avec `Refraction` pilotée par normal map ondulée).
- **Forme, texture, blend mode** : champ d'ondulations sinusoïdales/turbulentes visibles sur toute la grille du sol (voir `1240ms.png` et `3520ms.png`). Texture de normal map de vagues concentriques + bruit haute fréquence qui déplace les UV d'écran de `±6 à ±14 px` `[mesuré sur déformation des lignes de grille à 1240 ms]`. Blend mode : `Translucent` (Opacity `0`, Refraction active).
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` onde plein écran par lancement (`100 % W × 100 % H` `[mesuré]`), durée `120–160 ms` par tir `[mesuré]`.
- **Vitesse, direction, gravité, rotation** : propagation radiale depuis la bouche à `~2500–3500 px/s` `[estimé]`, gravité `0`.
- **Couleurs hex et opacité au fil du temps** : incolore (pure réfraction, IOR estimé `1,03–1,06` `[supposé]`), intensité maximale à l'instant `T+0 ms` du tir puis décroissance à `0` en `160 ms`.
- **Début / fin et courbe** : Tir 1 : `1240–1400 ms` ; Tir 2 : `3520–3680 ms` `[mesuré]` ; courbe `ease-out` exponentielle `[estimé]`.

### Couche 7 — Rayon plasma bleu (Phase 1)
- **Type** : ensemble multi-couches : `2` meshes cylindriques emboîtés (enveloppe externe + tube interne), `1` mesh/cône de pétales de bouche, `2–3` rubans d'éclairs hélicoïdaux, `1` sprite/mesh d'étoile en bout de faisceau.
- **Forme, texture, blend mode** :
  - **Enveloppe externe** : cylindre à bords arrondis à la bouche, shader Fresnel foncé sur les bords avec bruit plasma qui défile (`UV panning` rapide le long de l'axe), diamètre solide `120 px` (`20,8 % H`, `1,9× H_perso` `[mesuré à 1840 ms]`), longueur `745 px` (`129 % H`, `~11,5× H_perso` `[mesuré]`). Blend mode : `Translucent` (ou `AlphaComposite` pour préserver le bleu profond en bordure) `[estimé]`.
  - **Tube interne turbulent** : cylindre concentrique diamètre `80 px` (`13,9 % H` `[mesuré]`) avec texture de plasma filandreux défilant à haute vitesse, `Additive`.
  - **Cœur incandescent** : cylindre/ruban central diamètre `28 px` (`4,9 % H` `[mesuré]`), `Additive` sur-exposé (`HDR > 3,0` `[supposé]`).
  - **Pétales de bouche** : 4 à 6 corolles courbées vers l'arrière autour du point de tir (envergure `~200 px` = `35 % H` `[mesuré]`), `Additive`.
  - **Pointe étoilée d'impact** : 10–12 pics radiaux crépitants au bout du faisceau (`diamètre ~150 px` = `26 % H` `[mesuré à 1840 ms]`), `Additive`.
  - **Arcs électriques secondaires** : 1 à 2 rubans ondulants serpentant à la surface ou détachés sur le flanc inférieur (voir `1240ms.png`), épaisseur `8–16 px` `[mesuré]`, `Additive`.
- **Nombre d'éléments, durée de vie, taille début/fin** : faisceau continu de `1240 à 2960 ms` (`1720 ms` `[mesuré]`). Largeur : `0 → 120 px` en `≤ 40 ms` (`1240 ms`), maintien `110–125 px` (`1240–2560 ms`), rétrécissement continu `120 px → 6 px → 0 px` (`2600–2960 ms`) `[mesuré]`.
- **Vitesse, direction, gravité, rotation** : orienté à `+25,1°` `[mesuré]`, défilement UV interne vers la pointe estimé à `3,0–5,0 longueurs/s` `[estimé]`, gravité `0`, légère torsion hélicoïdale des textures autour de l'axe `[estimé]`.
- **Couleurs hex et opacité au fil du temps** (mesurés en coupe transversale à `1840 ms`) :
  - Bordure Fresnel externe : `#456EB7` à `#6AA2F1` `[mesuré]`, opacité `75–90 %` `[estimé]`.
  - Enveloppe cyan intermédiaire : `#7BD7FD` → `#91E6FF` → `#C7FBFF` `[mesuré]`.
  - Cœur et bouche : `#DCF9FA` → `#F2FCFF` / `#FDFEFE` `[mesuré]`.
  - Décroissance opacité de `100 %` à `0 %` entre `2600 ms` et `2960 ms` `[mesuré]`.
- **Début / fin et courbe** : `1240–2960 ms` `[mesuré]` ; apparition quasi instantanée (`step` / `ease-out` `≤ 40 ms`), extinction en `ease-in` (`2600–2960 ms`) `[mesuré]`.

### Couche 8 — Transition étoile solaire 4 branches & halo chromatique irisé
- **Type** : mesh sphère Fresnel + sprites de flare anamorphique et de dispersion chromatique.
- **Forme, texture, blend mode** :
  - **Sphère dorée centrale** : bulle translucide à bord Fresnel brillant, diamètre `173 px` (`30,0 % H`, `2,9× H_perso` `[mesuré à 2760 ms]`), `Additive`.
  - **Double croissant irisé (dispersion chromatique)** : anneau/lens-flare latéral scindé en deux arcs gauche/droite (envergure externe `324 px` = `56,2 % H`, `5,4× H_perso` `[mesuré à 2760 ms]`) décomposant le spectre cyan-vert-jaune-orange-rouge du bord externe vers l'intérieur, `Additive`.
  - **Étoile anamorphique 4 branches** : croix fine ultra-nette (verticale `307–490 px` soit `53–85 % H`, horizontale `469 px` soit `42 % W` `[mesuré à 2760–3120 ms]`), `Additive`.
- **Nombre d'éléments, durée de vie, taille début/fin** : `3` éléments superposés à la bouche ; sphère + halo arc-en-ciel vivent `400 ms` (`2600–3000 ms` `[mesuré]`), croix stellaire vit `880 ms` (`2600–3480 ms` `[mesuré]`). Taille croix : `0 % → 100 %` (`2600–2840 ms`) → contraction `100 % → 5 %` (`3120–3440 ms`) `[mesuré]`.
- **Vitesse, direction, gravité, rotation** : fixe sur la bouche, gravité `0`, rotation `0°` (branches strictement horizontale/verticale en screen-space `[mesuré]`).
- **Couleurs hex et opacité au fil du temps** :
  - `2600–3040 ms` : cœur `#FFFEFE`, sphère `#F6E0B6`, arc irisé `#BDD4C2` / `#A1C9F9` (bord) → `#FADC99` / `#FFC281` (interne) `[mesuré]`.
  - `3080–3480 ms` : bascule de teinte du cœur vers blanc-bleu froid `#FFFFFF` / `#F9FBFD` (reflet lavande/bleu clair) tout en gardant des pointes or pâle `#F6E0B6` `[mesuré à 3120 ms]`.
- **Début / fin et courbe** : `2600–3480 ms` `[mesuré]` ; apparition `ease-out`, contraction finale en `ease-in` rapide vers le point de silence (`3400–3480 ms`) `[mesuré]`.

### Couche 9 — Onde de choc *Impact Frame* encre noire / flash blanc
- **Type** : mesh hémisphérique / couronne radiale déformée + sprite radial plein écran (shader Unlit à seuil dur / *posterize* + texture de coups de pinceau radiaux).
- **Forme, texture, blend mode** : corolle explosive de 8 à 12 gros pétales irréguliers à silhouette de pinceau calligraphique noir opaque (`#0A0000` `[mesuré]`) projetés radialement autour d'un centre aveuglant blanc-crème (`#FFFFFF` / `#FEF7A7` `[mesuré]`) puis dôme bleu-glace (`#EADFFE` à `3560 ms` `[mesuré]`), couvrant `> 90 % H` (`> 10× H_perso` `[mesuré]`). Blend mode : `Masked` / `Translucent` (opacité élevée pour l'encre noire, car l'additif ne peut pas dessiner du noir !) couplé à une couche `Additive` pour le halo blanc-doré `[estimé]`.
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` couronne d'encre radiale + `1` dôme flash ; durée de vie `160 ms` (`3520–3680 ms`, 4 à 5 images `[mesuré]`). Taille : `85 % H` (`3520 ms`) → `> 130 % H` (sort de l'écran à `3640–3680 ms`) `[mesuré]`.
- **Vitesse, direction, gravité, rotation** : expansion radiale explosive (`~1800–2400 px/s` `[estimé]`) centrée sur la bouche, gravité `0`, légère déformation/érosion radiale par UV panning.
- **Couleurs hex et opacité au fil du temps** :
  - `3520 ms` : encre `#0A0000` (opacité `~95 %` `[estimé]`) sur flash `#FFFFFF` / `#FEF7A7` `[mesuré]`.
  - `3560 ms` : le centre bascule en dôme lavande-glace `#EADFFE` cerné d'or `#FEF7A7` avec l'anneau noir qui se fragmente en éclats `[mesuré]`.
  - `3640–3680 ms` : l'encre noire se dissout par érosion (`alpha → 0 %`).
- **Début / fin et courbe** : `3520–3680 ms` `[mesuré]` ; expansion `ease-out` très nerveuse (80 % de la taille atteinte dès la première frame `3520 ms`) `[mesuré]`.

### Couche 10 — Méga rayon solaire / cosmique (Phase 2)
- **Type** : ensemble multi-couches : `3` meshes cylindriques/coniques emboîtés (enveloppe Fresnel chromatique + gaine de flammes turbulentes + noyau incandescent), `1` couche de veine sombre (shader *AlphaComposite* / *Translucent* noir-brun), `1` couronne de pétales de bouche + flare anamorphique horizontal, `1` étoile d'impact géante au sommet droit, `1–2` rubans d'éclairs bleu-blanc.
- **Forme, texture, blend mode** :
  - **Enveloppe externe Fresnel** : cylindre massif longueur `948 px` (`165 % H`, `16,9× H_perso` `[mesuré]`, atteint le bord haut-droite de l'écran) et diamètre solide `180 px` (`31,3 % H`, `3,0× H_perso` `[mesuré à 4160 ms]`, soit `1,5×` le diamètre du rayon bleu). Dégradé Fresnel dynamique qui oscille entre bordure bleu-violet `#6B74DB` / `#8F9EE6` et bordure feu-corail `#F7A78C` / `#DC7D6F` `[mesuré]`. Blend mode : `Translucent` / `Additive`.
  - **Gaine plasma intermédiaire** : diamètre `120 px` (`20,8 % H`, `2,0× H_perso` `[mesuré]`), flammes étirées rose-pêche `#EFB5C3` / `#FCD2D3` ou ambre-or `#FBB360` / `#F8D8A1` `[mesuré]`, `Additive`.
  - **Veine d'encre sombre centrale** : ruban/texture sinueuse sombre (`#703120` à `#533518` `[mesuré]`, épaisseur `4–10 px` `[mesuré]`) qui serpente sur la longueur du faisceau (`4080–4960 ms`), rendue en `Translucent` (alpha blend) pour trancher nettement sur le cœur blanc.
  - **Cœur incandescent** : diamètre `36–48 px` (`6,3–8,3 % H` `[mesuré]`), blanc-crème `#FDFBF7` / `#FFFFFF` `[mesuré]`, `Additive` HDR élevé.
  - **Pétales de bouche & flare horizontal** : corolle flamboyante (`~260 px` = `45 % H` `[mesuré]`) + trait anamorphique horizontal traversant la gauche de l'écran (`~350 px` `[mesuré]`, teinte `#FFC89E` → `#FFFFFF`), `Additive`.
  - **Pointe solaire (extrémité haut-droite)** : explosion stellaire à 12–16 rayons pointus (`diamètre ~190 px` = `33 % H` `[mesuré]`, `#FDFDFA` cœur / `#FBB360` pointes `[mesuré]`), `Additive`.
  - **Éclairs secondaires** : arcs bleu-blanc (`#F2E1FF` / `#6976DC` `[mesuré]`) surgissant par intermittence le long du bord inférieur (`4320–4400 ms`, `4720–4760 ms`, `4920 ms`), `Additive`.
- **Nombre d'éléments, durée de vie, taille début/fin** : faisceau actif `1640 ms` (`3520–5160 ms` `[mesuré]`). Diamètre solide : `~190 px` (`3520–3880 ms`) → `180 px` pulsant de `±12 %` (`3960–4880 ms`) → rétrécissement `180 px → 80 px` (`4920 ms`) → `15 px` (`5120 ms`) → `0 px` (`5160 ms`) `[mesuré]`.
- **Vitesse, direction, gravité, rotation** : axe `+22,5° à +23,3°` `[mesuré]`, défilement UV plasma très rapide (`4–6 longueurs/s` `[estimé]`), gravité `0`.
- **Couleurs hex et opacité au fil du temps** :
  - `3520–3920 ms` : dominance blanc-pêche-or (`#FFFFFC`, `#FDD3B1`, `#EB998F`, `#DC7D6F`) `[mesuré]`.
  - `3960–4880 ms` : **oscillation chromatique** (2 surtensions bleu-violet à `4120–4160 ms` et `4680–4760 ms` : `#6B74DB` / `#B387D4` / `#F2E1FF` ; phases intermédiaires feu/ambre : `#FBB360` / `#FFC89E` / `#703120`) `[mesuré]`.
  - `4920–5160 ms` : virage pur ambre-orange (`#FBB360` / `#F8D8A1` / `#533518`) puis extinction brusque (`100 % → 0 %` sur `80 ms`) `[mesuré]`.
- **Début / fin et courbe** : `3520–5160 ms` `[mesuré]` ; apparition instantanée (`step` à `3520 ms`), maintien pulsé sinusoïdal/aléatoire (`~1,8 Hz` `[estimé]`), fermeture `ease-in` (`4920–5160 ms`) `[mesuré]`.

### Couche 11 — Débris sombres, étincelles prismatiques et anneau de recul doré
- **Type** : particules (sprites/meshes 3D) + ruban/mesh d'onde circulaire arrière.
- **Forme, texture, blend mode** :
  - **Éclats sombres (roche/encre)** : `8–15` petits fragments anguleux sombres (`6–14 px` = `0,1–0,25× H_perso` `[mesuré sur 3800ms.png]`), `Opaque` / `Masked`, `#221C20` `[estimé]`, projetés vers l'arrière-gauche (`3680–4000 ms`).
  - **Étincelles prismatiques / bokeh chromatique** : `25–45` petits losanges/quads (`8–18 px` `[mesuré sur 3800ms.png et 4160ms.png]`) présentant une frange arc-en-ciel (aberration chromatique R/G/B décalée dans la texture du sprite), `Additive`.
  - **Anneau de recul doré arrière** : `1–2` fins arcs circulaires concentriques (`épaisseur 4–8 px`, rayon s'étendant de `1,5× H_perso` à `> 6× H_perso` vers l'arrière-gauche du personnage, voir `4920ms.png`), couleur `#DFCDC3` / `#FFF2D6` `[mesuré]`, `Additive`.
- **Nombre d'éléments, durée de vie, taille début/fin** : éclats `~12` (vie `300–500 ms`), étincelles prismatiques `~35` (vie `400–800 ms`, taille `100 % → 30 %`), anneau arrière `2` arcs (vie `200 ms`, `4920–5120 ms` `[mesuré]`, rayon `90 px → 400 px` `[estimé]`).
- **Vitesse, direction, gravité, rotation** : éclats et étincelles soufflés radialement / vers l'arrière (`400–900 px/s` `[estimé]`), gravité faible ou nulle (`0` à `200 cm/s²` `[supposé]`), rotation rapide des éclats (`180–360°/s` `[supposé]`) ; anneau arrière en expansion radiale `~1500 px/s` `[estimé]`.
- **Couleurs hex et opacité au fil du temps** : étincelles irisées blanc-or-cyan-magenta (`#FFFFFF` centre, franges RGB), opacité `100 % → 0 %` en `ease-out` ; anneau arrière `#DFCDC3` / `#FFFFFF`, opacité `85 % → 0 %` `[estimé]`.
- **Début / fin et courbe** : éclats/étincelles `3600–4880 ms`, anneau de recul `4920–5120 ms` `[mesuré]`.

### Couche 12 — Éclair résiduel post-coupure
- **Type** : traînée / ruban électrique (Niagara Ribbon / Beam avec displacement bruité).
- **Forme, texture, blend mode** : un arc électrique principal fourchu courant sur toute la longueur de la tranchée de magma (`~740 px` `[mesuré sur 5240ms.png]`), épaisseur centrale `8–14 px` avec halo `25–35 px` `[mesuré]`, accompagné d'une fine ligne rémanente rouge-orange (`5160–5240 ms`). Blend mode : `Additive`.
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` éclair principal + `1–2` petites branches secondaires ; durée de vie `120 ms` (`5240–5320 ms`, 3 images `[mesuré]`).
- **Vitesse, direction, gravité, rotation** : trajet quasi instantané le long de l'axe `+22,5°` `[mesuré]`, profil qui re-génère sa géométrie brisée à chaque image (jitter haute fréquence), gravité `0`.
- **Couleurs hex et opacité au fil du temps** : cœur `#FFFFFF`, halo bleu-gris `#8D9DC8` `[mesuré]`, ligne résiduelle chaude `#F5AF5E` `[mesuré]`. Opacité `100 %` (`5240 ms`) → `65 %` (`5280 ms`) → `35 %` (`5320 ms`) → `0 %` (`5360 ms`) `[estimé]`.
- **Début / fin et courbe** : `5240–5320 ms` `[mesuré]` ; apparition `step`, disparition en `ease-out` / flicker `[mesuré]`.

---

## 5. Caméra et sensation

- **Mouvement de caméra (dézoom + panoramique)** : entre le début de la charge (`0 ms`) et la fin du méga rayon (`5160 ms`), le personnage passe de `73 px` (`12,7 % H`, position `x=332, y=322`) à `56 px` (`9,7 % H`, position `x=194, y=423`) `[mesuré]`, soit un **dézoom d'environ `1,25× à 1,30×`** accompagné d'un panoramique vers le haut-droite (et un léger recul du personnage) afin de cadrer l'intégralité du méga rayon (`948 px`).
- **Tremblement de caméra (*Camera Shake*)** :
  - **Tir bleu (`1240–1440 ms`)** : secousse courte de forte fréquence lors du déclenchement (décalage apparent combiné à la réfraction sur la grille, amplitude estimée `±4 à ±8 px`, fréquence `20–25 Hz` `[estimé]`), puis micro-vibration continue durant le maintien (`±1 à ±2 px` `[estimé]`).
  - **Tir solaire (`3520–3920 ms`)** : impact très violent (`±10 à ±18 px` sur `160 ms` `[estimé]`), suivi d'une vibration soutenue (`±2 à ±4 px` `[estimé]`) sur tout le maintien (`3920–5000 ms`).
- **Flashs globaux (courbe de luminance mesurée sur 0–255, base sol neutre = `82,1`)** :
  - Tir bleu (`1240 ms`) : pic à `132,5` (`+50,4`) `[mesuré]`, maintien autour de `130`.
  - Temps mort pré-supernova (`3400–3480 ms`) : retombée nette à `94–95` (`+12`) `[mesuré]` pour maximiser le contraste.
  - **Détonation supernova (`3520–3680 ms`)** : bond massif à `154,7` (`+72,6`) à `3520 ms`, culminant à `194,5` (`+112,3`) à `3600 ms` `[mesuré]` (quasi surexposition blanc/crème sur 50 % de l'écran).
- **Arrêt sur image (*Hitstop* / *Impact Frame*)** : pas de gel complet de la simulation, mais une **fenêtre d'*impact frame* stylisée de `160 ms` (`3520–3680 ms`)** où le contraste noir pur (`#0A0000`) / blanc pur (`#FFFFFF`) produit un choc perceptif équivalent à un *hitstop* anime.
- **Bloom & aberration chromatique** : bloom HDR prononcé et doux autour de tous les cœurs (seuil bas sur les valeurs émissives `> 1,5` `[supposé]`), plus aberration chromatique ciblée dans les textures/shaders du halo de transition (`2760 ms`), de l'onde d'impact (`3520 ms`) et des étincelles prismatiques (`3800–4160 ms`) `[mesuré]`.

---

## 6. Pourquoi ça marche

1. **Contraste de rythme « silence avant la tempête »** : la contraction de l'étoile dorée en point minuscule pendant `80–120 ms` (`3400–3480 ms`, luminance retombée à `+12`) immédiatement suivie d'un bond à `+112` et de l'onde de choc à `3520 ms` multiplie par 3 la sensation de puissance perçue par rapport à un tir continu sans pause.
2. **Escalade chromatique et géométrique en deux actes** : passer d'un rayon **froid (bleu-cyan, largeur `1,9× H_perso`)** à une transition **irisée or → blanc-bleu**, puis à un méga rayon **chaud-cosmique (orange-violet, largeur `3,0× H_perso`, `+50 %` de diamètre et `+27 %` de longueur)** raconte une montée en surcharge lisible en un clin d'œil.
3. **Utilisation du noir pur dans des effets lumineux** : les pétales d'encre noire (`#0A0000`) à `3520 ms`, la veine sombre (`#703120` / `#533518`) au cœur du méga rayon et la suie noire (`#180E0C`) sous les fissures de magma ancrent les blancs HDR et empêchent l'effet de devenir une simple bouillie blanche additive.
4. **Distorsion de l'environnement et trace persistante** : la réfraction qui ondule la grille au sol dès la frame de tir (`1240 ms`) + les nuages soufflés vers l'arrière + le décal de magma qui refroidit encore `880 ms` après l'extinction donnent un poids physique massif au faisceau dans le monde 3D.
5. **Pulsation chromatique pendant le maintien long** : au lieu d'un cylindre statique sur `1,6 s`, le méga rayon alterne des surtensions violet-électrique et ambre-feu avec des éclairs secondaires détachés, maintenant l'œil captivé jusqu'à la coupure finale et l'éclair résiduel.

---

## 7. Recette (Unreal Engine 5.8 — Niagara, un émetteur par couche)

Système unique `NS_DoubleLaserSolaire` (`Duration = 6,04 s`, échelle `H_perso = 180 cm`, axe tir `+X`, origine bouche à `Z = 110 cm` `[estimé]`). Émetteurs classés par ordre d'importance :

1. **`NE_07_RayonBleu` (Couche 7 — Faisceau plasma bleu, `1,24–2,96 s`)**
   - **Spawn** : `Spawn Burst Instantaneous = 1` à `t = 1,24 s` par sous-émetteur coaxial (`Core`, `MidPlasma`, `OuterFresnel`, `MuzzlePetals`, `TipStar`) + `Spawn Rate = 12/s` (`1,24–2,60 s`) pour `SideArcs`.
   - **Modules** : `Initialize Particle` (`Lifetime = 1,72 s` pour les tubes ; `0,18 s` pour les arcs), `Scale Mesh Size` (cylindre longueur `2070 cm`, diamètres `80 cm` cœur / `225 cm` mid / `340 cm` externe `[estimé]`), `Dynamic Material Parameters` (`PanSpeed = -4,0`, `Erosion`), `Scale Color`, `Curl Noise Force` (`Strength = 120`) sur les arcs latéraux.
   - **Renderer** : `Mesh Renderer` (`SM_BeamCylinder` à capot bouche arrondi ; `SM_MuzzleCorolla` Ø `560 cm`) + `Sprite Renderer` (`TipStar` Ø `420 cm` à `X = 2070 cm`) + `Ribbon Renderer` (`SideArcs`, `Width = 25–45 cm`).
   - **Matériau** : `M_BeamCore` (`Additive`, HDR `×8`, `#F2FCFF`) ; `M_BeamPlasma` (`Additive`, bruit multi-octaves `Panner`, `#7BD7FD → #C7FBFF`) ; `M_BeamFresnel` (`Translucent`/`AlphaComposite`, `Fresnel Exp = 3,0`, `#456EB7 → #6AA2F1`).
   - **Courbes** : `WidthScale(t)` : `1,24 s → 0`, `1,28 s → 1,0` (`step/ease-out`), `2,60 s → 1,0`, `2,96 s → 0` (`ease-in`) ; `Opacity(t)` : `1,0` (`1,28–2,60 s`) → `0` (`2,96 s`).

2. **`NE_10_MegaRayonSolaire` (Couche 10 — Méga faisceau pulsant & veine sombre, `3,52–5,16 s`)**
   - **Spawn** : `Spawn Burst Instantaneous = 1` à `t = 3,52 s` par sous-émetteur (`Core`, `MidFlame`, `OuterChromFresnel`, `DarkInkVein`, `MuzzleFlare`, `TipSolarStar`) + `Spawn Rate = 6/s` (`4,20–4,95 s`) pour `SubLightning`.
   - **Modules** : `Initialize Particle` (`Lifetime = 1,64 s`), `Scale Mesh Size` (longueur `3040 cm`, diamètres `135 cm` cœur / `385 cm` gaine / `560 cm` enveloppe externe `[estimé]`), `Dynamic Material Parameters` (`PanSpeed = -5,5`, `PulseMix`, `VeinWidth = 13–32 cm`), `Scale Color`.
   - **Renderer** : `Mesh Renderer` (`SM_BeamCylinder` ×4 coaxiaux ; `SM_MuzzleCorolla` Ø `835 cm`) + `Sprite Renderer` (`TipSolarStar` Ø `610 cm` à `X = 3040 cm` ; flare horizontal `1120 × 60 cm`) + `Ribbon Renderer` (`SubLightning`, `Width = 35 cm`, `#F2E1FF` / `#6976DC`).
   - **Matériau** : `M_MegaOuter` (`Translucent`, `Fresnel Exp = 2,8`, `Lerp(#DC7D6F, #6B74DB, PulseMix)`), `M_DarkInkVein` (`Translucent`, alpha blend, fissure noire `#533518 → #180E0C`, `UV Distortion`), `M_MegaCore` (`Additive`, HDR `×12`, `#FDFBF7`).
   - **Courbes** : `PulseMix(t)` pics bleu-violet (`1,0`) à `4,14 s` et `4,72 s`, retour ambre (`0,0`) entre-temps et à `4,92 s` ; `WidthScale(t)` : `3,52 s → 1,05`, oscillation `±12 %` (`3,96–4,88 s`), `4,92 s → 0,45`, `5,16 s → 0` (`ease-in`).

3. **`NE_09_ImpactFrameEncre` (Couche 9 — Onde de choc encre noire / flash blanc, `3,52–3,68 s`)**
   - **Spawn** : `Spawn Burst Instantaneous = 1` à `t = 3,52 s` (couronne noire + dôme flash).
   - **Modules** : `Initialize Particle` (`Lifetime = 0,16 s`), `Scale Mesh Size` (`1500 cm → 2400 cm` `[estimé]`), `Dynamic Material Parameters` (`RadialErosion`), `Scale Color`.
   - **Renderer** : `Mesh Renderer` (`SM_ImpactCorona` + `SM_FlashDome` centrés sur la bouche).
   - **Matériau** : `M_InkCorona` (`Masked`/`Translucent`, coups de pinceau radiaux noir pur `#0A0000`, `Opacity = 0,95`, érodés par `RadialErosion`) + `M_FlashDome` (`Additive`, `#FFFFFF / #FEF7A7 → #EADFFE`).
   - **Courbes** : `Scale(t)` `0,80 → 1,35` (`ease-out` très vif) ; `RadialErosion(t)` `0,0 → 1,0` sur `0,16 s` ; `FlashColor` `#FEF7A7` (`3,52 s`) → `#EADFFE` (`3,56 s`) → `0` (`3,68 s`).

4. **`NE_08_TransitionEtoile` (Couche 8 — Sphère dorée, double croissant irisé & croix 4 branches, `2,60–3,48 s`)**
   - **Spawn** : `Spawn Burst Instantaneous = 1` à `t = 2,60 s` (3 sous-émetteurs : `GoldSphere`, `RainbowCrescents`, `AnamorphicCross`).
   - **Modules** : `Initialize Particle` (`Lifetime = 0,40 s` sphère/halo ; `0,88 s` croix), `Scale Mesh/Sprite Size` (sphère Ø `520 cm`, halo Ø `970 cm`, croix `1400 × 920 cm` `[estimé]`), `Scale Color`.
   - **Renderer** : `Mesh Renderer` (`SM_Sphere` Fresnel) + `Sprite Renderer` (`Facing Camera`, croix et halo pré-dispersé RGB).
   - **Matériau** : `M_GoldFresnel` (`Additive`, `#F6E0B6`), `M_ChromaticHalo` (`Additive`, 3 samples texture décalés R/G/B pour l'arc-en-ciel), `M_CrossStar` (`Additive`, HDR `×6`).
   - **Courbes** : `CrossScale(t)` : `2,60 s → 0`, `2,84 s → 1,0` (`ease-out`), `3,12 s → 1,0`, `3,40 s → 0,05` (`ease-in` créant le silence visuel `3,40–3,48 s`) ; `CrossColor(t)` : `#F6E0B6` (`2,60–3,04 s`) → `#EEF5FF` (`3,12–3,48 s`).

5. **`NE_05_OrbeChargeBleue` (Couche 5 — Orbe, anneau & filets d'aspiration, `0,00–1,20 s`)**
   - **Spawn** : `Spawn Burst Instantaneous = 1` à `t = 0,00 s` (`Core`, `Ring`, `OuterSphere`) + `Spawn Rate = 16/s` (`0,00–1,10 s`) pour `InwardStreaks`.
   - **Modules** : `Initialize Particle` (`Lifetime = 1,20 s` orbe ; `0,45 s` filets), `Shape Location` (sphère rayon `260 cm`), `Vortex Force` (`Strength = 400`) + `Point Attraction Force` vers bouche, `Scale Mesh Size` (cœur Ø `140 cm`, anneau Ø `195 cm`, sphère Ø `515 cm` `[estimé]`).
   - **Renderer** : `Mesh Renderer` (`SM_Sphere`) + `Sprite Renderer` (`Ring`, `Streaks` `Velocity Aligned`).
   - **Matériau** : `M_ChargeSphere` (`Translucent`/`Additive`, `Fresnel`, `#AAE0F2` / `#7DB4F3`), `M_ChargeRing` (`Additive`, `#B8F4FD` / `#F7FEFC`).
   - **Courbes** : `SphereScale(t)` : `0,00 s → 0,15`, `0,20 s → 1,0` (`ease-out`), `1,08 s → 1,0`, `1,20 s → 0,72` (`ease-in` d'amorçage).

6. **`NE_01_MagmaDecal` & `NE_12_EclairResiduel` (Couches 1 & 12 — Tranchée calcinée & éclair final, `4,60–6,04 s`)**
   - **Spawn** : `NE_01` : `Spawn Burst = 5` à `t = 4,60 s` alignés tous les `480 cm` le long de `+X` (`X = 250..2170 cm`) ; `NE_12` : `Spawn Burst = 1` à `t = 5,24 s`.
   - **Modules** : `NE_01` : `Initialize Particle` (`Lifetime = 1,44 s`, `Sprite Size = 480 × 480 cm`, rotation Z aléatoire `0–360°`), `Dynamic Material Parameters` (`MagmaHeat`, `SootErosion`) ; `NE_12` : `Beam Emitter Setup` (`Start = 200 cm`, `End = 2580 cm`, `Lifetime = 0,12 s`), `Jitter Position` (`Amplitude = 45 cm`, rafraîchi toutes les `0,04 s`).
   - **Renderer** : `NE_01` : `Decal Renderer` (UE 5.8 Niagara Decal Renderer) ou `Sprite Renderer` (`Custom Facing Z-Up`) ; `NE_12` : `Ribbon Renderer` (`Width = 30–45 cm`).
   - **Matériau** : `M_MagmaScorchDecal` (`Deferred Decal`, `BaseColor = #180E0C`, `Emissive` fissures Voronoï `#FFCC93 → #F05E25 → #9D3E20`, `Opacity` masque suie × `SootErosion`) ; `M_ResidualLightning` (`Additive`, `#FFFFFF` / `#8D9DC8`).
   - **Courbes** : `MagmaHeat(t)` : `1,0` (`5,16 s`) → `0,35` (`5,64 s`) → `0,0` (`5,84 s`, `ease-out`) ; `SootErosion(t)` : `0,0` (`4,92–5,64 s`) → `1,0` (`6,04 s`, `linéaire`).

7. **`NE_06_RefractionOnde` & `NE_03_VoileCosmique` (Couches 6 & 3 — Distorsion & voile étoilé)**
   - **Spawn** : `NE_06` : `Spawn Burst = 1` à `t = 1,24 s` et `t = 3,52 s` ; `NE_03` : `Spawn Burst = 1` (plan caméra) + `Spawn Burst = 200` (micro-étoiles) à `t = 3,64 s`.
   - **Modules** : `NE_06` : `Lifetime = 0,16 s`, `Scale Mesh Size` (`200 → 3500 cm` `[estimé]`), `Dynamic Material Parameters` (`RefractAmt`) ; `NE_03` : `Lifetime = 0,32 s`, `Add Velocity` radiale `250 cm/s`.
   - **Renderer** : `Mesh Renderer` (`SM_DistortionSphere`) + `Sprite Renderer` (voile/étoiles).
   - **Matériau** : `M_HeatRefraction` (`Translucent`, `Opacity = 0`, `Refraction = Lerp(1,0, 1,05, NormalWave * RefractAmt)`) ; `M_CosmicOverlay` (`Additive`, dégradé `#AFA6CD` / `#BA9A88`).
   - **Courbes** : `RefractAmt(t)` `1,0 → 0,0` (`ease-out`, `0,16 s`) ; `CosmicOpacity(t)` `0 → 0,70` (`3,64–3,72 s`) → `0` (`3,96 s`).

8. **`NE_04_FumeesSol`, `NE_11_DebrisEtincelles` & `NE_02_Lumieres` (Couches 4, 11 & 2 — Finitions & éclairage)**
   - **Spawn** : `NE_04` : `Spawn Rate = 30/s` (`1,28–2,60 s` bleu-gris ; `3,68–5,00 s` ocre) ; `NE_11` : `Spawn Burst = 12` (roches noires à `3,60 s`), `Spawn Rate = 40/s` (étincelles prismatiques `3,60–4,80 s`), `Spawn Burst = 2` (anneaux de recul à `4,92 s`) ; `NE_02` : `Spawn Burst = 1` à `t = 0,00 s` (`Lifetime = 5,20 s`).
   - **Modules** : `NE_04` : `Shape Location` (boîte `2000 × 300 cm`), `Add Velocity` arrière/latérale `900–1400 cm/s`, `Drag = 4,0`, `Scale Sprite Size` (`180 → 750 cm` `[estimé]`) ; `NE_11` : `Drag = 2,5`, `Initial Mesh Orientation` + `Rotation Rate = 270°/s` (roches `20–45 cm`), `Scale Mesh Size` anneau (`290 → 1280 cm`, `0,20 s`) ; `NE_02` : `Light Radius = 1200–2500 cm`.
   - **Renderer** : `Sprite Renderer` (fumées flipbook & étincelles RGB décalées) + `Mesh Renderer` (roches `#221C20` & anneaux `#FFF2D6`) + `Light Renderer` (`NE_02` synchronisé sur les pics couleur/intensité, complété d'un `CameraShake` à `1,24 s` et `3,52 s` + dézoom `SpringArm ×1,28`).
   - **Matériau** : `M_GroundSmoke` (`Translucent`, `#A6B8E2` puis `#9A744F`), `M_PrismSpark` (`Additive`, canaux R/G/B décalés), `M_RearArc` (`Additive`, `#DFCDC3` / `#FFF2D6`).
   - **Courbes** : `SmokeAlpha` cloche (`20 %` montée / `80 %` décroissance) ; `LightIntensity(t)` pics à `1,24 s` (`×1,0`), creux à `3,44 s` (`×0,15`), pic maximal à `3,56 s` (`×2,5`), coupure à `5,16 s`.

---

## 8. Critères de réussite

> **Vérification du rendu** : contrôler uniquement les captures PNG générées dans `rendus/` et les paramètres documentés dans `parametres.md` (ne pas ouvrir les fichiers `.uasset`).

1. **Contraste de taille entre les deux faisceaux** : sur une capture en maintien Phase 1 (`1840 ms`) vs Phase 2 (`4160 ms`), le diamètre solide du méga rayon solaire mesure environ **`1,5×` celui du rayon bleu** (`~3,0× H_perso` contre `~1,9× H_perso`) et s'étend jusqu'au bord de l'écran.
2. **Distorsion lisible sur le sol au lancement** : à `T+0–40 ms` du tir bleu (`1240 ms`), les lignes du sol/grille autour du faisceau sont visiblement ondulées par la réfraction sans assombrir l'image.
3. **Transition chromatique et silence visuel** : entre `2760 ms` et `3480 ms`, une capture montre la croix 4 branches + le double croissant arc-en-ciel pendant que le rayon bleu se résorbe, puis une quasi-extinction lumineuse (`~100 ms`) juste avant la détonation.
4. ***Impact frame* à fort contraste noir/blanc** : sur les 2–4 premières images de la détonation solaire (`3520–3560 ms`), des pétales radiaux **noirs opaques** (`#0A0000`) tranchent nettement sur un flash blanc-crème/glace couvrant la majeure partie du cadre.
5. **Veine sombre et pulsation chromatique dans le méga rayon** : les captures du maintien solaire (`4100–4800 ms`) montrent clairement une bordure Fresnel qui alterne entre bleu-violet et orange-feu, traversée par au moins une fissure sombre sinueuse devant le cœur blanc HDR.
6. **Voile cosmique et étincelles prismatiques** : juste après l'*impact frame* (`3750–3880 ms`), l'arrière-plan prend une teinte nébuleuse lavande/dorée ponctuée d'étoiles fines, de petits éclats prismatiques à frange RGB et de quelques débris sombres volant vers l'arrière.
7. **Fermeture nette avec éclair résiduel et magma refroidissant** : dès l'extinction du faisceau (`5160–5320 ms`), un arc électrique blanc-bleu parcourt la tranchée calcinée, puis les fissures de lave passent de l'orange vif au rouge sombre avant que toute trace de suie ne disparaisse proprement (`~6040 ms`).

---

## 9. Incertitudes

- **Cadence de rendu originale du jeu/moteur** : la vidéo TikTok est encodée en `25 images/s` (`40 ms/frame`), ce qui peut fusionner ou sauter des micro-flashs de `16 ms` (`60 fps`), notamment sur l'extension initiale des rayons (qui apparaissent déjà à pleine longueur sur une seule frame à `1240 ms` et `3520 ms`) et sur la fréquence exacte du *Camera Shake*.
- **Profondeur 3D exacte et altitude du faisceau** : la caméra étant fixe/isométrique sans changement d'angle de vue, la hauteur exacte du faisceau par rapport au sol (probablement `~0,5–0,7× H_perso` `[estimé]`) et la section exacte des pétales de bouche en 3D ne sont pas mesurables directement.
- **Échelle en unités Unreal (`cm`)** : sans connaître la taille du personnage en centimètres (généralement `160–180 cm` dans Unreal `[supposé]`), toutes les dimensions sont exprimées de manière fiable en `% H` et en multiples de `H_perso`.
- **Séparation exacte lumière dynamique vs décal émissif** : il est difficile de distinguer visuellement la part d'éclairage au sol due à des `PointLight`/`RectLight` réelles de celle due à un simple sprite/décal `Additive` posé sous le faisceau (les deux approches étant combinables dans Unreal).
- **Audio et courbe exacte de `Refraction` / `HDR Emissive`** : la compression vidéo `540p` H.264 écrête tous les blancs HDR à `#FFFFFF`, empêchant de mesurer la valeur exacte du multiplicateur émissif (`×4` vs `×12`) au-delà de l'étendue visible du bloom.
