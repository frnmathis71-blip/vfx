# Analyse VFX — Geysers de flammes multiples (télégraphes en cascade, vortex central et colonnes de feu)

## 1. Source

- **Lien** : `https://vm.tiktok.com/ZN8XV58oF/` (URL résolue : `https://www.tiktok.com/@lokio289/video/7718550966454291743`)
- **Passage analysé** : `00:18.00` à `00:21.60` `[mesuré]` (effet autonome de geysers multiples isolé dans le passage `00:18.00–00:23.15` du showreel ; fenêtre VFX 16:9 recadrée à `1080 × 607 px`, `y = 673..1280`).
  - **Origine temporelle de la fiche (`0 ms`)** : `00:18.00` de la vidéo (`#360` à 20 fps), apparition des cercles de télégraphe rouges et de la poussière centrale `[mesuré]`.
  - **Durée active du VFX** : `3600 ms` (`0 ms` à `3600 ms`, soit `00:18.00` à `00:21.60`) `[mesuré]`.
- **Résolution utile (fenêtre VFX)** : `1080 × 607 px` (`W = 1080 px`, `H = 607 px`) `[mesuré]`.
- **Cadence d'origine** : `60 images/s` `[mesuré]`.
- **Cadence d'extraction** : `20 images/s` (`50 ms/frame`, supérieure au minimum de `15 images/s`) `[mesuré]`.
- **Repère d'échelle** : aucun personnage dans la scène (monticule central de pierres d'environ `70 px` de haut = `11,5 % H` `[mesuré]`) ; dimensions exprimées en `% W` et `% H`.
- **Images de référence** (`reference/`) : `0600ms.png`, `0900ms.png`, `1200ms.png`, `1350ms.png`, `1650ms.png`, `1950ms.png`, `2400ms.png`, `3000ms.png`.

---

## 2. Résumé

Compétence pyromantique multi-impacts en cascade : sept petits cercles de télégraphe rouges répartis autour d'un monticule central s'allument tandis qu'un tourbillon de rubans de feu s'enroule au centre, puis les cercles périphériques jaillissent successivement en geysers de flammes verticaux acérés pendant qu'une haute cheminée de feu s'élève du centre avant de se détacher en panache incandescent.  
- **Rôle en jeu** : attaque de zone de boss ou de mage de feu à multi-impacts décalés (*staggered flame pillars*, ARPG / MMO moderne), forçant le joueur à slalomer entre les cercles d'alerte rouges.
- **Style** : feu semi-réaliste / AAA temps réel (Unreal Engine — flipbooks de feu volumétrique haute définition + rubans de flammes stylisés + projections de roches sombres).

---

## 3. Chronologie

| Phase | Début (ms) | Fin (ms) | Durée (ms) | Ce qui se passe |
| --- | ---: | ---: | ---: | --- |
| **1. Anticipation — Poussière centrale & 7 télégraphes rouges** | `0` | `700` | `700` `[mesuré]` | Un nuage de poussière rasant le sol s'écarte du centre tandis que `7` petits cercles rouges à double anneau (`#D62031`, diamètre `~16–22 % W` chacun `[mesuré sur 0600ms.png]`) apparaissent autour de l'arène (`99,8 % W` au total). |
| **2. Amorçage — Vortex de rubans de feu & 1er geyser** | `750` | `1200` | `450` `[mesuré]` | Un tourbillon sphérique de rubans de flammes (`34,1 % W × 40,9 % H` `[mesuré à 900 ms]`) s'enroule vivement au centre pendant que les 2 premiers cercles périphériques explosent en geysers verticaux très fins (`0900ms.png`). |
| **3. Maintien — Cascade de geysers & cheminée de feu centrale** | `1200` | `2150` | `950` `[mesuré]` | Les 5 autres cercles périphériques explosent tour à tour (décalage `~150–250 ms` entre chaque impact `[mesuré]`), projetant des aiguilles de feu hautes (`60–85 % H`), des éclats de roche noirs et des flaques de flammes basses, tandis qu'une **puissante colonne de feu centrale** (`30,7 % W × 62,9 % H` jusqu'en haut du cadre `[mesuré]`, pic luminance `67,1` à `1650 ms` `[mesuré]`) rugit sans interruption. |
| **4. Dissipation — Détachement du panache & braises au sol** | `2200` | `3600` | `1400` `[mesuré]` | La colonne centrale se détache de sa base et monte hors-champ en boule de flammes/fumée (`2400ms.png`), tandis que les 7 flaques circulaires au sol refroidissent en petites braises fissurées (`3000ms.png`) jusqu'à extinction à `3600 ms` `[mesuré]`. |

---

## 4. Couches (de l'arrière vers l'avant)

