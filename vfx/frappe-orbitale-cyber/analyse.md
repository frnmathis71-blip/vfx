# Analyse VFX — Frappe orbitale cyber (grille holographique, verrouillage laser et dôme d'implosion)

## 1. Source

- **Lien** : `https://vm.tiktok.com/ZN8XVnBgP/` (URL résolue : `https://www.tiktok.com/@lokio289/video/7717213877796113695`)
- **Passage analysé** : `00:27.40` à `00:32.30` `[mesuré]` (lecture complète et propre de l'effet principal en fin de vidéo ; la fenêtre VFX utile 16:9 a été recadrée à `1080 × 607 px`, `y = 673..1280` dans la vidéo verticale `1080 × 1920`).
  - **Origine temporelle de la fiche (`0 ms`)** : `00:27.40` de la vidéo (`#548` à 20 fps), apparition du périmètre holographique cyan `[mesuré]`.
  - **Durée active du VFX** : `4900 ms` (`0 ms` à `4900 ms`, soit `00:27.40` à `00:32.30`) `[mesuré]`.
- **Résolution utile (fenêtre VFX)** : `1080 × 607 px` (`W = 1080 px`, `H = 607 px`) `[mesuré]`.
- **Cadence d'origine** : `60 images/s` `[mesuré]`.
- **Cadence d'extraction** : `20 images/s` (`50 ms/frame`, supérieure au minimum de `15 images/s` pour un effet `> 2 s`) `[mesuré]`.
- **Repère d'échelle (personnage / statue au premier plan bas-gauche)** :
  - Hauteur apparente du personnage/statue au premier plan : `H_perso = 182 px` (`30,0 % H`) `[mesuré sur 0150ms.png]`. Note : la cible étant en arrière-plan perspective, toutes les tailles sont également fournies en `% W` et `% H` de la fenêtre VFX.
- **Images de référence** (`reference/`) : `0150ms.png`, `1100ms.png`, `2450ms.png`, `2650ms.png`, `3200ms.png`, `3900ms.png`, `4000ms.png`, `4100ms.png`, `4200ms.png`, `4400ms.png`.

---

## 2. Résumé

Frappe orbitale sci-fi / cyberpunk à haute lisibilité tactique : une zone carrée délimitée par un ruban holographique défilant cyan subit un barrage de tirs laser orbitaux, bascule au violet puis au rouge d'alarme lorsqu'un laser central verrouille le réticule, puis un projectile orbital plonge au centre et déclenche un triple dôme d'implosion sombre explosant en une sphère holo-cyan criblée d'étincelles numériques.  
- **Rôle en jeu** : compétence ultime AoE carrée à télégraphe progressif (type MOBA / ARPG futuriste), combinant avertissement de zone, dégâts préparatoires aléatoires, verrouillage final ultra-lisible et détonation massive.
- **Style** : sci-fi / cyberpunk stylisé sur sol sombre damier (Unreal Engine), fondé sur une UI diégétique 3D ultra-nette (`#0095E6 → #8C50B7 → #F72B1A`), une implosion en dômes concentriques sombres et un impact anime (flou radial + lignes de vitesse bleues aux coins).

---

## 3. Chronologie

| Phase | Début (ms) | Fin (ms) | Durée (ms) | Ce qui se passe |
| --- | ---: | ---: | ---: | --- |
| **1. Anticipation — Déploiement périmètre cyan** | `0` | `800` | `800` `[mesuré]` | Un carré holographique cyan (`42,6 % W × 41,5 % H` `[mesuré]`) bordé d'un ruban d'alerte défilant et d'équerres d'angle s'allume au sol, surplombé d'un léger cône volumétrique bleu (`500–800 ms`). |
| **2. Pression — Barrage de tirs laser orbitaux** | `850` | `1900` | `1050` `[mesuré]` | `6 à 8` fins lasers cyan tombent en biais du ciel à des points aléatoires du carré, générant à chaque impact une gerbe d'étincelles numériques, un éclat au sol et des ondes sombres. |
| **3. Transition — Verrouillage & bascule chromatique** | `2300` | `2800` | `500` `[mesuré]` | `4` fils verticaux de télémétrie descendent autour du centre (`2300–2500 ms`), allument un réticule circulaire à balises, puis toute l'interface passe du cyan (`#0095E6`) au violet-rose (`#8C50B7` à `2650 ms`) puis au rouge-orange d'alerte (`#F72B1A` à `2800 ms`) `[mesuré]`. |
| **4. Maintien — Focalisation laser rouge** | `2800` | `3700` | `900` `[mesuré]` | Un laser orbital rouge droit se verrouille au centre du réticule rotatif (entouré de 4 balises verticales et d'un cône de lumière rouge), créant une montée de tension nette. |
| **5. Temps mort & largage du projectile** | `3750` | `3950` | `200` `[mesuré]` | Le laser rouge s'éteint (`3800 ms`, luminance minimale `19,6` `[mesuré]`) tandis qu'une tige/ogive orbitale bleu-blanc chute verticalement du sommet (`3800–3900 ms`) et percute le centre. |
| **6. Impact — Triple dôme d'implosion (*Impact Frame*)** | `4000` | `4050` | `50–100` `[mesuré]` | Trois hémisphères concentriques apparaissent brutalement (`53,0 % W × 72,2 % H` pour l'externe `[mesuré]`) : coque bleue externe, coque intermédiaire **noire opaque**, et cœur bleu glacé traversé d'un flare horizontal cyan et de débris rocheux soulevés. |
| **7. Explosion — Dôme holo-cyan, flou radial & speed-lines** | `4100` | `4350` | `250` `[mesuré]` | Une onde radiale de poussière et un flou de mouvement radial balaient tout l'écran (`4100 ms`), suivis de la détonation du double dôme cyan (`44,8 % W × 59,0 % H`, pic luminance `34,1` `[mesuré]`) empli d'un feu d'artifice de `80–120` traînées fines, d'une couronne de flammes cyan au sol et de lignes de vitesse bleues aux 4 coins (`4200 ms`). |
| **8. Dissipation — Bascule violette & étincelles** | `4400` | `4900` | `500` `[mesuré]` | La base du dôme vire au bleu-violet (`#5C61CE`), les coques transparentes s'étirent légèrement et se dissolvent en pluie de micro-étincelles bleues et brume sombre jusqu'à extinction (`4900 ms`) `[mesuré]`. |

---

## 4. Couches (de l'arrière vers l'avant)

### Couche 1 — Périmètre holographique carré & réticule central au sol
- **Type** : meshes rubans verticaux (4 côtés du carré) + decals/meshes plats (équerres d'angle + réticule circulaire rotatif + 4 balises verticales).
- **Forme, texture, blend mode** :
  - **Ruban périmétrique** : carré de `460 × 252 px` en perspective (`42,6 % W × 41,5 % H` `[mesuré]`), hauteur de ruban `~18 px`, texture à chevrons défilants + mentions d'alerte graphiques en boucle, `Additive`.
  - **Réticule central** (`2300–3950 ms`) : anneau pointillé brillant (`diamètre ~210 px` `[mesuré sur 3200ms.png]`) renfermant des segments d'arc rotatifs et entouré de 4 petites tiges verticales lumineuses aux coins, `Additive`.
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` périmètre (`0–4000 ms`) + `1` réticule (`2300–4000 ms`) `[mesuré]`, détruits instantanément à l'explosion (`4000–4050 ms`).
- **Vitesse, direction, gravité, rotation** : défilement UV horizontal continu le long des 4 murs (`~0,4 tour/s` `[estimé]`), rotation lente du réticule interne `~60°/s` `[estimé]`, gravité `0`.
- **Couleurs hex et opacité** :
  - `0–2500 ms` : cyan électrique `#0095E6` / `#FBFFFF` `[mesuré]`.
  - `2550–2750 ms` : transition violet-rose `#8C50B7` / `#FFAB9C` `[mesuré]`.
  - `2800–4000 ms` : rouge-orange d'alarme `#F72B1A` / `#FFFFFF` `[mesuré]`.
- **Début / fin et courbe** : `0–4000 ms` `[mesuré]`, apparition `ease-out` (`150 ms`), changement de couleur en rampe linéaire (`250 ms`), coupure `step` à `4000 ms`.

### Couche 2 — Cône volumétrique céleste, barrage de lasers cyan et laser rouge
- **Type** : mesh cône volumétrique doux (`Additive`, `DepthFade`) + cylindres/rubans laser fins + particules d'impact.
- **Forme, texture, blend mode** :
  - **Cône atmosphérique** : faisceau diffus tombant du haut (`largeur ~180–260 px`), bleu `#0095E6` (`500–2400 ms`) puis rouge `#F72B1A` (`2800–3700 ms`), opacité douce `20–30 %` `[estimé]`, `Additive`.
  - **Tirs barrage cyan** (`850–1900 ms`) : `6–8` lasers fins inclinés (`épaisseur 8–18 px` `[mesuré sur 1100ms.png]`), vie unitaire `~150–250 ms`, cœur `#FBFFFF` / bord `#0095E6`, impactant le sol avec éclaboussures sombres + étincelles cyan.
  - **Laser de verrouillage rouge** (`2800–3700 ms`) : rayon vertical parfaitement droit (`épaisseur ~12–16 px` `[mesuré sur 3200ms.png]`), cœur `#FFFFFF` / halo `#F72B1A`, `Additive`.
  - **Projectile orbital bleu** (`3800–3950 ms`) : trait brillant vertical cyan-blanc descendant à haute vitesse (`~4000 px/s` `[estimé]`) suivi d'une fine traînée de pixels verts-cyan (`4000ms.png`).
- **Début / fin et courbe** : `500–4000 ms` `[mesuré]`.

### Couche 3 — Triple dôme d'implosion sombre (*Impact Frame*, `4000 ms`)
- **Type** : `3` meshes hémisphères concentriques imbriqués + sprite flare horizontal + particules de débris rocheux.
- **Forme, texture, blend mode** :
  - **Hémisphère externe géant** : `572 × 438 px` (`53,0 % W × 72,2 % H` `[mesuré sur 4000ms.png]`), `Translucent` avec `Fresnel` bleu-indigo `#0E9BDD` / `#5C61CE` et intérieur sombre.
  - **Hémisphère intermédiaire opaque** : `~360 × 275 px` (`45 % H` `[mesuré]`), **noir très sombre `#050814`** bloquant l'arrière-plan pour un contraste *impact frame*, `Translucent` opacité `90 %` `[estimé]`.
  - **Cœur interne glacé** : `~230 × 175 px`, dégradé blanc-cyan `#F6FFFC` / `#0E9BDD`, couronne de fragments numériques verts-cyan sur l'équateur, barre anamorphique cyan horizontale (`~450 px`), et `10–15` roches noires projetées à la base.
- **Nombre d'éléments, durée de vie, taille début/fin** : durée éclair `~100 ms` (`3950–4050 ms` `[mesuré]`) avant rétraction/inversion en explosion.
- **Début / fin et courbe** : `3950–4050 ms` `[mesuré]`, apparition quasi instantanée (`step`).

### Couche 4 — Onde de choc radiale au sol et flou de mouvement radial
- **Type** : mesh anneau d'onde plate au sol + Post-Process `Radial Blur`.
- **Forme, texture, blend mode** : nappe circulaire de vapeur/souffle bleu-blanc (`diamètre ~850 px` = `79 % W` `[mesuré sur 4100ms.png et 4200ms.png]`) à stries radiales (`Additive` / `Translucent`), couplée à un flou radial centripète visible sur le personnage au premier plan (`4100–4200 ms`).
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` onde radiale, vie `300 ms` (`4050–4350 ms` `[mesuré]`), expansion `30 % → 90 % W`.
- **Couleurs hex et opacité** : `#00A0E4` / `#6A8DF7` `[mesuré]`, opacité `65 % → 0 %` `[estimé]`.
- **Début / fin et courbe** : `4050–4350 ms` `[mesuré]`, `ease-out` nerveux.

### Couche 5 — Double dôme explosif holo-cyan, feu d'artifice interne et couronne violette
- **Type** : `2` meshes hémisphères Fresnel concentriques + couronne de flammes/dents sombres à la base + particules étincelles étirées.
- **Forme, texture, blend mode** :
  - **Double dôme translucide** : `484 × 358 px` (`44,8 % W × 59,0 % H` `[mesuré sur 4200ms.png]`), double bordure Fresnel très nette (dôme interne + fine enveloppe externe décalée de `~25 px`), teinte `#00A0E4` virant `#5C61CE` (`4400 ms`), `Additive` / `Translucent`.
  - **Gerbe interne d'étincelles** : `80–120` traînées radiales ultra-fines (`épaisseur 2–4 px`, `longueur 40–130 px` `[mesuré]`), `#FAFFFF` / `#00A0E4`, `Additive`, explosant depuis le centre du dôme.
  - **Couronne de base** : anneau turbulent de plasma cyan vif (`4200 ms`, `#FAFFFF` / `#00A0E4`) basculant vers un anneau **violet électrique `#5C61CE` / `#6A8DF7`** à `4400 ms` avec silhouettes noires déchiquetées à la base, `Additive` + `Translucent`.
- **Nombre d'éléments, durée de vie, taille début/fin** : vie `800 ms` (`4100–4900 ms` `[mesuré]`), expansion lente `85 % → 108 %` puis dissolution de la coque (`4600–4900 ms`).
- **Vitesse, direction, gravité, rotation** : étincelles projetées radialement à `500–900 px/s` freinées par fort `drag` `[estimé]`, légère flottaison finale (`4600–4900 ms`).
- **Début / fin et courbe** : `4100–4900 ms` `[mesuré]`.

### Couche 6 — Lignes de vitesse cyber bleues (Screen-Space)
- **Type** : overlay Post-Process / UI plein écran.
- **Forme, texture, blend mode** : `12–20` fines lignes droites radiales bleu électrique (`#00A0E4` / `#6A8DF7`) apparaissant uniquement dans les 4 coins de l'écran (`longueur 60–130 px`, voir `4200ms.png`), `Additive`.
- **Nombre d'éléments, durée de vie, taille début/fin** : durée éclair `~150 ms` (`4150–4300 ms` `[mesuré]`).
- **Début / fin et courbe** : `4150–4300 ms` `[mesuré]`, apparition `step`, fondu `ease-out`.

---

## 5. Caméra et sensation

- **Mouvement de caméra** : caméra fixe sur la scène, avec un fort **flou de mouvement radial (*Radial Blur*)** centré sur l'explosion entre `4100 ms` et `4250 ms` (nettement visible sur la silhouette floutée du personnage en bas à gauche sur `4100ms.png` et `4200ms.png` `[mesuré]`).
- **Tremblement de caméra** : micro-secousses rapides à chaque impact du barrage cyan (`850–1900 ms`, `±2–3 px` `[estimé]`), puis **gros choc sec à l'implosion/explosion (`4000–4300 ms`, `±8–14 px` `[estimé]`)**.
- **Dynamique de luminance (scène très sombre, base `~25 / 255`)** :
  - Creux de tension au largage du projectile (`3800–3900 ms`) : `19,6` (`-6`) `[mesuré]`.
  - Pic à l'explosion cyan (`4100–4200 ms`) : `34,1` (`+14,5` vs creux `[mesuré]`).
- **Bloom** : bloom maîtrisé à fort contraste sur environnement nocturne, faisant briller les lignes holographiques fines (`#0095E6`, `#F72B1A`) et les traînées d'étincelles sans jamais saturer les noirs profonds.

---

## 6. Pourquoi ça marche

1. **Codage couleur de gameplay irréprochable (`Cyan → Violet → Rouge → Bleu`)** : le passage fluide du cyan (marquage/barrage) au violet (transition) puis au rouge vif (verrouillage imminent) communique l'état de danger sans aucune ambiguïté, avant que l'explosion finale ne revienne sur un bleu-cyan glacé ultra-saturé qui surprend et tranche.
2. **Contraste « implosion noire → explosion lumineuse » (`4000 → 4200 ms`)** : intercaler pendant `100 ms` un **dôme intermédiaire noir opaque** qui avale la lumière juste avant de déclencher la sphère lumineuse et le flou radial multiplie la sensation de puissance cinétique.
3. **Double coque transparente + gerbe interne ultra-fine** : superposer deux hémisphères Fresnel espacés de quelques centimètres autour de `100` fines traînées radiales crée une lecture sci-fi beaucoup plus luxueuse qu'une simple sphère additive.
4. **Finition post-process coordonnée** : synchroniser le `Radial Blur` plein écran et les `speed-lines` bleues dans les coins sur exactement `150 ms` (`4150–4300 ms`) donne un impact viscéral de jeu AAA.

---

## 7. Recette (Unreal Engine — Niagara, Materials, Post-Process)

1. **Périmètre holographique & Réticule de verrouillage (`0,00–4,00 s`)**
   - Créer un mesh ruban carré (4 parois basses, UV `U` continu de `0` à `4`) avec texture d'alerte (chevrons + motif graphique) en `Panner` continu (`Speed U = 0,4`), matériau `Additive`, couleur pilotée par un `Linear Color Curve` (`#0095E6` `0–2,5 s` → `#8C50B7` `2,65 s` → `#F72B1A` `2,8–4,0 s`).
   - Ajouter un plan circulaire central (`réticule rotatif` + 4 petits cylindres de balises) partageant le même paramètre de couleur.

2. **Barrage de tirs cyan, laser rouge & projectile orbital (`0,50–3,95 s`)**
   - Cône volumétrique doux (`Additive` + `DepthFade = 80`) au-dessus du centre.
   - Émetteur Niagara de `7` `Ribbon/Beam` tirés entre `0,85 s` et `1,90 s` depuis un point élevé vers des coordonnées aléatoires dans le carré, chacun déclenchant un `Sub-Emitter` d'éclaboussure/étincelles au point d'impact.
   - Cylindre laser vertical rouge (`2,80–3,70 s`, `#FFFFFF` / `#F72B1A`), puis coupure à `3,75 s` et descente rapide d'un projectile cylindrique cyan (`3,80–3,95 s`) laissant de petits cubes/pixels `Additive` derrière lui.

3. **Triple dôme d'implosion (`3,95–4,05 s`)**
   - `3` meshes hémisphères concentriques activés sur `0,10 s` : externe (`Scale 1,6`, `Translucent` Fresnel `#0E9BDD`), médian (`Scale 1,0`, `Translucent` **noir `#050814` opacité `0,9`**), interne (`Scale 0,65`, `Additive` `#F6FFFC` + flare horizontal) + burst de `12` petits meshes de roche noire à la base.

4. **Double dôme explosif, gerbe interne & Post-Process (`4,10–4,90 s`)**
   - `2` meshes hémisphères Fresnel (`Scale 1,0` et `Scale 1,12`), couleur `#00A0E4 → #5C61CE`, accompagnés d'un émetteur interne de `100` sprites `Velocity Aligned` très étirés (`#FAFFFF` / `#00A0E4`, `Drag = 4`) et d'une couronne de flammes au sol (`#00A0E4 → #5C61CE` avec couche `Translucent` de dents sombres).
   - `Post-Process Material` activé de `4,10 s` à `4,30 s` : `Radial Blur` centré sur la position écran de l'impact + masque de `speed-lines` bleues dans les 4 coins (`4,15–4,30 s`), couplé à un `CameraShake` sec.

---

## 8. Critères de réussite

1. **Périmètre holographique lisible et color-coded** : le ruban carré défilant est net en cyan (`1100 ms`), vire clairement au violet (`2650 ms`) puis au rouge vif avec son réticule central et son laser droit (`3200 ms`).
2. **Silence avant l'impact (`3800–3900 ms`)** : le laser rouge s'éteint nettement avant que le projectile cyan ne touche le centre.
3. **Triple dôme d'implosion sombre visible (`4000 ms`)** : sur la frame d'impact, la coque noire opaque intermédiaire sépare nettement le cœur blanc-cyan de la grande bulle bleue externe.
4. **Double coque explosive + gerbe fine (`4200 ms`)** : on distingue clairement les deux coques translucides concentriques, les `~100` fines traînées d'étincelles internes, la couronne cyan au sol, le flou radial sur le premier plan et les lignes de vitesse bleues aux coins.
5. **Transition finale au violet (`4400 ms`)** : avant dissipation, l'anneau de base bascule sur un violet profond `#5C61CE` contrastant avec les étincelles cyan résiduelles.

---

## 9. Incertitudes

- **Texte original sur le ruban holographique** : il sert uniquement de motif graphique sci-fi ; pour la recréation, il convient d'utiliser un motif original de chevrons/signalétique générique (sans reprendre le texte/visuel exact de la source).
- **Durée exacte de l'*impact frame* en 60 fps** : l'extraction à `20 fps` (`50 ms/frame`) montre le triple dôme sombre sur `#628` (`4000 ms`) et déjà inversé sur `#630` (`4100 ms`) ; sa durée exacte se situe donc entre `50` et `100 ms` (`3 à 6 frames` à `60 fps`).
- **Dimensions en centimètres Unreal** : l'objet au premier plan étant une statue/personnage agenouillé vu de près en perspective, la taille exacte du carré en mètres n'est pas mesurable directement (estimée `~5–6 m` de côté en échelle ARPG `[supposé]`).
