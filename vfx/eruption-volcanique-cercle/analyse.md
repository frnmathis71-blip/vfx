# Analyse VFX — Éruption volcanique à télégraphe circulaire (fissures 3D, anneau de feu et dalles fracturées)

## 1. Source

- **Lien** : `https://vm.tiktok.com/ZN8XV58oF/` (URL résolue : `https://www.tiktok.com/@lokio289/video/7718550966454291743`)
- **Passage analysé** : `00:23.20` à `00:28.40` `[mesuré]` (lecture complète et propre de l'effet principal en fin de vidéo ; la fenêtre VFX utile 16:9 a été recadrée à `1080 × 607 px`, `y = 673..1280` dans la vidéo verticale `1080 × 1920`).
  - **Origine temporelle de la fiche (`0 ms`)** : `00:23.20` de la vidéo (`#464` à 20 fps), impact initial allumant la petite couronne de lave au centre `[mesuré]`.
  - **Durée active du VFX** : `5200 ms` (`0 ms` à `5200 ms`, soit `00:23.20` à `00:28.40`, fin de la vidéo avec le cratère de pierre 3D encore visible et braises ascendantes) `[mesuré]`.
- **Résolution utile (fenêtre VFX)** : `1080 × 607 px` (`W = 1080 px`, `H = 607 px`) `[mesuré]`.
- **Cadence d'origine** : `60 images/s` `[mesuré]`.
- **Cadence d'extraction** : `20 images/s` (`50 ms/frame`, supérieure au minimum de `15 images/s` pour un effet `> 2 s`) `[mesuré]`.
- **Repère d'échelle** : aucun personnage n'est présent dans la scène (seul un monticule central de roches brisées d'environ `100 px` de haut = `16,5 % H` sert de repère central `[mesuré]`). Toutes les dimensions sont donc exprimées en `% W` et `% H` de la fenêtre VFX.
- **Images de référence** (`reference/`) : `0000ms.png`, `1000ms.png`, `1600ms.png`, `2000ms.png`, `2600ms.png`, `3100ms.png`, `3300ms.png`, `3500ms.png`, `3900ms.png`, `4600ms.png`.

---

## 2. Résumé

Attaque AoE volcanique de boss au rendu semi-réaliste / AAA : après un impact d'amorce, un grand télégraphe circulaire rouge parcouru d'un anneau hexagonal en expansion annonce la zone, puis le sol se fracture physiquement en dalles de pierre 3D baignées de fissures de lave surchauffées avant de détoner en un anneau de feu aveuglant, une forêt de lances de flammes verticales et un épais nuage de poussière dévoilant un cratère de dalles basculées.  
- **Rôle en jeu** : attaque ultime de boss circulaire à très grand rayon (ARPG / MMO moderne type *Lost Ark* / *Diablo IV* / *Black Desert*), avec double télégraphe ultra-clair (cercle rouge + fissures en pressurisation) suivi d'une détonation massive laissant un relief détruit.
- **Style** : semi-réaliste / dark fantasy réaliste sous Unreal Engine (`Chaos Fracture` / meshes de dalles 3D + matériaux feu/lave HDR + poussière volumétrique dense), contrastant un environnement sombre neutre (`luminance 34/255`) avec un pic solaire aveuglant (`+130,6`).

---

## 3. Chronologie

| Phase | Début (ms) | Fin (ms) | Durée (ms) | Ce qui se passe |
| --- | ---: | ---: | ---: | --- |
| **1. Amorce — Petit anneau de lave initial** | `0` | `350` | `350` `[mesuré]` | Un anneau de lave incandescent (`39,1 % W` `[mesuré]`) éclabousse le centre avec une gerbe de braises, puis se calme en un point rougeoyant (`300 ms`). |
| **2. Télégraphe — Cercle rouge & remplissage hexagonal** | `400` | `1450` | `1050` `[mesuré]` | Un grand disque rouge translucide (`99,8 % W × 47,8 % H` `[mesuré]`) se déploie (`400–700 ms`), tandis qu'un anneau intérieur au motif **nid d'abeille hexagonal** (`1000ms.png`) gonfle régulièrement du centre jusqu'au bord externe (`700–1150 ms`) puis s'estompe (`1200–1450 ms`). |
| **3. Impact 1 — Éclatement central & fracture du sol** | `1500` | `2000` | `500` `[mesuré]` | Un noyau central de roches brisées jaillit dans une explosion de feu au sol (`1500–1600 ms`, luminance `+31,7` `[mesuré]`), fendant instantanément toute la zone en dalles polygonales 3D séparées par un réseau complet de fissures de lave (`94,3 % W × 52,1 % H` `[mesuré]`). |
| **4. Pressurisation — Jets de flammes & surchauffe** | `2050` | `3000` | `950` `[mesuré]` | Les fissures entre les dalles montent en intensité (`#FB5D14 → #E6B700 → #FFFFFF`) pendant que 2 à 3 flammes verticales vives jaillissent du cœur rocheux (`2600ms.png`, luminance `+30,1` `[mesuré]`). |
| **5. Impact 2 — Anneau de feu solaire & lances verticales** | `3100` | `3550` | `450` `[mesuré]` | **Détonation majeure (`3100 ms`, pic luminance `164,7`, soit `+130,6 / 255` `[mesuré]`)** : un anneau de feu blanc-jaune aveuglant (`84,3 % W × 59,0 % H`) et une haute colonne de flammes centrale (`70 % H`) explosent, suivis (`3200–3500 ms`) d'une forêt de `15–25` fines lances de feu verticales surgissant entre les dalles soulevées avec flou radial et projections de roches. |
| **6. Dissipation — Nuage de poussière & cratère 3D persistant** | `3600` | `5200` | `1600` `[mesuré]` | Les lances s'éteignent en minces filets de fumée (`3600–3800 ms`), un épais nuage de poussière beige-brun (`3900 ms`) s'élève puis retombe (`4200–4500 ms`), laissant intact un cratère de `30–40` dalles de pierre 3D inclinées (`4600ms.png`) survolé de fines braises rouges ascendantes. |

---

## 4. Couches (de l'arrière vers l'avant)

### Couche 1 — Télégraphe circulaire rouge & anneau hexagonal de remplissage
- **Type** : decals projetés au sol (`Deferred Decal` ou mesh disque plan au sol).
- **Forme, texture, blend mode** :
  - Disque rouge translucide à bordure nette vive (`99,8 % W × 47,8 % H` en perspective `[mesuré à 1000 ms]`), texture de bruit brumeux subtil au centre.
  - Anneau interne de progression portant une **grille hexagonale (nid d'abeille)** lumineuse (`1000ms.png`) s'étendant radialement du centre jusqu'au périmètre externe comme minuterie visuelle. Blend mode : `Additive` / `Translucent`.
- **Nombre d'éléments, durée de vie, taille début/fin** : `2` décals coaxiaux, vie `1050 ms` (`400–1450 ms` `[mesuré]`) ; anneau hexagonal passe de `15 %` à `98 %` du rayon en `450 ms` (`700–1150 ms` `[mesuré]`).
- **Couleurs hex et opacité** : rouge cramoisi `#D80521`, reflets rosés `#CA6568` `[mesuré]`, opacité fond `~35 %`, bordure `~90 %` `[estimé]`, fondu `0 %` à `1450 ms`.
- **Début / fin et courbe** : `400–1450 ms` `[mesuré]`, ouverture disque `ease-out`, remplissage hexagonal `linéaire` (parfait pour le timing joueur).

### Couche 2 — Réseau de fissures de magma sous-jacent
- **Type** : decal / mesh plan émissif placé directement sous les dalles fracturées.
- **Forme, texture, blend mode** : réseau ramifié de veines lumineuses (`94,3 % W × 52,1 % H` `[mesuré]`) épousant exactement les interstices entre les dalles polygonales 3D (`2600ms.png`), `Additive` / `Unlit Emissive`.
- **Nombre d'éléments, durée de vie, taille début/fin** : `1` réseau complet, vie `1700 ms` (`1500–3200 ms` `[mesuré]`), propagation centrifuge rapide en `200 ms` (`1500–1700 ms`).
- **Couleurs hex et opacité** : cœur `#FFFFFF`, interne `#E6B700` / `#FEC604`, halo `#FB5D14` `[mesuré]`, intensité émissive croissante de `1800` à `3050 ms` avant de se fondre dans la détonation.
- **Début / fin et courbe** : `1500–3200 ms` `[mesuré]`, montée en pression `ease-in`.

### Couche 3 — Sol fracturé en dalles de pierre 3D & projectiles rocheux
- **Type** : meshes 3D rigides (`Geometry Collection` / `Chaos` ou ensemble pré-fracturé de `30–40` dalles polygonales + monticule central) + particules `Mesh Renderer` de débris projetés.
- **Forme, texture, blend mode** : `30–40` dalles plates à arêtes nettes (`épaisseur visuelle ~12–20 px`, largeur `60–150 px` `[mesuré sur 4600ms.png]`), matériau `Opaque` PBR pierre gris-brun matte (`#504848` éclairé, `#040001` ombres `[mesuré]`), soulevées et inclinées vers l'extérieur lors des deux impacts (`1500 ms` et `3100 ms`).
- **Nombre d'éléments, durée de vie, taille début/fin** : `~35` dalles persistantes (`1500–5200+ ms`) + `20–35` éclats rocheux projetés en l'air (`3100–3800 ms`, gravité réaliste `980 cm/s²` `[supposé]`).
- **Vitesse, direction, gravité, rotation** : soulèvement initial des dalles (`+10 à +35°` d'inclinaison `[estimé]`) puis retombée amortie ; débris aériens projetés à `400–800 px/s` en parabole avec rotation rapide.
- **Début / fin et courbe** : `1500–5200 ms` (persiste jusqu'à la fin de la vidéo) `[mesuré]`.

### Couche 4 — Anneau de feu solaire, flammes centrales et forêt de lances verticales
- **Type** : mesh tore/anneau lumineux au sol + particules sprites/flipbooks de flammes hautes + meshes/sprites de `15–25` lances verticales incandescentes.
- **Forme, texture, blend mode** :
  - **Flammes de pressurisation** (`2050–3050 ms`) : `2–3` langues de feu effilées jaillissant du monticule central (`hauteur ~240 px` = `40 % H` `[mesuré sur 2600ms.png]`), `Additive`.
  - **Anneau de détonation** (`3100–3250 ms`) : anneau de feu circulaire aveuglant (`84,3 % W × 59,0 % H`, épaisseur `~35–50 px` `[mesuré sur 3100ms.png]`) + faisceau central massif (`50,7 % W × 69,9 % H` `[mesuré]`), `#FFFFFF` / `#FFCB01` / `#F46600`, `Additive` HDR extrême.
  - **Lances de feu verticales** (`3200–3600 ms`) : `15–25` aiguilles de feu ultra-verticales (`largeur 8–22 px`, `hauteur 150–450 px` = `25–74 % H` `[mesuré sur 3300ms.png]`) réparties sur tout le disque, `#FFFFFF` base / `#FFBF0D` corps / `#ED4A09` sommet, `Additive`.
- **Vitesse, direction, gravité, rotation** : jaillissement vertical très vif (`1000–2000 px/s` `[estimé]`), gravité négative (poussée ascendante).
- **Début / fin et courbe** : amorce `0–350 ms`, pressurisation `2050–3050 ms`, détonation & lances `3100–3600 ms` `[mesuré]`.

### Couche 5 — Nuage de poussière volumétrique et braises ascendantes
- **Type** : particules (sprites flipbook de poussière chaude `Translucent` + sprites micro-braises `Additive`).
- **Forme, texture, blend mode** :
  - **Poussière d'impact** (`3200–4500 ms`) : `35–55` nuages de poussière minérale ocre-gris (`#7A6860` éclairé par les flammes → `#48403E` refroidi `[estimé]`, `Translucent`, opacité `65 % → 0 %`) roulant au ras des dalles (`3900ms.png`).
  - **Braises flottantes** (`3500–5200 ms`) : `30–50` points lumineux fins (`2–5 px` `[mesuré sur 4600ms.png]`), rouge-orange `#FE6E80` / `#FFA97F` / `#FFEDEF` `[mesuré]`, dérivant doucement vers le haut (`40–90 px/s` `[estimé]`) avec légère turbulence `Curl Noise`.
- **Début / fin et courbe** : poussière `3200–4500 ms` (`ease-out`), braises `3500–5200+ ms` (fade-out très lent).

---

## 5. Caméra et sensation

- **Mouvement de caméra** : caméra basse trois-quarts fixe sur l'arène, renforçant la monumentalité des flammes verticales (`70 % H`) et la perspective rasante des dalles 3D.
- **Tremblement de caméra & Flou radial** :
  - Impact 1 (`1500–1700 ms`) : secousse moyenne (`±4–6 px` `[estimé]`).
  - **Détonation majeure (`3100–3450 ms`)** : violent *Camera Shake* (`±10–16 px` `[estimé]`) couplé à un **flou radial (*Radial Blur*) prononcé** sur les bords de l'écran (bien visible sur `3300ms.png` `[mesuré]`).
- **Flash global & Bloom (base neutre = `34,1 / 255`)** :
  - Impact 1 (`1600 ms`) : `65,8` (`+31,7`) `[mesuré]`.
  - **Détonation (`3100 ms`)** : pic fulgurant à **`164,7` (`+130,6` sur fond sombre ! `[mesuré]`)**, avec bloom orange-doré massif envahissant 100 % du ciel noir (`#F46600` / `#FFCB01`), puis retombée rapide à `44,6` à `3500 ms`.

---

## 6. Pourquoi ça marche

1. **Lisibilité de gameplay exemplaire** : le télégraphe rouge à **remplissage hexagonal linéaire** (`700–1150 ms`) indique exactement quand esquiver, puis la phase de **pressurisation de `950 ms`** (fissures qui chauffent + flammes centrales) avertit clairement d'une seconde détonation beaucoup plus violente.
2. **Vrai relief physique 3D au sol** : utiliser de vraies dalles de pierre polygonales qui basculent et laissent voir la lave dans leurs interstices (au lieu d'un simple décal 2D plat) donne un cachet AAA immédiat, confirmé lors de la retombée de la poussière (`4600ms.png`).
3. **Contraste d'amplitude lumineuse hors norme (`34 → 165 → 29`)** : le sol très sombre amplifie l'éblouissement de l'anneau solaire à `3100 ms` (`+130,6`) tout en rendant les 40 braises finales rouges parfaitement visibles sur le ciel noir.
4. **Silhouettes verticales variées** : passer d'un anneau horizontal plat (`3100 ms`) à `20+` lances de feu fines et asymétriques (`3300 ms`) brise la symétrie circulaire et rend l'éruption organique et explosive.

---

## 7. Recette (Unreal Engine — Niagara, Materials, Chaos/Meshes, Lights)

1. **Télégraphe circulaire rouge avec remplissage nid d'abeille (`0,40–1,45 s`)**
   - `Deferred Decal` (ou mesh plan au sol) en `Additive` : texture radiale (bordure nette + léger bruit intérieur) teintée `#D80521` + 2e couche utilisant un masque d'anneau fin dont le rayon passe linéairement de `0,15` à `0,98` (`0,70–1,15 s`) multiplié par une texture `Hexagon Tile`.

2. **Sol fracturé 3D + Lave sous-jacente (`1,50–5,20 s`)**
   - Préparer un mesh circulaire pré-fracturé en `35` dalles polygonales (via `Unreal Fracture Mode / Geometry Collection` ou `Vertex Animation Texture` / skeletal mesh d'impact) + un monticule rocheux central. Animer le soulèvement (`1,50 s` léger, `3,10 s` marqué) et l'inclinaison des dalles.
   - Placer juste dessous un plan émissif de fissures de lave (`#FFFFFF` / `#E6B700` / `#FB5D14`, `Emissive ×8 → ×20` de `1,50` à `3,05 s`, puis `×0` à `3,35 s`) masqué radialement pour se répandre du centre vers les bords en `0,20 s`.

3. **Détonation anneau solaire & forêt de lances de feu (`3,10–3,60 s`)**
   - `PointLight` centrale orange-or à très forte intensité flashant à `3,10 s` (avec `Inverse Squared Falloff` doux pour illuminer toute l'arène) + `Post-Process Radial Blur` (`3,10–3,40 s`) + `CameraShake` fort.
   - Mesh anneau au sol (`Additive`, `#FFFFFF` / `#FFCB01` / `#F46600`, HDR `×25`, durée `0,18 s`) + émetteur central de `4–6` flammes flipbook hautes (`70 % H`).
   - À `3,20 s`, `Spawn Burst` Niagara de `22` sprites `Velocity Aligned` verticaux répartis en disque (`Shape Location = Disk`), très allongés verticalement (`Scale X=0,12, Y=4,0`), couleur `#FFFFFF → #FFBF0D → #ED4A09`, durée `0,35 s`, accompagnés de `25` meshes d'éclats de pierre projetés avec gravité.

4. **Poussière volumétrique & braises finales (`3,20–5,20 s`)**
   - Émetteur de `45` sprites flipbook de poussière (`Translucent`, teinte lit/unlit beige-gris réagissant à la `PointLight` orange, `Drag = 3,5`, vie `1,2 s`).
   - Émetteur continu de `40` micro-braises (`Additive`, `#FE6E80` / `#FFA97F`, `Velocity Z = +60` + `Curl Noise Force` faible, vie `1,5–2,5 s`).

---

## 8. Critères de réussite

1. **Télégraphe hexagonal net** : à `1000 ms`, le cercle rouge présente une bordure nette et un anneau interne en nid d'abeille hexagonal bien lisible progressant vers l'extérieur.
2. **Vraie séparation entre dalles 3D et lave** : à `2600 ms`, on voit distinctement les arêtes et l'épaisseur des dalles de pierre sombres découpant le réseau de lave jaune-orange brillant en dessous, avec les flammes centrales.
3. **Flash d'anneau solaire massif** : à `3100 ms`, l'anneau de feu blanc-or et le pic de bloom illuminent toute la scène (`+100` points de luminance minimum sur sol sombre).
4. **Forêt de lances verticales asymétriques + flou radial** : à `3300 ms`, `15–25` fines aiguilles de feu verticales de hauteurs variées percent la poussière avec un flou de mouvement radial perceptible en périphérie.
5. **Cratère de dalles 3D persistant & braises** : à `4600 ms`, la poussière retombée révèle `30+` dalles polygonales basculées autour du monticule central, surmontées de fines braises rouges montant dans le noir.

---

## 9. Incertitudes

- **Méthode exacte d'animation des dalles 3D** : la vidéo ne permet pas de distinguer si les dalles sont animées en temps réel par `Chaos Destruction` ou par une animation pré-calculée (Skeletal Mesh / VAT / Vertex Shader) ; la seconde option est généralement recommandée en jeu pour la reproductibilité et les performances.
- **Disparition finale du cratère** : la vidéo coupe à `5200 ms` alors que le cratère de pierre et les braises sont encore pleinement visibles ; le timing d'enfoncement ou de fondu final des dalles (généralement `2–4 s` plus tard en jeu `[supposé]`) n'est pas visible.
- **Échelle par rapport à un personnage** : aucun personnage n'apparaît dans la scène, le diamètre réel de la zone en mètres est donc estimé (`~8–10 m` pour une grosse AoE de boss `[supposé]`).