### Couche 1 — Sept télégraphes circulaires rouges au sol
- **Type** : decals projetés au sol (`Deferred Decal` / disques plans `Additive`).
- **Forme, texture, blend mode** : `7` petits disques rouges (`diamètre ~180–240 px` en perspective, `~18–22 % W` `[mesuré sur 0600ms.png]`) avec anneau interne concentrique fin et remplissage rouge translucide (`opacité ~30 %` `[estimé]`).
- **Nombre d'éléments, durée de vie, taille début/fin** : `7` cercles répartis en couronne irrégulière sur `99,8 % W`, vie individuelle `750–1600 ms` (chacun disparaît au moment exact où son geyser jaillit).
- **Couleurs hex et opacité** : `#D62031` (bordure), `#837377` (reflet sol) `[mesuré]`.
- **Début / fin et courbe** : `0–1850 ms` `[mesuré]`, apparition douce `ease-out`, disparition `step` à l'éruption.

### Couche 2 — Tourbillon central de rubans de feu (Amorce)
- **Type** : meshes / rubans courbes enroulés (`Niagara Ribbon` / mesh tourbillon avec texture de flammes effilées).
- **Forme, texture, blend mode** : nid sphérique et anneau horizontal de traînées de flammes acérées tournant rapidement au centre (`368 × 248 px` = `34,1 % W × 40,9 % H` `[mesuré sur 0900ms.png]`), `Additive`.
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` vortex composé de `6–10` rubans torsadés, vie `500 ms` (`750–1250 ms` `[mesuré]`), expansion rapide puis transformation en colonne verticale.
- **Vitesse, direction, gravité, rotation** : rotation rapide anti-horaire `~540–720°/s` `[estimé]`, aspiration vers le centre.
- **Couleurs hex et opacité** : cœur `#FFFAFA`, rubans `#FF7900` `[mesuré]`, opacité `100 % → 0 %` à `1250 ms`.
- **Début / fin et courbe** : `750–1250 ms` `[mesuré]`.

### Couche 3 — Sept geysers périphériques en cascade (Aiguilles de feu + Flaques + Roches)
- **Type** : particules multi-émetteurs instanciés sur les `7` positions périphériques (colonne/aiguille flipbook de feu + couronne de feu basse + éclats rocheux 3D + braises au sol).
- **Forme, texture, blend mode** :
  - **Aiguille de feu verticale** : jet très mince et pointu (`largeur ~45–70 px`, `hauteur 320–500 px` = `55–82 % H` `[mesuré sur 0900ms.png et 1650ms.png]`), cœur `#FFFDFB`, flamme `#FF7300`, `Additive`.
  - **Couronne de flammes au sol** : galette de feu turbulente (`diamètre ~180–230 px`) persistant `~500–800 ms` après le jet, puis refroidissant en petits points de braise (`3000ms.png`).
  - **Éclats rocheux** : `4–8` petits cailloux noirs opaques projetés en parabole par geyser (`1650ms.png`).
- **Nombre d'éléments, durée de vie, taille début/fin** : `7` éruptions décalées entre `900 ms` et `1850 ms` (`~150 ms` d'intervalle `[mesuré]`), vie de chaque jet `~250–350 ms`, flaque résiduelle `~1000–1400 ms`.
- **Début / fin et courbe** : `850–3600 ms` `[mesuré]`, jaillissement `ease-out` très vif (`100 ms`).

### Couche 4 — Grande cheminée de feu centrale (Maintien & Détachement)
- **Type** : particules flipbook de feu volumétrique haute résolution (`Sub-UV` `8×8` `[supposé]`) + étincelles ascendantes.
- **Forme, texture, blend mode** : panache vertical dense et évasé vers le haut (`332 × 382 px` = `30,7 % W × 62,9 % H`, sortant par le bord supérieur du cadre `[mesuré sur 1650ms.png]`), base étroite et blanche `#FFFDFB`, corps orange saturé `#FF7300` / `#FF8900`, sommet rouge-sombre/fumée, `Additive` + couche `Translucent` fumée noire en sommet.
- **Nombre d'éléments, durée de vie, taille début/fin** : flux continu de `1200 à 2300 ms`, puis la base se coupe à `2350 ms` et la dernière grosse volute monte hors-champ (`2350–2850 ms`, vitesse ascensionnelle `~350–450 px/s` `[estimé]`).
- **Début / fin et courbe** : `1200–2850 ms` `[mesuré]`.

### Couche 5 — Poussière rasante et micro-étincelles
- **Type** : particules sprites `Translucent` (poussière) + `Additive` (étincelles).
- **Forme, texture, blend mode** : brume de poussière grise/beige rasant le sol (`0–1200 ms`, rééclairée en orange par les geysers) + `40–60` micro-étincelles fines `#FFF6E7` / `#FF8900` projetées autour des colonnes (`900–2800 ms`).
- **Début / fin et courbe** : `0–3200 ms` `[mesuré]`.

---

## 5. Caméra et sensation

