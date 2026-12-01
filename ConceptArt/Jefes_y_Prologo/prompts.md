# 🎨 Prompts de Concept Art para Generación 3D (Tripo3D + Mixamo) — Prólogo y Jefes (`v0.18.1`)

> **Especificación Técnica de Pipeline 3D:**  
> Todos los prompts siguen el estándar validado del proyecto (`ConceptArt/Rivales/prompts.md`): **A-pose simétrica a 45°**, manos abiertas con los 5 dedos separados y visibles, pies firmemente plantados, fondo gris neutro uniforme e iluminación plana de estudio sin sombras proyectadas ni armas en las manos, listos para conversión directa a malla FBX en **Tripo3D** y auto-rigging en **Mixamo**.

| Jefe / Rol | Activo 3D / Referencia Visual Existente | Estado en `v0.18.1` |
| :--- | :--- | :--- |
| **General Sayri** *(Prólogo + Misión 5)* | [`GeneralSayri_Rigged.fbx`](../../Assets/Art/Characters/GeneralSayri_Rigged.fbx) · [`General_Sayri.prefab`](../../Assets/Prefabs/General_Sayri.prefab) · [`jefe_general_sayri_frente.png`](jefe_general_sayri_frente.png) | **Integrado en prólogo (`083d2e0`)** con iluminación nocturna reforzada desde la garganta (`d43b018`); pendiente incluir su modelo visible en el golpe inicial fuera de cuadro y escalar su set de combate para la Misión 5. |
| **Amaru el Cazador** *(Misión 1 · Antisuyo)* | [`Amaru_Rigged.fbx`](../../Assets/Art/Characters/Amaru_Rigged.fbx) · [`01_jefe_amaru_pose_neutral.jpg`](../../Assets/Art/Characters/01_jefe_amaru_pose_neutral.jpg) | **Jefe completo en Nivel 1 (`v0.18.1`):** espera/acecho (`AyniBossIntro`, `AyniHunterStalker`), `4` quipus de Killa, `11` ataques variados, Fase 2 con ráfagas rápidas de `4` dardos + `2` Cazadores, aliados puma/cóndor y desenlace moral (*Ayni / Venganza*). |
| **Túpac** *(Misión 2)* | [`04_jefe_tupac_pose_neutral.jpg`](../../Assets/Art/Characters/04_jefe_tupac_pose_neutral.jpg) | Concept neutral existente; pendiente generar láminas A-pose (`jefe_tupac_capataz_*`) y malla riggeada FBX. |
| **Apo Rumi** *(Misión 3)* | [`02_jefe_apo_rumi_pose_neutral.jpg`](../../Assets/Art/Characters/02_jefe_apo_rumi_pose_neutral.jpg) | Concept neutral existente; pendiente generar láminas A-pose (`jefe_apo_rumi_*`) y malla riggeada FBX. |
| **Mama Churi** *(Misión 4)* | [`03_jefe_mama_churi_pose_neutral.jpg`](../../Assets/Art/Characters/03_jefe_mama_churi_pose_neutral.jpg) | Concept neutral existente; pendiente generar láminas A-pose (`jefe_mama_churi_*`) y malla riggeada FBX. |

---

## 1. GENERAL SAYRI — EL USURPADOR (Prólogo en el Puente Colgante y Jefe Final Misión 5)
- **Estado de Producción 3D:** **Completado e integrado (`083d2e0`)** — Láminas [`jefe_general_sayri_frente.png`](jefe_general_sayri_frente.png) y [`jefe_general_sayri_espalda.png`](jefe_general_sayri_espalda.png) convertidas en malla Humanoid [`GeneralSayri_Rigged.fbx`](../../Assets/Art/Characters/GeneralSayri_Rigged.fbx) (`2.15 m`), texturas PBR (`Sayri_Diffuse`, `Sayri_Normal`, `Sayri_MetallicRoughness`), animación [`Sayri_Walk.fbx`](../../Assets/Art/Characters/Animations/Sayri_Walk.fbx) y prefab [`General_Sayri.prefab`](../../Assets/Prefabs/General_Sayri.prefab) mediante [`AyniAmaruSetup.SetupSayri()`](../../Assets/Editor/AyniAmaruSetup.cs). Con el ajuste `v0.17.0` (`d43b018`), el prólogo nocturno añade iluminación de contra desde la garganta y arco lento sobre la Illa; queda abierto mostrar su malla en el plano del golpe inicial (`MISIONES_Y_RECOMPENSAS_NIVEL_1.md` §11).
- **Silueta:** Imponente, marcial y regia (general inca renegado con pectoral solar oscurecido y hombreras de bronce).
- **Color dominante:** Negro obsidiana, oro envejecido y rojo carmesí imperial.

