# 📦 CATÁLOGO DE RECURSOS MULTIMEDIA, AUDIO Y LICENCIAS
# 🌄 AYNI: EL RETORNO DEL GUARDIÁN (`v0.18.1`)

> **Inventario Técnico de Activos 3D, Animaciones, Audio Procedural, Voces, Shaders, Tipografías, Fauna y Auditoría de Licencias**  
> **Motor:** Unity 6 (`6000.3.23f1`) · **Trazabilidad Legal:** Origen, autoría y licencia verificados fila por fila

---

## 📌 1. RESUMEN DE ACTIVOS Y ESTADO DE LICENCIAMIENTO

El repositorio de **AYNI: El Retorno del Guardián** documenta el origen técnico y la licencia de cada categoría de activos integrados. Los sistemas centrales de audio, voces en dominio público/CC-BY, shaders, arquitectura incaica, fauna low-poly y animaciones tácticas son de producción propia o síntesis por código, mientras que los modelos externos, fuentes tipográficas y música Suno registran su licencia específica o estado de verificación:

| Categoría de Recurso | Ruta Real en el Proyecto | Cantidad | Origen, Autoría y Licencia Verificada |
| :--- | :--- | :---: | :--- |
| **Modelos 3D de Personajes (`.fbx`)** | `Assets/Art/Characters/` | 8 riggeados (+2 base) | Láminas A-pose propias + **Tripo3D** + Auto-rig en **Adobe Mixamo** (incluye `Yari_Aged_Rigged.fbx` y `GeneralSayri_Rigged.fbx`) |
| **Prefabs de Yari Maduro, Rivales y Sayri (`.prefab`)** | `Assets/Prefabs/` | 6 | Generados en Editor con [`AyniRivalSetup.cs`](Assets/Editor/AyniRivalSetup.cs), [`AyniAmaruSetup.cs`](Assets/Editor/AyniAmaruSetup.cs) y [`AyniYariAgedSetup.cs`](Assets/Editor/AyniYariAgedSetup.cs) |
| **Fauna 3D Animada del Antisuyo (`.fbx` + prefabs)** | `Assets/Art/Fauna/` + `Assets/Resources/Fauna/` | 4 especies | Cóndor, Llama, Vicuña y Vizcacha riggeados y configurados con [`AyniFauna3DSetup.cs`](Assets/Editor/AyniFauna3DSetup.cs) (sustituye en ejecución a las estatuas de `Llama.obj` vía `AyniStaticLlamaSwap`) |
| **Fauna en Escena (Llama y Puma Tripo)** | `Assets/Art/Animals/Llama.obj`, `Assets/Art/Animals/PumaTripo/Puma_Tripo.fbx` | 2 mallas | Puma: GLB de Tripo proporcionado por Junior, optimizado a 18,000 triángulos y animado en Blender. Llama estática: reemplazada al iniciar por `Fauna_Llama.prefab`; procedencia original aún en auditoría |
| **Fauna Andina Procedural (Cóndor, Llama, Alpaca, Vicuña, Vizcacha y Zorro)** | `Assets/Scripts/World/Fauna/` + [`AyniFaunaSetup.cs`](Assets/Editor/AyniFaunaSetup.cs) | 6 especies · 39 en escena | **Producción propia** generada por código con primitivas low-poly y materiales URP compartidos (respaldo independiente de mallas externas). Ver [`FAUNA_ANDINA.md`](FAUNA_ANDINA.md) |
| **Paquete Auxiliar de Animales** | `Assets/ithappy/Animals_FREE/` | Paquete 3D | *Animals FREE* por **ithappy** (Unity Asset Store Standard EULA; presente en repo, no usado para pumas ni rebaños de la aldea) |
| **Animaciones de Combate y Locomoción (`.fbx`)** | `Assets/Art/Characters/Animations/` | 45 | **Adobe Mixamo** (Esqueleto Humanoid, 30 fps; incluye 11 clips de ataque variados para enemigos y `Sayri_Walk.fbx`) |
| **Animaciones Procedurales (`.anim`)** | `Assets/Art/Characters/Animations/Generadas/` | 11 | Producción propia sintetizada por código en [`AyniAnimationForge.cs`](Assets/Editor/AyniAnimationForge.cs) |
| **Efectos de Sonido y Fauna (`.wav`)** | `Assets/Resources/AyniAudio/` | 45 | Producción propia por síntesis matemática en Python ([`generar_sfx.py`](Herramientas/Audio/generar_sfx.py): 42 base + 3 de fauna) |
| **Gritos de Esfuerzo y Dolor (`.wav`)** | `Assets/Resources/AyniAudio/esfuerzo_*`, `dolor_*` | 11 | Síntesis formántica propia ([`generar_esfuerzos.py`](Herramientas/Audio/generar_esfuerzos.py)); desactivados por defecto (`CombatFeedback.GruntsEnabled = false`) |
| **Música del Nivel 1 (`.mp3`)** | `Assets/Resources/AyniAudio/musica_*.mp3` | 3 | Generada con **Suno** por Benn Julius (plan gratuito: uso no comercial válido para el proyecto académico). Pistas: exploración, combate y Amaru (`AyniLevelMusic.cs`) |
| **Voces de Subtítulos (`.ogg`)** | `Assets/Resources/AyniVoces/` | 96 | Síntesis con **Piper** (rhasspy/piper, MIT) desde [`voces_guion.txt`](Herramientas/Audio/voces_guion.txt) vía [`generar_voces.py`](Herramientas/Audio/generar_voces.py): `es-carlfm-x-low` (**dominio público**) y `es-mls_10246-low` (**CC BY 4.0**, requiere crédito) |
| **Shaders Gráficos URP (`.shader`)** | `Assets/Shaders/` | 6 | Producción propia escrita a medida en **HLSL / ShaderLab** |
| **Iluminación Ceremonial y Selva Quemada** | Escena / [`AyniLightingSetup.cs`](Assets/Editor/AyniLightingSetup.cs) / [`AyniBurntForest.cs`](Assets/Editor/AyniBurntForest.cs) | 24 + 5 + 6 + Selva | Producción propia procedural (24 antorchas, 5 fogatas, 6 rayos solares volumétricos y malla combinada `Selva_Mallas.asset`) |
| **Arquitectura Inca, Misiones y Vegetación** | Procedural en Escena / Runtime | 4 Kanchas + Camino | Producción propia ([`AyniVillageBuilder.cs`](Assets/Editor/AyniVillageBuilder.cs), [`AyniReforestation.cs`](Assets/Scripts/Story/AyniReforestation.cs) y props de kanchas/ofrendas) |
| **Infografías y Arte Conceptual (`.jpg`/`.png`)** | `Assets/Art/GDD_Art/`, `Controls_Art/`, `ConceptArt/` | 31 | Ilustraciones conceptuales propias asistidas por IA para GDD (`12`), controles (`6`) y láminas A-pose de rivales y jefes (`13`) |