- **Mouvement & Tremblement** : caméra fixe en plan trois-quarts bas ; légères secousses sèches (`±2–4 px` `[estimé]`) synchronisées sur le jaillissement des premiers geysers (`900–1650 ms`).
- **Dynamique de luminance (base `33,4 / 255`)** : progression fluide et organique : `38,0` (`750 ms` vortex) → `49,8` (`900 ms` 1er geyser) → **`67,1` (`+33,7` à `1650 ms`, pic simultané cheminée + geysers)** → retour à `31,1` (`3600 ms`) `[mesuré]`.
- **Bloom** : bloom chaud maîtrisé sur les bases blanches `#FFFDFB` des geysers, conservant toute la texture interne détaillée des flipbooks de flammes orange.

---

## 6. Pourquoi ça marche

1. **Rythme en cascade (« pop-corn » décalé de `~150 ms`)** : déclencher les 7 geysers périphériques en décalé plutôt que tous en même temps crée une chorégraphie vivante, prolonge l'action sur `~1,5 s` et améliore la lisibilité de chaque cercle de télégraphe.
2. **Contraste de formes entre le centre et la périphérie** : le centre combine un **vortex horizontal en rubans** puis une **large cheminée turbulente volumétrique**, tandis que la périphérie tire des **aiguilles verticales fines et rapides** — zéro répétition visuelle monotone.
3. **Détachement physique final de la flamme centrale (`2350–2850 ms`)** : couper l'alimentation par le bas et laisser le dernier panache monter naturellement hors-champ (au lieu d'un simple fade-out sur place) donne un réalisme thermodynamique très convaincant.

---

## 7. Recette (Unreal Engine — Niagara, Materials, Lights)

1. **Système de 7 télégraphes + geysers en cascade (`0,00–3,60 s`)**
   - Créer un sous-système réutilisable (`NE_FlameGeyser`) déclenché à `7` positions en couronne avec des délais échelonnés (`0,85 s`, `1,00 s`, `1,20 s`, `1,35 s`, `1,50 s`, `1,65 s`, `1,80 s`) :
     - `Deferred Decal` cercle rouge `#D62031` actif de `0,00 s` jusqu'au temps d'éruption du geyser ;
     - À l'éruption : `1` sprite flipbook de jet vertical étroit (`Scale X=0,35, Y=3,2`, `Additive`, `#FFFDFB → #FF7300`, vie `0,30 s`) + `6` sprites de flammes basses au sol (vie `1,1 s`) + `5` meshes de cailloux noirs avec gravité (`980 cm/s²`) + `PointLight` flash rapide.

2. **Vortex central de rubans (`0,75–1,25 s`)**
   - Mesh de rubans hélicoïdaux (ou `Niagara Ribbon` en `Orbital Velocity` rapide `600°/s`) avec texture de flammes filandreuses en `Panner`, couleur `#FFFAFA → #FF7900`, qui se contracte vers l'axe central à `1,15 s`.

3. **Cheminée de feu centrale volumétrique (`1,20–2,85 s`)**
   - Émetteur Niagara `Spawn Rate = 35/s` actif **uniquement de `1,20 s` à `2,30 s`** (pour obtenir le détachement naturel par le bas !), `Sprite Renderer` avec flipbook de feu réaliste (`8×8`), `Velocity Z = +400`, `Scale` croissant avec l'âge (`0,6 → 2,2`), couleur pilotée par `Blackbody` / courbe `#FFFDFB → #FF7300 → fumée sombre` + `PointLight` centrale vibrante (`Noise` sur intensité).

---

## 8. Critères de réussite

1. **Lisibilité des 7 télégraphes rouges (`600 ms`)** : 7 petits cercles rouges distincts entourent la poussière centrale sans se confondre.
2. **Vortex central en rubans distinct des geysers (`900 ms`)** : les rubans de flammes horizontaux tourbillonnent clairement au centre tandis qu'une fine aiguille verticale jaillit d'un cercle périphérique.
3. **Échelonnement temporel visible (`1200–1850 ms`)** : à `1650 ms`, certains cercles sont déjà à l'état de braises basses, d'autres au pic de leur aiguille verticale, tandis que la large cheminée centrale atteint le haut de l'écran.
4. **Détachement par la base (`2400 ms`)** : la grosse boule de feu centrale s'élève librement au-dessus du monticule éteint au lieu de s'effacer sur place.
5. **Refroidissement propre (`3000–3600 ms`)** : les 7 emplacements au sol s'éteignent en petites braises discrètes jusqu'à extinction complète.

---

## 9. Incertitudes

- **Raccord à `00:22.35–00:23.15`** : après l'extinction complète des geysers (`21,60 s`), un petit mouvement d'amorce d'un autre effet apparaît brièvement à `22,35 s` avant le déclenchement de l'effet principal `eruption-volcanique-cercle` (`23,20 s`) ; l'analyse ci-dessus s'arrête proprement à l'extinction complète des geysers (`21,60 s`).
- **Dimensions en mètres** : sans personnage de référence, l'envergure totale des 7 cercles est estimée à `~8–10 m` en échelle ARPG `[supposé]`.
