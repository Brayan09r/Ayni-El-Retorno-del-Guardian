# Prompts de Concept Art - Rivales Nivel 1 (`v0.18.1`)

> **Estado de Producción 3D en `main` (`v0.18.1`):** Todos los arquetipos del Nivel 1 completaron el pipeline **Láminas A-pose ➔ Tripo3D PBR ➔ Mixamo Humanoid ➔ Prefab Unity** (`Rastreador_Rigged.fbx`, `Saqueador_Rigged.fbx`, `Guardia_Rigged.fbx`, `CazadorElite_Rigged.fbx`), cuentan con controladores dedicados dotados de **11 animaciones de ataque variadas** (`Light_Punch_1_L`..`4_R`, `Heavy_Overhand`, `Heavy_Elbow`, `Heavy_Uppercut`, `Heavy_Headbutt`, `Heavy_FrontKick`, `RumiMaki_HeavyKick`, `Shove_Push`), rutinas ambientales (`AyniRivalAmbient`), patrullas de camino (`AyniRoadPatrols`) y estado **Segundo Aliento (*FURIOSO*)**. En la carpeta figura además `rival_3_guardia_frente.png`/`espalda.png` como copia de referencia junto a `rival_3_guardia_tambo_*`.

| Arquetipo | Kancha | Malla 3D y Prefab Activos | Rol Especial en `v0.18.1` |
| :--- | :---: | :--- | :--- |
| **1. Rastreador** | `K1` · Puesto de Chasquis | `Rastreador_Rigged.fbx` · `Rival_1_Rastreador.prefab` | Patrullero base y mensajero fugitivo en [`AyniQuipuChase`](../../Assets/Scripts/World/AyniQuipuChase.cs) con quipu visible. |
| **2. Saqueador** | `K2` · Kancha de los Tejedores | `Saqueador_Rigged.fbx` · `Rival_2_Saqueador.prefab` | Saqueadores y refuerzos que atrancan la casa en llamas (`AyniWeaversFire`, cuenta atrás `55 s`). |
| **3. Guardia (y Capitán del Tambo)** | `K3` · Tambo del Camino | `Guardia_Rigged.fbx` · `Rival_3_Guardia.prefab` | Escoltas de patrulla (`AyniRoadPatrols`) y plantilla visual base del **Capitán del Tambo** (`AyniTamboCaptain`: penacho rojo y disco de oro generados por código, `240 HP`, `150` postura, `+15%` daño y mini Juicio Ayni). |
| **4. Cazador de Élite** | `K4` · Portada del Cazador | `CazadorElite_Rigged.fbx` · `Rival_4_CazadorElite.prefab` | Custodios de las jaulas de fauna (`AyniCaptiveCages`, `-1` si perdonas al Capitán) y refuerzos de Amaru en Fase 2. |

---

## 1. RASTREADOR (K1 · Puesto de Chasquis)
- **Silueta**: Delgada y ágil (tipo chasqui).
- **Color dominante**: Gris ceniza.

### Frente (`rival_1_rastreador_frente.png`)
```
Full-body character concept art, front view, perfectly symmetric A-pose, young lean Andean man, former Inca chasqui runner turned poacher scout, wiry athletic build, 7 heads tall realistic human proportions, copper skin tone. Short dark hair with a simple rustic woven headband and one single short thick feather. Short sleeveless ash-grey wool tunic ending well above the knee, tied with a simple rope belt. A woven woolen sling coiled tightly flat around the waist. Small green serpent symbol painted on upper arm, soot and ash smudges on arms and legs. Bare legs, rustic Andean leather sandals (ojotas). Tired, serious, dignified human face, looking straight forward, mouth closed. Both arms angled down at 45 degrees, empty open hands with all five fingers spread and clearly visible. Feet firmly planted and fully visible. No orange, no terracotta clothing. Stylized semi-realistic 3D game character design matching reference art style, clean PBR textures, clean readable silhouette. Solid uniform plain light grey background, flat studio lighting, no ground shadows, no cast shadows, no rim light, no weapons, no text, no frame.
```

