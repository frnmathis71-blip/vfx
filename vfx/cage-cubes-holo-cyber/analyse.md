# Analyse VFX — Cage de cubes holographiques cyber (drones-cubes, tri-laser rouge et prison filaire 3D)

## 1. Source

- **Lien** : `https://vm.tiktok.com/ZN8XVnBgP/` (URL résolue : `https://www.tiktok.com/@lokio289/video/7717213877796113695`)
- **Passage analysé** : `00:22.80` à `00:25.25` `[mesuré]` (effet autonome de cage cyber-holographique isolé dans le passage `00:18.00–00:27.35` du showreel ; fenêtre VFX 16:9 recadrée à `1080 × 607 px`, `y = 673..1280`).
  - **Origine temporelle de la fiche (`0 ms`)** : `00:22.80` de la vidéo (`#456` à 20 fps), apparition du halo hexagonal central `[mesuré]`.
  - **Durée active du VFX** : `2450 ms` (`0 ms` à `2450 ms`, soit `00:22.80` à `00:25.25`) `[mesuré]`.
- **Résolution utile (fenêtre VFX)** : `1080 × 607 px` (`W = 1080 px`, `H = 607 px`) `[mesuré]`.
- **Cadence d'origine** : `60 images/s` `[mesuré]`.
- **Cadence d'extraction** : `20 images/s` (`50 ms/frame`, supérieure au minimum de `15 images/s`) `[mesuré]`.
- **Repère d'échelle** : personnage/statue au premier plan bas-gauche (`H_perso = 182 px` = `30,0 % H` `[mesuré]`) ; dimensions exprimées en `% W` et `% H` de la fenêtre VFX.
- **Images de référence** (`reference/`) : `0200ms.png`, `0800ms.png`, `1200ms.png`, `1400ms.png`, `1600ms.png`, `1800ms.png`, `2000ms.png`, `2200ms.png`.

---

## 2. Résumé

Compétence de contrôle / emprisonnement sci-fi en trois temps : trois drones-cubes filaires cyan s'élèvent autour d'une cible en faisant tourner des pales de plasma bleu-violet, verrouillent le centre avec trois faisceaux laser rouges convergents, puis détonent sous un dôme d'implosion bleu qui projette des dizaines de mini-cubes lumineux et matérialise une prison cubique holographique parcourue de circuits imprimés lumineux.  
- **Rôle en jeu** : compétence de contrôle de foule (*Root / Stasis Cage* de type MOBA/ARPG sci-fi) télégraphiée par les 3 drones convergents avant la fermeture de la cage 3D.
- **Style** : cyberpunk / holographique net sur sol sombre damier (Unreal Engine), mêlant géométrie filaire 3D (*wireframe cubes* + *circuit traces*), lasers rouges d'alerte (`#C32636`) et explosion numérique bleu électrique (`#0189EE` / `#0071D4`).

---

## 3. Chronologie

| Phase | Début (ms) | Fin (ms) | Durée (ms) | Ce qui se passe |
| --- | ---: | ---: | ---: | --- |
| **1. Anticipation — Pads hexagonaux & déploiement des 3 cubes** | `0` | `1000` | `1000` `[mesuré]` | Un anneau hexagonal central scintille (`0–200 ms`), deux pads hexagonaux bleus s'allument de chaque côté au sol (`200–400 ms`), puis `3` cubes filaires cyan montent en triangle (`800 ms`). |
| **2. Verrouillage — Hélices plasma & tri-laser rouge** | `1000` | `1550` | `550` `[mesuré]` | Derrière chaque cube apparaissent `3` pales courbes bleu-violet en rotation rapide (`1400ms.png`) tandis que `3` fins lasers rouges convergent vers le centre au sol (`43,3 % W × 50,7 % H` `[mesuré]`). |
| **3. Surcharge — Sphères plasma sur les 3 nœuds** | `1550` | `1750` | `200` `[mesuré]` | Les lasers rouges se coupent et chacun des `3` cubes gonfle en boule d'énergie bleue crépitante entourée de micro-cubes (`1600ms.png`). |
| **4. Impact — Dôme d'implosion bleu & nuée de mini-cubes** | `1800` | `2050` | `250` `[mesuré]` | Un grand dôme bleu translucide (`59,1 % W × 66,9 % H`, pic luminance `34,5` `[mesuré]`) enveloppe une explosion centrale blanc-cyan (`1800ms.png`) suivie d'un essaim de `60–80` mini-cubes filaires projetés radialement (`2000ms.png`). |
| **5. Maintien & Dissipation — Cage cubique filaire 3D** | `2000` | `2450` | `450` `[mesuré]` | Au centre de la nuée se matérialise un **grand cube translucide 3D** (`43,5 % W × 30,6 % H` `[mesuré à 2200 ms]`) aux arêtes bleues nettes parcourues de tracés de circuits imprimés blancs, entouré de `4–6` fuites de flammes cyan au sol, qui s'affaisse/s'éteint à `2450 ms` `[mesuré]`. |