### 1.1. Propiedades Expuestas en los 6 Shaders URP (`Assets/Shaders/`)

| Shader URP | Ruta | Propiedades y Valores Base Verificados (`Properties`) |
| :--- | :--- | :--- |
| **`Ayni/Terreno Andino`** | [`AyniTerrenoAndino.shader`](Assets/Shaders/AyniTerrenoAndino.shader) | Máscaras `_MaskRock`, `_MaskGrass`, `_MaskPaths`, `_AyniControl` (`R/G/B`), `_AyniControl2` (`R` andenes); repeticiones (`250`/`90`/`30`/`50`), `_GroundBias = 0.115`, roca triplanar (`_RockWorldScale = 9`, `_SlopeStart = 0.30`, `_SlopeEnd = 0.44`, `_StrataStrength = 0.28`, `_StrataScale = 1.3`), calzada y andenes (`_Paved = 1`, `_PaveSize = 1.15` sobrescrito a `0.6`, `_WallRow = 0.7`, `_WallStone = 0.95`), `_Metallic = 0.12`, `_Smoothness = 0.32`. |
| **`Ayni/Muro Inca`** | [`AyniMuroInca.shader`](Assets/Shaders/AyniMuroInca.shader) | `_StoneColor`, `_StoneColorB`, `_MortarColor`, `_MossColor`; dimensiones reales `_StoneLength = 0.42`, `_StoneHeight = 0.26`, `_Joint = 0.075`, `_Fine` (`0` pirca / `1` sillería), `_Bulge = 0.75`, `_Moss = 0.35`, `_Smoothness = 0.08`, `_Solid` (`0`/`1` dinteles). |
| **`Ayni/Rayos de Sol`** | [`AyniRayosSol.shader`](Assets/Shaders/AyniRayosSol.shader) | `_Color`, `_Intensity = 0.42`, `_RayScale = 6.5`, `_Speed = 0.35`, `_SoftDistance = 4.0`, `_EdgeFade = 0.25`, `_Seed`. |
| **`Ayni/Agua Quebrada`** | [`AyniAguaQuebrada.shader`](Assets/Shaders/AyniAguaQuebrada.shader) | `_DeepColor`, `_ShallowColor`, `_SkyColor`, `_Alpha = 0.86`, `_WaveScale = 1.6`, `_WaveStrength = 0.18`, `_FlowSpeed = 0.6`, `_FlowDir = (0.2, -1)`, `_SunGloss = 180`. |
| **`Ayni/Niebla`** | [`AyniNiebla.shader`](Assets/Shaders/AyniNiebla.shader) | `_Color`, `_Density = 0.55`, `_Scale = 38`, `_Speed = 0.6`, `_SoftDistance = 5`, `_Seed`. |
| **`Ayni/Montanas Lejanas`** | [`AyniMontanasLejanas.shader`](Assets/Shaders/AyniMontanasLejanas.shader) | `_RockColor`, `_RockColor2`, `_SnowColor`, `_HazeLow = 0.86`, `_HazeHigh = 0.30`, `_HazeHeight = 380`, `_HazeColor`, `_HazeFogMix = 0.45`. |