### Espalda (`rival_1_rastreador_espalda.png`)
```
Full-body character concept art, back view, same character, same outfit, perfectly symmetric A-pose, young lean Andean man, former Inca chasqui runner turned poacher scout, wiry athletic build, 7 heads tall realistic human proportions, copper skin tone. Short dark hair from behind with a simple rustic woven headband and one single short thick feather visible. Short sleeveless ash-grey wool tunic ending well above the knee, tied with a simple rope belt knotted at the back. A woven woolen sling coiled tightly flat around the waist. Back of the arms with soot and ash smudges, bare legs from behind with soot smudges, rustic Andean leather sandals (ojotas) seen from behind with heel straps. Both arms angled down at 45 degrees, empty open hands with all five fingers spread and clearly visible from the back. Back of head and neck visible. No orange, no terracotta clothing. Stylized semi-realistic 3D game character design matching reference art style, clean PBR textures, clean readable silhouette. Solid uniform plain light grey background, flat studio lighting, no ground shadows, no cast shadows, no rim light, no weapons, no text, no frame.
```

---

## 2. SAQUEADOR (K2 · Kancha de los Tejedores)
- **Silueta**: Ancha y baja (robusto, centro de gravedad bajo).
- **Color dominante**: Rojo oscuro (faja tejida robada) sobre túnica carbón.

### Frente (`rival_2_saqueador_frente.png`)
```
Full-body character concept art, front view, perfectly symmetric A-pose, stocky Andean man in his thirties, looter poacher, wide broad shoulders, low center of gravity, realistic human proportions, copper skin tone. A stolen dark red woven patterned sash wrapped tight across the chest over a short charcoal-grey tunic ending well above the knee. Cloth strips wrapped tightly around forearms. Dark hair tied in a neat low knot. Small stone hatchet tied flat against the belt at the hip. Green serpent painted across the chest, soot and ash stains on hands and shins, scarred weathered cheek, rustic leather sandals (ojotas). Wary, gritty, dignified human face, looking forward, mouth closed. Both arms angled down at 45 degrees, empty open hands with all five fingers spread and clearly visible. Feet firmly planted and visible. No orange, no terracotta. Matching the stylized semi-realistic 3D game character design of reference image, clean PBR textures, plain solid light grey background, flat even studio lighting, no cast shadows, no ground shadow, no weapons in hands, no text, no frame.
```

### Espalda (`rival_2_saqueador_espalda.png`)
```
Full-body character concept art, back view, same character, same outfit, perfectly symmetric A-pose, stocky Andean man in his thirties, looter poacher, wide broad shoulders, low center of gravity, realistic human proportions, copper skin tone. Dark hair tied in a neat low knot seen from behind. A stolen dark red woven patterned sash wrapped tight across the chest and over the back over a short charcoal-grey tunic ending well above the knee. Cloth strips wrapped tightly around forearms. Small stone hatchet tied flat against the belt at the hip visible from behind. Soot and ash stains on back of hands and calves, rustic leather sandals (ojotas) with heel straps. Both arms angled down at 45 degrees, empty open hands with all five fingers spread and clearly visible from behind. Feet firmly planted and visible. No orange, no terracotta. Matching the stylized semi-realistic 3D game character design of reference image, clean PBR textures, plain solid light grey background, flat even studio lighting, no cast shadows, no ground shadow, no weapons in hands, no text, no frame.
```

---

## 3. GUARDIA DEL TAMBO (K3 · Tambo del Camino)
- **Silueta**: Grande y pesada (porte imponente de guerrero corpulento).
- **Color dominante**: Crudo (chaleco acolchado) y negro (túnica inferior).