---

## 4. Couches (de l'arrière vers l'avant)

### Couche 1 — Pads hexagonaux et fuites d'énergie cyan au sol
- **Type** : decals / meshes plans au sol (`Additive`).
- **Forme, texture, blend mode** : `2` anneaux hexagonaux latéraux (`200–1750 ms`, `#2170D0` / `#FFFFFF`), remplacés à `2000–2400 ms` par `4–6` langues d'énergie cyan rayonnant sous les bords de la cage cubique (`2200ms.png`, `#0071D4` / `#FFFFFF`).
- **Début / fin et courbe** : `200–2450 ms` `[mesuré]`.

### Couche 2 — Trois drones-cubes filaires, pales rotatives et tri-laser rouge
- **Type** : `3` meshes cubes filaires + `3` sprites/meshes d'hélices 3 pales + `3` rubans/cylindres laser droits.
- **Forme, texture, blend mode** :
  - **Cubes filaires** (`600–1750 ms`) : `3` cubes (`~36–48 px` de côté `[mesuré sur 1400ms.png]`), arêtes `#FFFFFF` / `#2170D0`, `Additive`.
  - **Pales rotatives** (`1200–1550 ms`) : `3` hélices bleu-violet en moulinet derrière chaque cube (`~100 px` de diamètre `[mesuré]`), rotation `~360–540°/s` `[estimé]`, `Additive`.
  - **Tri-laser rouge** (`1150–1550 ms`) : `3` faisceaux fins droits (`6–8 px` `[mesuré]`) reliant les 3 cubes au centre au sol, cœur `#FFFFFF`, bord `#C32636` `[mesuré]`, `Additive`.
- **Début / fin et courbe** : `600–1750 ms` `[mesuré]`, montée `ease-out`, surcharge `step`.

### Couche 3 — Dôme d'implosion bleu et explosion numérique centrale
- **Type** : mesh hémisphère Fresnel (`59,1 % W × 66,9 % H` `[mesuré à 1800 ms]`) + particules de burst central.
- **Forme, texture, blend mode** : bulle translucide bleu cobalt `#0189EE` (`Translucent` / `Additive`) encadrant un noyau explosif blanc-cyan `#FCFFFF` à `1800 ms`, puis s'effaçant à `2050 ms` `[mesuré]`.
- **Début / fin et courbe** : `1800–2050 ms` `[mesuré]`, apparition instantanée (`step`) puis fondu `ease-out`.

### Couche 4 — Prison cubique holographique 3D (Circuits imprimés)
- **Type** : mesh cube 3D (`Two-Sided`, `Translucent` / `Additive`) avec shader d'arêtes + texture de tracés PCB animés.
- **Forme, texture, blend mode** : cube parfait posé au sol (`~260 × 186 px` corps du cube, `43,5 % W` avec fuites au sol `[mesuré sur 2200ms.png]`), arêtes nettes `#0071D4` / `#FFFFFF`, faces semi-transparentes bleutées (`opacité ~15 %` `[estimé]`) parcourues de **lignes orthogonales de circuits imprimés blanches** (`#FFFFFF`) qui défilent/clignotent.
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` cage cubique, vie `450 ms` (`2000–2450 ms` `[mesuré]`), taille fixe puis contraction verticale vers le sol à `2400–2450 ms`.
- **Début / fin et courbe** : `2000–2450 ms` `[mesuré]`.

### Couche 5 — Nuée de mini-cubes filaires 3D
- **Type** : particules (`Mesh Renderer` de petits cubes filaires / sprites carrés creux).
- **Forme, texture, blend mode** : `60–80` petits cubes creux/filaires (`8–22 px` `[mesuré sur 2000ms.png]`), blancs `#FFFFFF` à léger bord cyan `#0189EE` ou frange chromatique rosée, `Additive`.
- **Vitesse, direction, gravité, rotation** : éjectés radialement depuis la cage à `1850 ms` (`300–600 px/s` `[estimé]`), freinés fortement par `drag` pour flotter quasi immobiles autour du grand cube (`2000–2250 ms`), gravité `0`, rotation lente sur 3 axes.
- **Début / fin et courbe** : `1850–2400 ms` `[mesuré]`, expansion `ease-out` très amortie puis extinction par échelle `100 % → 0 %`.