---

## 🧍 2. CATÁLOGO DE MODELOS 3D, PREFABS DE PERSONAJES Y FAUNA

Todos los personajes humanos utilizan configuración **Humanoid Avatar** en Unity con texturas **PBR (Diffuse, Normal, MetallicRoughness/Smoothness)**:

| Personaje / Entidad | Ruta Real del Activo en el Repositorio | Rol en el Juego | Origen y Estado de Licencia |
| :--- | :--- | :--- | :--- |
| **Yari (Joven · 20–35 años)** | `Assets/Art/Characters/Yari_Rigged.fbx` + `M_Yari_PBR.mat` | Protagonista base jugable (`Visual_Yari_3D`) | Lámina propia + Tripo3D + Mixamo (Propio) |
| **Yari Maduro (+10 años · ≥ 36 años)** | `Assets/Art/Characters/Yari_Aged_Rigged.fbx` + `Assets/Prefabs/Yari_Aged.prefab` + `M_Yari_Aged_PBR.mat` | Modelo alternativo activado automáticamente por `AyniAgingSystem` (`v0.10.0`) | GLB texturizado Tripo (`yari_aged_10_years.glb`) + auto-rig Mixamo (Propio) |
| **Amaru el Cazador** | `Assets/Art/Characters/Amaru_Rigged.fbx` (`1.80–1.92 m`) | Jefe del Nivel 1 (acecho en camino, estribo y 2 Fases + Cerbatana) | Lámina propia + Tripo3D + Mixamo (Propio) |
| **General Sayri (El Usurpador)** | `Assets/Art/Characters/GeneralSayri_Rigged.fbx` (`2.15 m`) + `Assets/Prefabs/General_Sayri.prefab` | Antagonista en el puente del prólogo (`083d2e0`) y Jefe Final | `ConceptArt/Jefes_y_Prologo/jefe_general_sayri_*.png` + **Tripo3D** (PBR) + **Mixamo** (`Sayri_Walk.fbx`) |
| **Rastreador (`K1`)** | `Assets/Prefabs/Rival_1_Rastreador.prefab` (`1.78 m`) | Rival ágil del Puesto de Chasquis y corredor del quipu (`AyniQuipuChase`) | `ConceptArt/Rivales/` + Tripo3D + Mixamo (Propio) |
| **Saqueador (`K2`)** | `Assets/Prefabs/Rival_2_Saqueador.prefab` (`1.76 m`) | Rival robusto de la Kancha de los Tejedores | `ConceptArt/Rivales/` + Tripo3D + Mixamo (Propio) |
| **Guardia del Tambo (`K3`)** | `Assets/Prefabs/Rival_3_Guardia.prefab` (`1.86 m`) | Rival defensivo y plantilla visual del Capitán del Tambo (`AyniTamboCaptain`) | `ConceptArt/Rivales/` + Tripo3D + Mixamo (Propio) |
| **Cazador de Élite (`K4`)** | `Assets/Prefabs/Rival_4_CazadorElite.prefab` (`1.88 m`) | Rival de élite de la Portada del Cazador y refuerzos de Amaru | `ConceptArt/Rivales/` + Tripo3D + Mixamo (Propio) |
| **Fauna 3D Animada (Cóndor, Llama, Vicuña, Vizcacha)** | `Assets/Art/Fauna/*_Rigged_Animated.fbx` + `Assets/Resources/Fauna/Fauna_*.prefab` | Fauna animada en el nivel, rebaños, crías/aliados enjaulados y sustitución de estatuas | Modelos riggeados configurados en [`AyniFauna3DSetup.cs`](Assets/Editor/AyniFauna3DSetup.cs) con texturas PBR y clips propios (`Llama_Run_Galope`, `Vicuna_Run_Galope`) |
| **Llama Estática (Referencia Inicial)** | `Assets/Art/Animals/Llama.obj` + `textures/Llama_BaseColor.png` | Posiciones iniciales en pradera (`AyniStaticLlamaSwap` las reemplaza al iniciar por `Fauna_Llama.prefab`) | **⚠️ Origen externo por documentar:** pendiente confirmar autor y licencia abierta |
| **Puma Tripo** | `Assets/Art/Animals/PumaTripo/Puma_Tripo.fbx` + `Puma_Tripo_Enemigo.prefab` | Ocho pumas guardianes territoriales con manada protectora (`PumaTerritory`) | Fuente Tripo (`tripo_pbr_model_44c7fb93..._meshopt.glb`), optimizado a 18,000 triángulos; pendiente adjuntar comprobante de exportación Tripo |