### Frente (`jefe_general_sayri_frente.png`)
```text
Full-body character concept art, front view, perfectly symmetric A-pose, powerful veteran Andean Inca general in his late forties, General Sayri the Usurper, broad muscular commanding build, 7.5 heads tall realistic human proportions, weathered copper skin tone. Dark obsidian-black sleeveless royal military tunic (unku) with geometric gold and crimson tocapu border patterns ending above the knee. Fitted hammered bronze and tarnished gold sun-disc chest plate (pura) strapped tightly flat against the torso, compact engraved bronze shoulder guards fitted close to the deltoids (no loose cape). Dark hair with silver streaks tied back under a fitted bronze war diadem (mascaypacha military headband) with two short black condor feathers. Forearms protected by fitted bronze and leather bracers, leather shin guards, traditional Andean leather war sandals (ojotas). Stern, ruthless, battle-scarred dignified face looking straight forward, mouth closed. Both arms angled down at 45 degrees, empty open hands with all five fingers spread and clearly visible. Feet firmly planted and fully visible. Stylized semi-realistic 3D game character design matching project reference style, clean PBR textures, clean readable silhouette. Solid uniform plain light grey background, flat studio lighting, no ground shadows, no cast shadows, no rim light, no weapons in hands, no text, no frame.
```

### Espalda (`jefe_general_sayri_espalda.png`)
```text
Full-body character concept art, back view, same character, same outfit, perfectly symmetric A-pose, powerful veteran Andean Inca general in his late forties, General Sayri the Usurper, broad muscular commanding build, 7.5 heads tall realistic human proportions, weathered copper skin tone. Dark obsidian-black sleeveless royal military tunic (unku) with geometric gold and crimson tocapu border patterns ending above the knee seen from behind. Heavy leather and bronze harness straps crossing cleanly flat over the upper back holding the chest plate and compact bronze shoulder guards (no loose cape). Dark hair with silver streaks tied in a low warrior knot under the bronze war headband with two short black condor feathers seen from behind. Fitted bronze and leather forearm bracers, leather shin wraps and Andean war sandals (ojotas) with heel straps visible from behind. Both arms angled down at 45 degrees, empty open hands with all five fingers spread and clearly visible from the back. Feet firmly planted and fully visible. Stylized semi-realistic 3D game character design matching project reference style, clean PBR textures, clean readable silhouette. Solid uniform plain light grey background, flat studio lighting, no ground shadows, no cast shadows, no rim light, no weapons in hands, no text, no frame.
```

---

## 2. TÚPAC — EL CAPATAZ DE BRONCE (Jefe Misión 2 · Canteras de Piedra)
- **Silueta:** Maciza y pesada (forjador y rompedor de roca de torso ancho).
- **Color dominante:** Bronce oxidado, gris granito y cuero oscuro.

### Frente (`jefe_tupac_capataz_frente.png`)
```text
Full-body character concept art, front view, perfectly symmetric A-pose, massive muscular Andean quarry overseer in his forties, Tupac the Bronze Taskmaster, heavy stocky brawler build, 7 heads tall realistic proportions, copper skin tone covered in stone dust and soot. Thick riveted bronze and dark leather chest harness over a short slate-grey sleeveless wool tunic ending above the knee. Heavy articulated bronze gauntlets and forearm plates fitted tightly to the arms, wide bronze belt with stone-carving chisels strapped flat at the waist. Shaved head with a thick braided topknot and a fitted bronze forehead guard. Thick muscular legs with leather knee wraps and reinforced Andean sandals. Fierce, intimidating human face with a jawline scar, looking straight forward, mouth closed. Both arms angled down at 45 degrees, empty open hands with all five fingers spread and clearly visible. Feet firmly planted. Stylized semi-realistic 3D game character design, clean PBR textures, solid uniform light grey background, flat studio lighting, no shadows, no weapons in hands, no text.
```

### Espalda (`jefe_tupac_capataz_espalda.png`)
```text
Full-body character concept art, back view, same character, same outfit, perfectly symmetric A-pose, massive muscular Andean quarry overseer in his forties, Tupac the Bronze Taskmaster, heavy stocky brawler build, copper skin tone with stone dust. Thick riveted bronze backplate and leather straps over a short slate-grey sleeveless wool tunic ending above the knee. Heavy bronze gauntlets and forearm plates seen from behind, wide bronze belt with flat pouches at the back waist. Shaved head with braided topknot and bronze band seen from behind. Muscular legs with leather wraps and reinforced sandals with heel straps. Both arms angled down at 45 degrees, empty open hands with all five fingers spread and clearly visible from behind. Feet firmly planted. Stylized semi-realistic 3D game character design, clean PBR textures, solid uniform light grey background, flat studio lighting, no shadows, no weapons, no text.
```