---

## 5. Caméra et sensation

- **Mouvement & Tremblement** : caméra fixe avec un **bref flou radial (*Radial Blur*)** et un *Camera Shake* sec de `~100 ms` au déclenchement du dôme à `1800 ms` (visible sur la silhouette floutée du personnage sur `1800ms.png` `[mesuré]`).
- **Luminance (base `23,9 / 255`)** : montée progressive `24,0 → 28,1` pendant la surcharge des cubes, pic propre à `34,5` (`+10,6`) sur le dôme explosif à `1800 ms`, puis retour doux à `23,8` à `2400 ms` `[mesuré]`.
- **Bloom** : bloom sélectif préservant la finesse géométrique des arêtes de la cage cubique et des 70 mini-cubes flottants.

---

## 6. Pourquoi ça marche

1. **Cohérence thématique géométrique totale (le « cube / hexagone »)** : chaque phase décline la même grammaire visuelle (pads hexagonaux → 3 cubes-drones → essaim de mini-cubes → grande cage cubique à circuits imprimés), créant une identité sci-fi immédiatement reconnaissable.
2. **Contraste rouge d'alerte sur palette 90 % bleue** : les 3 fins lasers rouges `#C32636` à `1200–1550 ms` créent une tension visuelle maximale avant la fermeture de la prison bleue.
3. **Micro-détail des circuits imprimés sur la cage 3D** : animer des pistes orthogonales blanches sur les 6 faces translucides transforme un simple cube filaire en véritable prison de données holographique.

---

## 7. Recette (Unreal Engine — Niagara, Materials)

1. **Drones-cubes, pales & tri-laser (`0,60–1,75 s`)** : `3` `Mesh Renderers` de cubes filaires placés en triangle autour de la cible, chacun équipé d'un sprite 3-pales en rotation rapide (`Rotation Rate = 450°/s`) et d'un `Niagara Beam` rouge `#C32636` visant le centre (`1,15–1,55 s`).
2. **Dôme d'implosion & Flou radial (`1,80–2,05 s`)** : mesh hémisphère Fresnel `#0189EE` + burst central `#FCFFFF` + `PostProcess Radial Blur` sur `0,10 s` + `CameraShake`.
3. **Cage cubique holographique (`2,00–2,45 s`)** : mesh cube `SM_HoloCage` (`Translucent`, `Two-Sided = true`) avec masque d'arêtes UV (`BoxMask` / texture cadre), `BaseColor/Emissive` `#0071D4` (`opacité 0,15`) et texture de pistes PCB blanches en `Panner` + clignotement masqué ; + `5` decals/sprites de fuites cyan au sol.
4. **Nuée de mini-cubes (`1,85–2,40 s`)** : émetteur Niagara `Spawn Burst (70)`, `Mesh Renderer` (cube filaire léger) ou sprite carré creux, vitesse radiale `450`, `Drag = 5,5` pour les suspendre dans l'air autour de la cage avant diminution d'échelle à `0`.

---

## 8. Critères de réussite

1. **Triangulation rouge lisible (`1400 ms`)** : les 3 cubes en lévitation, leurs hélices bleu-violet en rotation et les 3 lasers rouges convergents vers le centre sont parfaitement distincts.
2. **Dôme d'implosion + flou radial (`1800 ms`)** : une bulle bleue (`~67 % H`) entoure l'éclat blanc-cyan avec un flou de mouvement bref sur l'avant-plan.
3. **Cage 3D à circuits imprimés nette (`2200 ms`)** : les 12 arêtes du cube bleu, les pistes orthogonales blanches sur ses faces et les fuites cyan au sol sont nettement lisibles.
4. **Essaim de mini-cubes suspendus (`2000–2200 ms`)** : `60+` petits cubes filaires flottent en suspension tout autour de la cage sans tomber au sol.
5. **Extinction propre (`2450 ms`)** : la cage s'éteint proprement sans laisser d'artefacts résiduels.

---

## 9. Incertitudes

- **Autres micro-compétences du même passage (`00:18.00–00:22.60` et `00:25.40–00:27.35`)** : le showreel contient avant cet effet des tirs basiques et un triple bouclier pentagonal violet (`~1,8 s`), et après un tir de canon rouge→bleu (`~1,8 s`) ; la présente fiche isole la compétence complète la plus structurée (`cage-cubes-holo-cyber`, `00:22.80–00:25.25`) conformément à la règle d'isolation d'effet.
- **Échelle réelle en mètres** : dépendante de la perspective par rapport à la statue au premier plan (cage estimée à `~2,5–3,0 m` de côté autour d'une cible humanoïde `[supposé]`).