### 2.1. Nota de Auditoría sobre Activos de Fauna (`Assets/Art/Animals/` y `Assets/Art/Fauna/`)
El puma anterior con archivos `.ddsc.DECA.REFERENCE` y la carpeta obsoleta `Assets/Tiger/` fueron eliminados por completo del proyecto y sustituidos por el modelo `Puma_Tripo.fbx`. Asimismo, las estatuas estáticas de `Llama.obj` son sustituidas automáticamente en tiempo de ejecución por los prefabs animados de `Assets/Resources/Fauna/` (`AyniStaticLlamaSwap`), manteniendo la fauna procedural en [`Assets/Scripts/World/Fauna/`](Assets/Scripts/World/Fauna/) como respaldo 100% libre de dependencias externas. Sigue pendiente documentar autor/licencia de `Llama.obj` y archivar los términos de exportación de Tripo para distribución comercial.

---

## 🥋 3. CATÁLOGO DE ANIMACIONES (56 CLIPS EN PERSONAJES: 45 FBX + 11 FRAGUA)

Los personajes humanoides comparten **45 clips `.fbx`** en `Assets/Art/Characters/Animations/` —que incluyen los movimientos de locomoción, guardia, esquivas, derribos, combate ligero/pesado, `Sayri_Walk.fbx` y la variedad completa de golpes para los arquetipos enemigos (`Heavy_Elbow`, `Heavy_Uppercut`, `Heavy_Headbutt`, `Heavy_FrontKick`, `Heavy_Overhand`, `Shove_Push`, `Light_Punch_1..4`)— junto con **11 clips procedurales** sintetizados en Unity. En paralelo, `Assets/Art/Fauna/` aporta los clips de vuelo, galope y salto propios de las 4 especies 3D animadas.

### 3.1. Las 11 Animaciones Sintetizadas en la Fragua ([`AyniAnimationForge.cs`](Assets/Editor/AyniAnimationForge.cs))
Todas llevan la etiqueta `SinIK` en el Animator Controller para evitar que `FootIK` y `AndeanCombatStanceModifier` deformen las piernas durante maniobras aéreas, esquivas o parkour:

| Archivo `.anim` (`Animations/Generadas/`) | Estado en el Animator | Duración | Función en Jugabilidad |
| :--- | :--- | :---: | :--- |
| `Yari_Avoid_Duck.anim` | `Avoid_Duck` | `0.44 s` | Esquiva en el sitio agachando el torso ante ataques altos. |
| `Yari_Avoid_Jump.anim` | `Avoid_Jump` / `Hunter_Leap` | `0.45 s` | Saltito en el sitio recogiendo piernas ante barridos bajos y trampas de lazo. |
| `Yari_Avoid_SwayL.anim` | `Avoid_SwayL` | `0.46 s` | Balanceo lateral izquierdo (extraído de `Dodge_Left` con guardia). |
| `Yari_Avoid_SwayR.anim` | `Avoid_SwayR` | `0.46 s` | Balanceo lateral derecho (extraído de `Dodge_Right` con guardia). |
| `Yari_Back_Kick.anim` | `Atk_BackKick` | `0.52 s` | Patada trasera directa cuando el rival elegido está a la espalda (`>115°`). |
| `Yari_Fall_Loop.anim` | `Fall_Loop` | Bucle | Caída libre en el aire al descender más de `1.2 m`. |
| `Yari_Fall_Back.anim` | `Fall_Back` | `1.40 s` | Caída dramática de espaldas hacia el abismo en el prólogo y quebrada. |
| `Yari_Land_Hard.anim` | `Land_Hard` | `0.55 s` | Aterrizaje pesado al caer desde más de `3.5 m` de altura. |
| `Gen_Roar.anim` | `Phase_Roar` | `1.80 s` | Grito de guerra de Amaru al iniciar su Segunda Fase (*"Desatado"*). |
| `Yari_Vault.anim` | `Traversal_Vault` | `0.55 s` | Salto de valla estilo Sifu con mano de apoyo sobre obstáculos bajos (`0.3–1.3 m`). |
| `Yari_Climb.anim` | `Traversal_Climb` | `0.78 s` | Trepada ágil de cornisa con agarre de manos e impulso hacia arriba (`1.3–2.4 m`). |

---

## 🔊 4. CATÁLOGO DE AUDIO SINTETIZADO, MÚSICA SUNO Y VOCES PIPER (`AyniAudio` y `AyniVoces`)

El repositorio aloja **59 archivos en `Assets/Resources/AyniAudio/`** y **96 líneas habladas en `Assets/Resources/AyniVoces/`** (verificables con `Herramientas/Audio/`):

| Categoría | Archivos Reales en `Resources/` | Script / Herramienta | Origen y Licencia |
| :--- | :--- | :--- | :--- |
| **Impactos y Combate** | `golpe_ligero_1..3.wav`, `golpe_fuerte_1..3.wav`, `remate.wav`, `swing_ligero_1..3.wav`, `swing_fuerte_1..2.wav` | `CombatFeedback.cs` / [`generar_sfx.py`](Herramientas/Audio/generar_sfx.py) | Síntesis matemática en Python (Propio, sin copyright) |
| **Defensa y Postura** | `bloqueo_1..2.wav`, `parry.wav`, `esquiva.wav`, `esquiva_mov_1..2.wav`, `postura_rota.wav` | `YariCombatController.cs` / `StructureSystem.cs` | Síntesis matemática en Python (Propio) |
| **Locomoción y Caídas** | `paso_piedra_1..4.wav`, `salto.wav`, `aterrizaje.wav`, `aterrizaje_fuerte.wav`, `caida_viento.wav`, `chapuzon.wav` | `AyniFootsteps.cs` / `YariTraversal.cs` / `AyniAbyssRescue.cs` | Síntesis matemática en Python (Propio) |
| **Dardos y Fauna** | `dardo_lanzado.wav`, `dardo_impacto.wav`, `veneno.wav`, `jaula_rota.wav`, `condor_aviso.wav`, `puma_rugido.wav` | `AmaruHunter.cs` / `AyniCaptiveCages.cs` / `AyniFreedAllies.cs` | Síntesis matemática en Python (Propio) |
| **Narrativa y Juicio** | `juicio.wav`, `ayni_perdon.wav`, `venganza.wav`, `illa_brillo.wav`, `titulo_golpe.wav` | `AyniJudgment.cs` / `IllaTalismanSystem.cs` / `AyniBossIntro.cs` | Síntesis matemática en Python (Propio) |
| **Ambiente e Interfaz** | `amb_viento.wav`, `amb_fuego.wav`, `amb_lluvia.wav`, `prologo_quena.wav`, `ui_mover.wav`, `ui_confirmar.wav` | `AyniLevelAmbience.cs` / `AyniPrologue.cs` / `MenuButtonFeedback.cs` | Síntesis matemática en Python (Propio) |
| **Gritos de Esfuerzo y Dolor** | `esfuerzo_yari_1..4.wav`, `dolor_yari_1..3.wav`, `dolor_rival_1..4.wav` | [`generar_esfuerzos.py`](Herramientas/Audio/generar_esfuerzos.py) | Síntesis formántica propia; desactivados por defecto (`GruntsEnabled = false`) |
| **Música del Nivel 1** | `musica_nivel1_exploracion.mp3`, `musica_nivel1_combate.mp3`, `musica_amaru.mp3` | `AyniLevelMusic.cs` / [`analizar_musica.py`](Herramientas/Audio/analizar_musica.py) | **Suno** (plan gratuito de Benn Julius — uso académico no comercial) |
| **Voces de Subtítulos** | `Assets/Resources/AyniVoces/v_<hash>.ogg` (`96` clips) | `AyniVoice.cs` / [`generar_voces.py`](Herramientas/Audio/generar_voces.py) | **Piper TTS** (MIT): `es-carlfm-x-low` (**Dominio Público**) y `es-mls_10246-low` (**CC BY 4.0** acreditado en créditos/docs) |