### Frente (`rival_3_guardia_tambo_frente.png`)
```
Full-body character concept art, front view, perfectly symmetric A-pose, large heavy-set Andean warrior guard, broad thick build, realistic human proportions, copper skin tone. Fitted quilted off-white cotton armor vest worn over a short black wool tunic ending well above the knee. Close-fitting padded cloth Andean helmet with a small short crest. Slim wooden and leather forearm guards. Broad shoulders without bulky shoulder pads. Thick muscular legs, cloth wrapped shins, rustic leather sandals (ojotas). A distinct green serpent symbol painted cleanly on the front of the off-white quilted vest, ash and soot stains on clothes and skin. Stern weathered dignified human face, looking forward, mouth closed. Both arms angled down at 45 degrees, empty open hands with all five fingers spread and clearly visible. Feet firmly planted and visible. No orange, no terracotta. Matching the stylized semi-realistic 3D game character design of reference image, clean PBR textures, plain solid light grey background, flat even studio lighting, no cast shadows, no ground shadow, no weapons, no text, no frame.
```

### Espalda (`rival_3_guardia_tambo_espalda.png`)
```
Full-body character concept art, back view, same character, same outfit, perfectly symmetric A-pose, large heavy-set Andean warrior guard, broad thick build, realistic human proportions, copper skin tone. Fitted quilted off-white cotton armor vest seen from behind, laced or tied at the back, over a short black wool tunic ending well above the knee. Close-fitting padded cloth Andean helmet seen from behind with neck flap and short crest. Slim wooden and leather forearm guards. Broad shoulders without shoulder pads. Thick muscular legs, cloth wrapped shins seen from behind, rustic leather sandals (ojotas) with heel straps. Ash and soot stains on clothes and skin. Both arms angled down at 45 degrees, empty open hands with all five fingers spread and clearly visible from behind. Feet firmly planted and visible. No orange, no terracotta. Matching the stylized semi-realistic 3D game character design of reference image, clean PBR textures, plain solid light grey background, flat even studio lighting, no cast shadows, no ground shadow, no weapons, no text, no frame.
```

---

## 4. CAZADOR DE ÉLITE (K4 · Portada del Cazador)
- **Silueta**: Alta y atlética (cazador de selva/montaña de gran envergadura).
- **Color dominante**: Verde bosque oscuro y piel de jaguar.

### Frente (`rival_4_cazador_elite_frente.png`)
```
Full-body character concept art, front view, perfectly symmetric A-pose, elite Amazonian-Andean hunter, tall athletic muscular man, 7.5 heads tall realistic proportions, copper skin tone. Jaguar pelt fur fitted tightly across one shoulder and chest (no loose cape). Short dark forest-green kilt ending well above the knee with a rustic woven patterned belt. A small compact dart quiver strapped flat against the back hip. Hair tied in a high top knot with two short thick green feathers. Green serpent ceremonial warpaint painted cleanly across the eyes and nose. Simple bone necklace worn tight around the neck. Leather bracers on forearms, woven leg bands just below knees, barefoot with visible toes and feet planted. Calm, disciplined, intimidating human face, looking forward, mouth closed. Both arms angled down at 45 degrees, empty open hands with all five fingers spread and clearly visible. No orange, no terracotta. Matching the stylized semi-realistic 3D game character design of reference image, clean PBR textures, plain solid light grey background, flat even studio lighting, no cast shadows, no ground shadow, no weapons in hands, no text, no frame.
```

### Espalda (`rival_4_cazador_elite_espalda.png`)
```
Full-body character concept art, back view, same character, same outfit, perfectly symmetric A-pose, elite Amazonian-Andean hunter, tall athletic muscular man, 7.5 heads tall realistic proportions, copper skin tone. Jaguar pelt fur fitted tightly over the right shoulder with harness strap across the back (no loose cape). Short dark forest-green kilt ending well above the knee with a woven patterned belt. A small compact dart quiver strapped flat against the back hip. Hair tied in a high top knot seen from behind with two short thick green feathers. Bone necklace band around neck visible from behind. Leather bracers on forearms, woven leg bands just below knees, barefoot with visible heels and feet planted. Both arms angled down at 45 degrees, empty open hands with all five fingers spread and clearly visible from behind. No orange, no terracotta. Matching the stylized semi-realistic 3D game character design of reference image, clean PBR textures, plain solid light grey background, flat even studio lighting, no cast shadows, no ground shadow, no weapons in hands, no text, no frame.
```