---

## 3. APO RUMI — EL ACAPARADOR DE LAS AGUAS (Jefe Misión 3 · Terrazas y Acueductos)
- **Silueta:** Alta, monolítica y acorazada con placas de piedra tallada y turquesa.
- **Color dominante:** Azul pizarra, turquesa andina y piedra gris.

### Frente (`jefe_apo_rumi_frente.png`)
```text
Full-body character concept art, front view, perfectly symmetric A-pose, tall imposing Andean nobleman warrior in his fifties, Apo Rumi the Water Hoarder, broad monolithic posture, 7.5 heads tall realistic proportions, copper skin tone. Deep slate-blue sleeveless tunic with carved grey stone and turquoise inlaid chest armor fitted flat to the torso, patterned woven belt with spiral water motifs ending above the knee. Carved stone and leather bracers on forearms, short fitted ceremonial collar with turquoise beads (no loose cloak). Long dark grey-streaked hair tied neatly behind the neck under a carved stone diadem. Bare lower legs with woven ankle bands and leather sandals. Cold, calculating, aristocratic Andean face looking straight forward, mouth closed. Both arms angled down at 45 degrees, empty open hands with all five fingers spread and clearly visible. Feet firmly planted. Stylized semi-realistic 3D game character design, clean PBR textures, solid uniform light grey background, flat studio lighting, no shadows, no weapons, no text.
```

### Espalda (`jefe_apo_rumi_espalda.png`)
```text
Full-body character concept art, back view, same character, same outfit, perfectly symmetric A-pose, tall imposing Andean nobleman warrior in his fifties, Apo Rumi the Water Hoarder, 7.5 heads tall realistic proportions. Deep slate-blue sleeveless tunic seen from behind with carved stone back harness and turquoise inlays, patterned woven belt with spiral water motifs. Long dark grey-streaked hair tied neatly down the upper back under a carved stone diadem. Carved stone and leather forearm bracers, woven ankle bands and leather sandals seen from behind. Both arms angled down at 45 degrees, empty open hands with all five fingers spread and clearly visible from behind. Feet firmly planted. Stylized semi-realistic 3D game character design, clean PBR textures, solid uniform light grey background, flat studio lighting, no shadows, no weapons, no text.
```

---

## 4. MAMA CHURI — LA ALQUIMISTA DEL ORO SOLAR (Jefe Misión 4 · Palacio Alquímico)
- **Silueta:** Esbelta, ágil y letal (sacerdotisa-guerrera alquímica sin túnicas largas que impidan el rigging de piernas).
- **Color dominante:** Púrpura oscuro, oro bruñido y verde malaquita.

### Frente (`jefe_mama_churi_frente.png`)
```text
Full-body character concept art, front view, perfectly symmetric A-pose, agile Andean warrior-alchemist woman in her thirties, Mama Churi the Sun Alchemist, athletic martial artist build, 7 heads tall realistic proportions, warm copper skin tone with gold ritual paint lines on cheeks. Fitted dark purple and black sleeveless combat tunic ending well above the knee for full leg mobility, ornate hammered gold and green malachite breastplate fitted flat to the chest, woven belt with small flat metal alchemy vials strapped tightly around the hips. Gold and leather forearm bracers, shin wraps, Andean leather sandals. Braided dark hair coiled tightly into a high crown with a small gold crescent ornament. Sharp, intense, focused face looking straight forward, mouth closed. Both arms angled down at 45 degrees, empty open hands with all five fingers spread and clearly visible. Feet firmly planted. Stylized semi-realistic 3D game character design, clean PBR textures, solid uniform light grey background, flat studio lighting, no shadows, no weapons, no text.
```

### Espalda (`jefe_mama_churi_espalda.png`)
```text
Full-body character concept art, back view, same character, same outfit, perfectly symmetric A-pose, agile Andean warrior-alchemist woman in her thirties, Mama Churi the Sun Alchemist, athletic martial artist build. Fitted dark purple and black sleeveless combat tunic ending well above the knee seen from behind, gold and leather back straps holding the breastplate, woven belt with small flat metal alchemy vials strapped around the back waist. Braided dark hair coiled tightly into a high crown with gold ornament seen from behind. Gold and leather forearm bracers, shin wraps and sandals with heel straps. Both arms angled down at 45 degrees, empty open hands with all five fingers spread and clearly visible from behind. Feet firmly planted. Stylized semi-realistic 3D game character design, clean PBR textures, solid uniform light grey background, flat studio lighting, no shadows, no weapons, no text.
```