### 4.1. Perfiles Acústicos de Síntesis Piper (`generar_voces.py`)

El generador [`generar_voces.py`](Herramientas/Audio/generar_voces.py) recorta silencios largos a `PAUSA_MAX = 0.28 s`, limita la aceleración máxima a `ACELERAR_MAX = 1.3` y aplica `clave()` (FNV-1a idéntica a `AyniVoice.Key`) sobre cinco perfiles en `PERSONAJES`:

| Personaje (`PERSONAJES`) | Modelo Piper (`v0.0.2`) | `ritmo` / `ruido_w` / `tono` / `vol` | Cadena de Filtros `ffmpeg` |
| :--- | :--- | :---: | :--- |
| **`NARRADORA`** | `es-carlfm-x-low` | `1.02` / `0.5` / `1.0` / `1.0` | `lowpass=f=6500,aecho=0.85:0.5:50\|100:0.16\|0.09` |
| **`AMARU`** | `es-carlfm-x-low` | `1.08` / `0.6` / `0.86` / `1.15` | `bass=g=4:f=140,aecho=0.8:0.55:70\|140:0.2\|0.12` |
| **`CAPITAN`** | `es-carlfm-x-low` | `1.0` / `0.6` / `0.94` / `1.05` | `bass=g=2:f=160` |
| **`YARI`** | `es-carlfm-x-low` | `0.95` / `0.6` / `1.07` / `1.05` | *(sin filtro adicional)* |
| **`TEJEDORA`** | `es-mls_10246-low` | `0.6` / `0.25` / `1.06` / `1.0` | *(sin filtro adicional)* |

---

## 🖼️ 5. ACTIVOS DEL MENÚ PRINCIPAL Y TIPOGRAFÍAS (`MainMenu` y `TextMesh Pro`)

| Activo / Recurso UI | Ruta Real en el Repositorio | Origen / Autoría | Licencia aplicable |
| :--- | :--- | :--- | :--- |
| **Fondo Panorámico del Menú** | `Assets/MianMenu/fondo.jpg` | Ilustración panorámica de ciudadela y cordillera andina al amanecer generada con IA (Google Gemini, integrada en `52fb1ce` por `@JuniorEspiritu`) | Generación asistida por IA del equipo (uso académico; pendiente captura in-engine si se distribuye comercialmente) |
| **Fuente UI `JosefinSans-SemiBold SDF`** | `Assets/TextMesh Pro/Resources/Fonts & Materials/JosefinSans-SemiBold SDF.asset` | Familia tipográfica **Josefin Sans**, diseñada por **Santiago Orozco** (*Typemade* / Google Fonts) | **SIL Open Font License 1.1 (OFL)** — Uso comercial y académico libre |
| **Fuente Base `LiberationSans`** | `Assets/TextMesh Pro/Fonts/LiberationSans.ttf` | Familia **Liberation Fonts** (*Red Hat, Inc.*, incluida en TMP Essential Resources) | **SIL Open Font License 1.1 (OFL)** — Texto íntegro en [`LiberationSans - OFL.txt`](Assets/TextMesh%20Pro/Fonts/LiberationSans%20-%20OFL.txt) |
| **Sprites de Ejemplo TMP (`EmojiOne`)** | `Assets/TextMesh Pro/Sprites/EmojiOne.png` | Paquete por defecto de TextMesh Pro (*EmojiOne Attribution.txt*, no mostrado en HUD de juego) | **CC-BY 4.0** (atribución incluida en `EmojiOne Attribution.txt`) |

---

## 🎬 6. ACTIVOS DE TRÁILER, VIDEO PITCH Y POSTPRODUCCIÓN (`Trailer/` y `Herramientas/Video/`)

| Recurso / Módulo | Ruta en el Repositorio | Tecnología y Dependencias | Origen y Licencia |
| :--- | :--- | :--- | :--- |
| **Tráiler Montado del Nivel 1** | [`Trailer/Ayni_Trailer_Nivel1.mp4`](Trailer/Ayni_Trailer_Nivel1.mp4) | Video MP4 generado por código (`30 fps`, `1920×1080`) con paneles C# (`edit.py`) y pista andina sintetizada (`67.8 s`, `100 BPM`) | Producción propia del equipo |
| **Suite Python del Tráiler** | [`edit.py`](Trailer/montaje/edit.py), [`gfx.py`](Trailer/montaje/gfx.py), [`music.py`](Trailer/montaje/music.py), [`synth.py`](Trailer/montaje/synth.py) | `numpy`, `scipy`, `Pillow`, `opencv-python`, `pygments` y fuentes libres `Lora` (`OFL`), `Inter` (`OFL`) y `DejaVuSansMono` | Producción propia del equipo sobre librerías/fuentes libres |
| **Generador de Video Pitch de Feria** | [`placas_pitch.py`](Herramientas/Video/placas_pitch.py), [`montar_pitch.py`](Herramientas/Video/montar_pitch.py) *(integrados en `main` vía `e99538d`)* | Compositor `ffmpeg` + `ffprobe` + `Pillow` (`AudioRenderer` en [`AyniTrailerRunner.cs`](Assets/Editor/AyniTrailerRunner.cs)); emplea fuentes de sistema Windows (`Corbel`/`Cambria` en script local) | Producción propia (`6828933`, `65bd9e4`, fusionados en `e99538d`); migrar tipografía de placas a `JosefinSans`/`Lora` (`OFL`) para compilación multiplataforma |

---

## 📋 7. ESPECIFICACIÓN DE RECURSOS PENDIENTES PARA DISTRIBUCIÓN COMERCIAL

1. **Trazabilidad documental para distribución comercial:** Adjuntar en el repositorio el comprobante de términos de exportación de Tripo para `Puma_Tripo.fbx`, acreditar licencia abierta de `Llama.obj` (o retirarla al estar reemplazada en escena por la fauna propia), acreditar formalmente el dataset **Multilingual LibriSpeech (CC BY 4.0)** en la pantalla de créditos del juego para la voz femenina de Piper, reemplazar las 3 pistas de Suno (plan gratuito) por música bajo licencia comercial, y migrar las fuentes Windows de `placas_pitch.py` a `OFL` si se genera material promocional oficial.
2. **Niveles 2 al 5 (Producción 3D futura):** Generar e integrar los modelos riggeados de los jefes restantes (*Túpac*, *Apo Rumi* y *Mama Churi*) tomando como plantilla el flujo validado de [`AyniAmaruSetup.cs`](Assets/Editor/AyniAmaruSetup.cs) y [`AyniYariAgedSetup.cs`](Assets/Editor/AyniYariAgedSetup.cs).

---
*Catálogo de Recursos Multimedia y Auditoría de Licencias — Proyecto Ayni: El Retorno del Guardián (`v0.18.1`).*
