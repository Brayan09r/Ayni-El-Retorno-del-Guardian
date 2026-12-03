# 📘 DOCUMENTACIÓN INTEGRAL DEL PROYECTO DE VIDEOJUEGO
# 🌄 AYNI: EL RETORNO DEL GUARDIÁN (`v0.18.1`)

> **Curso:** Desarrollo de Videojuegos — Ingeniería de Sistemas  
> **Motor de Desarrollo:** Unity 6 (`6000.3.23f1`) · **Pipeline Gráfico:** Universal Render Pipeline (URP `17.3.0`)  
> **Repositorio Oficial:** [https://github.com/Brayan09r/Ayni-El-Retorno-del-Guardian](https://github.com/Brayan09r/Ayni-El-Retorno-del-Guardian)  
> **Versión Web Jugable (Unity Play):** [https://play.unity.com/en/games/66b8abca-71ca-4703-8580-d51948d2be29/ayninivel1](https://play.unity.com/en/games/66b8abca-71ca-4703-8580-d51948d2be29/ayninivel1)

---

## 📑 ÍNDICE GENERAL DE LA DOCUMENTACIÓN

1. [Resumen Ejecutivo y Ficha Técnica del Proyecto](#1-resumen-ejecutivo-y-ficha-técnica-del-proyecto)
2. [Historia, Narrativa y Fundamentación Cultural Andina](#2-historia-narrativa-y-fundamentación-cultural-andina)
3. [Diseño de Juego (GDD), Parkour y Mecánicas de Combate](#3-diseño-de-juego-gdd-parkour-y-mecánicas-de-combate)
4. [Arquitectura Técnica y de Software](#4-arquitectura-técnica-y-de-software)
5. [Diseño del Nivel 1, Aldea Inca, Iluminación, Fauna y Niveles 2–5](#5-diseño-del-nivel-1-aldea-inca-iluminación-fauna-y-niveles-25)
6. [Plan de Pruebas de Calidad (QA), Métricas y Catálogo de Recursos](#6-plan-de-pruebas-de-calidad-qa-métricas-y-catálogo-de-recursos)
7. [Conclusiones del Proyecto](#7-conclusiones-del-proyecto)

> **Documentos Especializados por Módulo en el Repositorio:**
> - 🏗️ [Arquitectura Técnica y Módulos del Sistema (`ARQUITECTURA_TECNICA.md`)](ARQUITECTURA_TECNICA.md)
> - 🦙 [Misiones y Recompensas del Nivel 1 (`MISIONES_Y_RECOMPENSAS_NIVEL_1.md`)](MISIONES_Y_RECOMPENSAS_NIVEL_1.md) · [Prólogo y Jugabilidad (`NIVEL_1_PROLOGO_Y_JUGABILIDAD.md`)](NIVEL_1_PROLOGO_Y_JUGABILIDAD.md)
> - 🧪 [Plan de Pruebas QA y Matrices de Balanceo (`PLAN_DE_PRUEBAS_QA.md`)](PLAN_DE_PRUEBAS_QA.md)
> - 🏔️ [Narrativa, Glosario Quechua y Enfoque ODS (`NARRATIVA_Y_CULTURA_ANDINA.md`)](NARRATIVA_Y_CULTURA_ANDINA.md)
> - 🦅 [Fauna Andina del Antisuyo (`FAUNA_ANDINA.md`)](FAUNA_ANDINA.md) · 🔥 [Iluminación y Atmósfera (`ILUMINACION_ANDINA.md`)](ILUMINACION_ANDINA.md)
> - 🗺️ [Diseño de Niveles 2 al 5 (`DISENO_NIVELES_2_AL_5.md`)](DISENO_NIVELES_2_AL_5.md) · 📦 [Catálogo de Recursos y Licencias (`CATALOGO_RECURSOS_Y_LICENCIAS.md`)](CATALOGO_RECURSOS_Y_LICENCIAS.md)
> - 🎬 [Tráiler, Video Pitch y Modelo de Negocio (`SISTEMA_VIDEO_PITCH_Y_TRAILER.md`)](SISTEMA_VIDEO_PITCH_Y_TRAILER.md) · 🔍 [Auditoría de Commits (`AUDITORIA_CONTRIBUCIONES_Y_COMMITS.md`)](AUDITORIA_CONTRIBUCIONES_Y_COMMITS.md)

---

## 1. RESUMEN EJECUTIVO Y FICHA TÉCNICA DEL PROYECTO

**AYNI: El Retorno del Guardián (`v0.18.1`)** es un videojuego tridimensional de acción táctica y artes marciales en tercera persona (género *Beat 'em up* táctico), inspirado en referentes contemporáneos como *Sifu* y *Sekiro: Shadows Die Twice*, ambientado en un universo andino mítico durante la época del Tawantinsuyu. Integra combate cuerpo a cuerpo basado en el arte marcial ancestral del **Rumi Maki** (*Puño de Piedra* / *Takanakuy*), parkour contextual con auto-salto en carrera, envejecimiento biológico con transición de malla 3D, un sistema de misiones de reciprocidad moral (**Ayni**), iluminación y atmósfera reactiva, fauna andina viva, música original en streaming y 96 voces sintetizadas.

| Parámetro Técnico | Especificación del Proyecto |
| :--- | :--- |
| **Título Oficial** | AYNI: El Retorno del Guardián |
| **Versión Actual** | `v0.18.1` (*Llamas del chasqui, ofrendas del camino, misiones Ayni, HUD inca, música y voces*) |
| **Género y Perspectiva** | 3D Martial Arts Beat 'em up / Acción Táctica en Tercera Persona sobre el hombro (*Over-The-Shoulder* adaptativa) |
| **Motor Gráfico y Pipeline** | Unity 6 (`6000.3.23f1`) con Universal Render Pipeline (`URP 17.3.0`) |
| **Flujo de Escenas (Build)** | Índice `0`: `Assets/MianMenu/MainMenu.unity` (`MenuController`, `MainMenuPanels`) ➔ Índice `1`: `Assets/network of paths/Scenes/SampleScene.unity` |
| **Lenguajes en Repositorio** | C# (`87.1%` — `83` scripts runtime + `41` editor), ShaderLab/HLSL (`7.0%` — `6` shaders URP), Python 3 (`3.5%` — Audio, Voces y Tráiler) |
| **Plataformas Soportadas** | PC (Windows / Linux / macOS) y Navegador Web (WebGL publicado en Unity Play) |
| **Dispositivos de Entrada** | Teclado y Ratón / Mando de Xbox con soporte de vibración háptica XInput (`AyniInput` y `AyniRumble`) |

---

## 2. HISTORIA, NARRATIVA Y FUNDAMENTACIÓN CULTURAL ANDINA

### 2.1. Sinopsis Argumental
En las altas cumbres del Tawantinsuyu, la orden de los Guardianes del Sol preservaba la armonía entre las comunidades humanas, los *Apus* (espíritus tutelares de las montañas) y la *Pachamama* (Madre Tierra) bajo la ley sagrada del **Ayni** (*"Hoy por ti, mañana por mí"*). Sin embargo, la ambición corrompió al **General Sayri**, quien traicionó al Consejo de los Amautas durante **"La Noche de las Cenizas"**, usurpando los recursos vitales de los suyus imperiales.

Durante el prólogo en el puente colgante sobre la garganta sagrada, **Yari** (20 años) enfrenta en duelo nocturno al General Sayri (`GeneralSayri_Rigged.fbx`, `2.15 m`, escoltado por su Guardia de Bronce) hasta caer arrojado al abismo por un golpe de la *Champi*. Al borde de morir, el **Talismán Sagrado "Illa"** sella un pacto visual con Yari: lo resucita cada vez que cae en combate, pero cobra años de su juventud en una cuenta ceremonial (`AyniDeathAging`) que transforma físicamente su apariencia a **Yari Maduro (`Yari_Aged_Rigged.fbx`)** al superar los 35 años. Guiado por los 630 metros del **Qhapaq Ñan**, Yari descifra mediante cuatro quipus el pasado trágico de **Amaru el Cazador** y su hermana menor **Killa**, apoya a su pueblo y decide frente al puente si responder con venganza o compasión.

### 2.2. Glosario Cultural y Terminología Quechua Aplicada
| Término Andino | Significado Histórico y Cultural | Implementación en el Videojuego |
| :--- | :--- | :--- |
| **Ayni** | Principio incaico de reciprocidad simétrica y ayuda mutua entre personas y naturaleza. | Mecánica moral de juicios y misiones del camino (`AyniPathRewards`, `AyniPurificationManager`): lo que Yari entrega regresa en el duelo final. |
| **Illa y *Hucha*** | Amuleto sagrado portador de fuerza vital (*Kamaq*) y culpa o falta ritual contraria al equilibrio. | Sistema de resurrección y envejecimiento (`IllaTalismanSystem`) + bendición/rechazo en la **Apacheta** (`AyniApacheta`). |
| **Rumi Maki / Takanakuy** | Arte marcial andino (*"Puño de Piedra"*) y duelo ritual comunitario de resolución pacífica. | Combate cuerpo a cuerpo de Yari, combos variados por arquetipo y postura procedural (`AndeanCombatStanceModifier`). |
| **Qhapaq Ñan y Kanchas** | Red vial imperial empedrada y recintos amurallados en torno a un patio central. | Calzada de 630 m con losas de `0.60 m`, 4 patios (`K1`–`K4`), **Capitán del Tambo**, patrullas y decoración ritual (*Chakana*, *Tocapu*). |
| **Quipu, Chumpi y Mullu** | Cuerdas anudadas de registro, faja tejida y concha marina roja *Spondylus* ceremonial. | Quipu robado (`AyniQuipuChase`), 4 quipus biográficos de **Killa**, regalo de tejedoras (`AyniWeaversFire`) y 6 ofrendas (`AyniOfferings`). |
| **Fauna y Flora del Antisuyo** | *Kuntur* (cóndor), pumas guardianes, llamas, alpacas, vicuñas (*Chaccu*), vizcachas, *Atoq*, queñual, ichu y cantuta. | 39 animales procedurales (`FAUNA_ANDINA.md`), modelos 3D animables (`AyniFauna3DSetup`), aliados liberados de jaulas (`K4`) y bosque renaciente (**ODS 15**). |

### 2.3. Alineación con los Objetivos de Desarrollo Sostenible (Agenda 2030)
El diseño conecta las mecánicas del jugador con impactos ecológicos y sociales verificables:
- **Nivel 1 Integral — ODS 15 (Vida de Ecosistemas Terrestres):** Proteger a los pumas guardianes (`PumaTerritory`), liberar llamas (`AyniLlamaCorral`), rescatar a la cría de puma, cóndor y vicuñas enjauladas (`AyniCaptiveCages`), consagrar ofrendas de *mullu* y perdonar a **Amaru el Cazador** en el Juicio Ayni. Al perdonarlo, llueve bajo *AmanecerAyni*, brotan queñuales, ichu y cantutas, y reverdecen los 61 árboles de obstáculos junto con toda la **Selva Quemada** de las laderas (`AyniBurntForest`).
- **Niveles 2 al 5 (Expansión Planificada):** **ODS 8 y 12** en *Canteras de Bronce* (*Túpac*) y *Palacio Alquímico* (*Mama Churi*); **ODS 6** en *Terrazas y Acueductos* (*Apo Rumi*); y **ODS 16** en el pacto de paz del *Intihuatana* junto al *General Sayri*.

---

## 3. DISEÑO DE JUEGO (GDD), PARKOUR Y MECÁNICAS DE COMBATE

### 3.1. Bucle Central y Reciprocidad del Camino (`v0.11.0`–`v0.18.1`)
El juego entrelaza travesía, combate por turnos y consecuencias duraderas en un bucle de tres fases:
1. **Exploración Viva, Obstáculos y Patrullas:** Yari avanza guiado por `AyniLevelObjectives` y rombos direccionales (`AyniHoldPrompt`) sorteando 8 obstáculos variados (`YariTraversal` con auto-salto en carrera) y 4 patrullas móviles (`AyniRoadPatrols`), mientras busca ofrendas fuera del empedrado y los cuatro quipus de Amaru en interiores.
2. **Combate Táctico en Kanchas y Misiones bajo Presión:** Los rivales aguardan visibles (`AyniRivalAmbient`), atacan por turnos (`0.70–1.15 s`) respetando `+0.42 s` tras aturdir a Yari, y alternan decisiones secundarias en tiempo real: recuperar el quipu (`K1`), soltar llamas (`K1`), abrir la puerta ardiente en `55 s` (`K2`), juzgar al Capitán del Tambo (`K3`), honrar la apacheta o abrir las tres jaulas (`K4`).
3. **Resolución y Duelo Dinámico contra Amaru:** Cada ventaja acumulada modifica la batalla en el puente (anillo verde lector de dardos, veneno reducido a la mitad, puma madre quebrando postura, cóndor avisando cada dardo, desertor menos o trampas de lazo y momento emotivo sobre *Killa*).

### 3.2. Sistema de Postura, Defensa Estilo *Sifu* y Cancelaciones
- **Estructura (`StructureSystem`):** `100 pts` en rivales comunes, `150 pts` en jefes y el Capitán del Tambo. Regenera a `18 pts/s` tras `1.2 s` sin recibir daño.
- **Desvío Perfecto (*Parry* — `0.22 s`) y Esquivas en el Sitio:** Guardia + Abajo (*Duck*, `0.45 s`), Guardia + Arriba (*Jump*, `0.45 s`) y Guardia + Izq./Der. (*Sway*, `0.36 s`) otorgan contraataque de `×1.6` de postura durante `0.8 s`. Subir la guardia o moverse tras conectar corta al instante la cola de recuperación del golpe.

### 3.3. Locomoción Fluida, Parkour y Envejecimiento Visual (`Illa` + `AyniAgingSystem`)
- **Locomoción y Cámara (`v0.10.0`–`v0.17.0`):** Inercia de `20 m/s²` / `26 m/s²`, rotación fluida al correr en curva sin perder velocidad, auto-salto sobre obstáculos bajos y cámara instantánea ante muros/techos (`ThirdPersonSifuCamera.Unblocked`).
- **Envejecimiento (`20–75` años) y Protección:** Al superar **35 años**, `AyniAgingSystem` reemplaza visualmente a Yari joven (`Yari_Rigged`) por **Yari Maduro (`Yari_Aged_Rigged`)**, aumentando su pegada espiritual (`1.25×` / `1.60×`) mientras cae su salud (`85 HP` / `60 HP`). La *Bendición del Apu* evita cobrar años en la siguiente caída (`ProtectedFalls`), y liberar vicuñas (`+2`) o consagrar tres ofrendas (`+1`) devuelve años perdidos.

### 3.4. Esquema Unificado de Controles (`v0.18.1`)
| Acción del Jugador | Teclado y Ratón (PC) | Mando de Xbox | Comportamiento Técnico |
| :--- | :--- | :--- | :--- |
| **Moverse / Correr / Sprint** | `W` `A` `S` `D` + `Shift Izq.` | Stick Izq. + `RT` / `L3` | Inercia física, giro fluido en curva y cadencia adaptada al terreno. |
| **Parkour Contextual / Auto-salto** | `Espacio` (también corriendo) | Botón `A` | `YariTraversal`: salta obstáculos (`0.3–1.3 m`), trepa cornisas (`1.3–2.4 m`) y salta huecos (`3.6 m`). |
| **Agacharse / Sigilo** | `C` o `Ctrl Izq.` | Botón `B` | Reduce cápsula de colisión (`2.0 m` ➔ `1.15 m`). |
| **Guardia, *Parry* y Esquivas** | `Clic Der.` / `G` + `S`·`W`·`A`·`D` | `LB` + Stick (`↓`/`↑`/`← →`) | Planta los pies, corta recuperación tras golpear, desvía (`0.22 s`) y esquiva en el sitio. |
| **Ataques Rumi Maki y Blanco** | `Clic Izq.`, `Q`/`E`, `Tab` | `X`, `Y`, `RB` / `R3` | Combos de 4 golpes, pesados de ruptura, patada trasera (`>115°`) y *Lock-On*. |
| **Interactuar (Misiones del Camino)** | Mantener `V` | Mantener `LT` | Libera llamas y jaulas, rompe puerta en `K2`, lee quipus de Amaru, honra apacheta y ofrendas. |
| **Juicio: Venganza / Perdón Ayni** | `F` (Venganza) / `X` (Perdón) | Botón `B` / Botón `A` | Decisión moral en el Capitán del Tambo y en Amaru al `≤40%` HP. |
| **Tutorial / Ayuda HUD / Pausa** | `F1` / `H` / `Esc` | `View` / Cruceta `↑` / `Menu` | Tutorial adaptable, panel de controles ocultable y menú de pausa con volumen persistente. |

---

## 4. ARQUITECTURA TÉCNICA Y DE SOFTWARE

### 4.1. Organización en Cuatro Capas y Patrones de Ingeniería
La arquitectura de software de **AYNI: El Retorno del Guardián (`v0.18.1`)** se divide en cuatro capas funcionales bajo el espacio de nombres `Ayni.*` y el módulo `MainMenu`, sumando **83 scripts de tiempo de ejecución** y **41 herramientas de editor**:

1. **Capa de Entrada, Háptica, Voz y Estado Global (`Ayni.Core`):**
   - `AyniInput` unifica Teclado/Ratón y Mando de Xbox (`Interact` con `V`/`LT`), `AyniRumble` modula vibración háptica XInput diferenciando motores grave/agudo, `IllaTalismanSystem` gestiona edad (`20–75`), protección (`ProtectedFalls`) y rejuvenecimiento (`Rejuvenate`), y `AyniVoice` reproduce **96 diálogos doblados** desde `Resources/AyniVoces` mediante hash FNV-1a atenuando la música al `55%`.
2. **Capa de Jugador, Envejecimiento 3D, Parkour y Combate (`Ayni.Player` y `Ayni.Combat`):**
   - `YariCombatController` implementa rotación fluida en carrera sin tirones en curva, combos con cancelación de recuperación, guardia y esquivas en el sitio; `AyniAgingSystem` alterna entre `Visual_Yari_3D` y `Visual_Yari_Aged_3D` al superar 35 años; `YariTraversal` combina parkour contextual manual y auto-salto corriendo sobre obstáculos bajos; `ThirdPersonSifuCamera` evita atravesar muros o techos (`UpdateIndoor`); y `StructureSystem`, `AndeanCombatStanceModifier`, `FootIK` (`SinIK`) y `CombatFeedback` completan el sistema marcial.
3. **Capa de IA, Fauna Territorial, Misiones del Camino y Atmósfera (`Ayni.Enemy`, `Ayni.Fauna` y `Ayni.World`):**
   - `EnemyController` y `AyniRivalAmbient` coordinan rutinas previas (`Guard`, `Patrol`, `Rest`), combos diferenciados por arquetipo de 11 animaciones, turnos grupales (`0.70–1.15 s`), segundos alientos y espera tras aturdimiento (`+0.42 s`); `AmaruHunter` añade el salto atrás y 4 dardos envenenados en Fase 2; y `PumaTerritory` gestiona la defensa en manada de los 8 pumas.
   - `Ayni.World` integra misiones y mundo (`AyniQuipuChase`, `AyniLlamaCorral`, `AyniWeaversFire`, `AyniTamboCaptain`, `AyniApacheta`, `AyniCaptiveCages`, `AyniAmaruQuipus`, `AyniOfferings`, `AyniRoadPatrols`, `AyniLevelBounds`, `AyniPathRewards`, `AyniDynamicLighting`), junto con los submódulos `Atmosfera/` (5 scripts de gradación aditiva, motas y sombras de nubes) y `Fauna/` (9 scripts con 39 animales procedurales y sustitución de estatuas `AyniStaticLlamaSwap`).
4. **Capa de Arranque, Narrativa, Música e Interfaz Inca (`MainMenu`, `Ayni.Story` y `Ayni.UI`):**
   - `MainMenu.unity` (índice `0`) gestiona portada, paneles modales persistentes de Opciones y Créditos animados (`MenuController`, `MainMenuPanels`, `MenuButtonFeedback`) antes de cargar `SampleScene.unity` (índice `1`).
   - En `SampleScene`, `SifuCombatHUD` actúa como inyector en `Start()` (*Runtime Bootstrap*) ensamblando prólogo, presentación y réplicas de Amaru (`AyniBossIntro`, `AyniBossBarks`), música Suno en streaming (`AyniLevelMusic`), aliados liberados (`AyniFreedAllies`), kit visual inca (`AyniInkaUI`), pantalla ceremonial de la Illa (`AyniDeathAging`), diario de objetivos (`AyniLevelObjectives`) y fichas de recompensas (`AyniRewardsHUD`).

### 4.2. Funcionamiento de la Máquina de Estados de IA y Flujo de Duelo
- **Anticipación Ambiental y Patrullas:** Los enemigos vigilan visibles su kancha (`AyniRivalAmbient`) o patrullan por parejas el camino (`AyniRoadPatrols`) hasta detectar a Yari y emitir `OnAlert`.
- **Turnos de Grupo y Telégrafos:** Para mantener combates justos, `nextGroupAttackAt` espacia los golpes colectivos (`0.70–1.15 s`) con avisos rojos (alto) o amarillos (barrido bajo); si Yari queda aturdida en un combo, `BeginComboStep` añade `+0.42 s` de ventana defensiva.
- **Transición Multifase y Juicio Final:** Al vaciar los `380 HP` iniciales de Amaru, `PhaseTransitionRoutine` ejecuta la cinemática de 360°, recarga `460 HP`, activa `FaseDosBrasas` y dispara las ráfagas de 4 dardos (o el momento emotivo de *Killa* `-40%` postura). Al romper su postura con `≤ 40%` de vida, los rivales restantes se rinden (`StandDown`) y se resuelve el **Juicio Ayni**.

### 4.3. Resumen Modular de Scripts de Runtime (`83` Scripts C# — Detalle en `ARQUITECTURA_TECNICA.md`)
| Módulo / Espacio de Nombres | Cantidad | Componentes Principales y Función |
| :--- | :---: | :--- |
| **`Ayni.Core`** | `9` | `AyniInput`, `AyniRumble`, `IllaTalismanSystem`, `AyniPurificationManager`, `AyniVoice`, `AyniAudio`, `AyniFootsteps`, `AyniGameState`, `AyniVersion`. |
| **`Ayni.Player` / `Ayni.Combat`** | `4 + 7` | `YariCombatController`, `AyniAgingSystem`, `YariTraversal`, `ThirdPersonSifuCamera`, `StructureSystem`, `AndeanCombatStanceModifier`, `FootIK`, `AttackTimingTable`, `CombatFeedback`, `CombatTypes`, `RootMotionRelay`. |
| **`Ayni.Enemy` / `Ayni.Fauna`** | `3 + 1` | `EnemyController`, `AmaruHunter`, `AyniRivalAmbient`, `PumaTerritory`. |
| **`Ayni.Story`** | `14` | `AyniPrologue`, `AyniPrologueCast`, `AyniBossIntro`, `AyniBossBarks`, `AyniBossPhaseDirector`, `AyniHunterStalker`, `AyniHunterTraps`, `AyniFreedAllies`, `AyniJudgment`, `AyniLevelOutcome`, `AyniLevelMusic`, `AyniLevelAmbience`, `AyniReforestation`, `AyniReforestationRevival`. |
| **`MainMenu` / `Ayni.UI`** | `3 + 11` | `MenuController`, `MainMenuPanels`, `MenuButtonFeedback`, `AyniInkaUI`, `AyniDeathAging`, `SifuCombatHUD`, `AyniLevelObjectives`, `AyniHoldPrompt`, `AyniDartReadCue`, `AyniRewardsHUD`, `AyniPauseMenu`, `AyniTutorial`, `AyniScreenFX`, `AyniGamepadTester`. |
| **`Ayni.World`** (Raíz) | `17` | `AyniEncounterSite`, `AyniRoadPatrols`, `AyniLevelBounds`, `AyniQuipuChase`, `AyniLlamaCorral`, `AyniWeaversFire`, `AyniTamboCaptain`, `AyniApacheta`, `AyniCaptiveCages`, `AyniAmaruQuipus`, `AyniOfferings`, `AyniPathRewards`, `AyniVisualClone`, `AyniDynamicLighting`, `AyniFireLight`, `AyniAbyssRescue`, `AyniBurntTree`. |
| **`World/Atmosfera` / `World/Fauna`** | `5 + 9` | `AyniAtmosphereRuntime`, `AyniClimateBlend`, `AyniClimateGrade`, `AyniCloudShadows`, `AyniLightMotes`; `AyniFaunaPrimitives`, `AyniCondorModel`, `AyniCondorWings`, `AyniCondorFlight`, `AyniCamelidModel`, `AyniGrazingAnimal`, `AyniCritterModel`, `AyniVizcacha`, `AyniStaticLlamaSwap`. |

### 4.4. Pipeline de 6 Shaders HLSL en Universal Render Pipeline (URP)
1. **[`AyniTerrenoAndino.shader`](Assets/Shaders/AyniTerrenoAndino.shader):** Mapeo *Triplanar* en paredes verticales (`_RockWorldScale = 9`, `_SlopeStart = 0.30`, `_SlopeEnd = 0.44`), losas procedurales del Qhapaq Ñan calibradas a `0.60 m` (`SetPaveSize`) y sillería en andenes agrícolas mediante `_AyniControl` y `_AyniControl2`.
2. **[`AyniMuroInca.shader`](Assets/Shaders/AyniMuroInca.shader):** Mampostería parametrizada en metros reales (`_StoneLength = 0.42`, `_StoneHeight = 0.26`, `_Joint = 0.075`) con modos *Pirca* (`_Fine = 0`), *Sillería imperial* (`_Fine = 1`) y bloque único (`_Solid = 1`).
3. **[`AyniRayosSol.shader`](Assets/Shaders/AyniRayosSol.shader):** Haces solares volumétricos (`_Intensity = 0.42`, `_RayScale = 6.5`) con fundido suave por profundidad (`SampleSceneDepth`, `_SoftDistance = 4.0`).
4. **[`AyniAguaQuebrada.shader`](Assets/Shaders/AyniAguaQuebrada.shader) · [`AyniNiebla.shader`](Assets/Shaders/AyniNiebla.shader) · [`AyniMontanasLejanas.shader`](Assets/Shaders/AyniMontanasLejanas.shader):** Río de quebrada animado (`_Alpha = 0.86`, `_SunGloss = 180`), niebla volumétrica por profundidad (`_Scale = 38`, `_SoftDistance = 5`) y cordillera nevada perimetral con bruma atmosférica por altura (`_HazeHeight = 380`).

### 4.5. Puente de Agentes (`AyniAgentBridge`), Empaquetado WebGL y Pipeline Audio/Voz
- **Automatización en Editor ([`AyniAgentBridge.cs`](Assets/Editor/AyniAgentBridge.cs) y [`AyniWebBuild.cs`](Assets/Editor/AyniWebBuild.cs)):** Canal IPC por archivos en `UserSettings/AyniAgent/` (`cmd.txt`, `log.txt`, `pending.txt`) con sondeo cada `0.25 s`, reporte de hasta `25` errores `[COMPILE ERROR]`, ejecución de `9` comandos y compilación WebGL a `Builds/Web/AyniNivel1` con compresión `Gzip` (`decompressionFallback = true`), resolución `1280×720` y reducción de texturas exclusiva para WebGL (`1024 px` personajes / `2048 px` entorno).
- **Audio, Voces y Síntesis Offline ([`AyniVoice.cs`](Assets/Scripts/Core/AyniVoice.cs), [`AyniLevelMusic.cs`](Assets/Scripts/Story/AyniLevelMusic.cs) y [`Trailer/montaje/synth.py`](Trailer/montaje/synth.py)):** Doble hash FNV-1a (`2166136261u` / `16777619u`) compartido entre Unity y [`generar_voces.py`](Herramientas/Audio/generar_voces.py) (`PAUSA_MAX = 0.28 s`), atenuación musical a `0.55`, música reactiva sin fundidos cruzados (`combatRadius = 18 m`, `calmDelay = 3 s`, `breath = 2.5 s`) y síntesis física *Karplus-Strong* + aerófonos andinos a `44100 Hz` para el tráiler.

---

## 5. DISEÑO DEL NIVEL 1, ALDEA INCA, ILUMINACIÓN, FAUNA Y NIVELES 2–5

### 5.1. Las Cuatro Kanchas Incas, Obstáculos Variados y Reciprocidad del Nivel 1
A lo largo de los **630 metros** del Qhapaq Ñan (acotado lateralmente por el pasillo `AyniLevelBounds`), se distribuyen **8 obstáculos variados** (`Tronco`, `CarretaVolcada`, `TrincheraCazador`, `PortadaRuina`, `MuroCaido`, `Derrumbe`, `PilaVigas`, `Empalizada`), **4 patrullas entre tramos**, **6 ofrendas escondidas a la Pachamama**, la **Selva Quemada** (`AyniBurntForest`), **fauna viva del Antisuyo** (`5` cóndores, `22` camélidos, `10` vizcachas, `2` zorros y `8` pumas territoriales) y las **4 Kanchas Incas** detalladas en [`MISIONES_Y_RECOMPENSAS_NIVEL_1.md`](MISIONES_Y_RECOMPENSAS_NIVEL_1.md):

| Recinto Inca (`AyniEncounterSite`) | Arquetipo y Prefab Asignado | Misión Secundaria y Vínculo con Amaru |
| :--- | :--- | :--- |
| **K1 · Puesto de Chasquis** `(331, 468)` | **Rastreador** (`Rival_1_Rastreador.prefab`) | Persecución del **quipu** (`AyniDartReadCue` vs. trampas en la plaza) + corral de 3 llamas (`AyniLlamaCorral`) + Quipu 1. |
| **K2 · Kancha de los Tejedores** `(392, 388)` | **Saqueador** (`Rival_2_Saqueador.prefab`) | Casa en llamas con cuenta atrás de `55 s` para salvar a las tejedoras (*Chumpi*: mitad duración de veneno) + Quipu 2. |
| **K3 · Tambo del Camino** `(478, 434)` | **Guardia** (`Rival_3_Guardia.prefab`) + **Capitán** | Mini **Juicio Ayni** al Capitán (chicha y `-1` Cazador vs. Champi `+20%`) que condiciona la **Apacheta** (Apu vs. *Hucha*) + Quipu 3. |
| **K4 · Portada del Cazador** `(556, 519)` | **Cazador de Élite** (`Rival_4_CazadorElite.prefab`) | Liberación de cría de puma, cóndor y vicuñas enjauladas (`+2` años y aliados en Fase 2/dardos) + Quipu 4 (*Killa*). |

### 5.2. Sistema de Iluminación y Atmósfera Dinámica (`ILUMINACION_ANDINA.md`)
El escenario combina **24 antorchas en braseros**, **5 fogones exteriores**, `AyniVisualPolish` (luz de relleno y posprocesado base) y **6 rayos solares**, interpolados por `AyniDynamicLighting` y sincronizados en tiempo real con gradación aditiva de color, motas/brasas y sombras de nubes (`Assets/Scripts/World/Atmosfera/`) a lo largo de **5 climas**: *Hora Dorada*, *Combate en Kancha*, *Fase 2 de Amaru (Brasas)*, *Amanecer Sagrado (Perdón / ODS 15)* y *Ocaso de Cenizas (Venganza / Hucha)*.

### 5.3. Proyección de Misiones y Jefes (Niveles 2 al 5)
| Misión | Región / Escenario Andino | Jefe Principal | Recurso Usurpado y Enfoque ODS |
| :--- | :--- | :--- | :--- |
| **Misión 2** | Canteras de Piedra y Minas de Cobre | **Túpac el Capataz de Bronce** | Herramientas, metales del pueblo y trabajo forzado (**ODS 8 y ODS 12**). |
| **Misión 3** | Terrazas Agrícolas y Acueductos Secos | **Apo Rumi el Acaparador** | Aguas sagradas y canales de irrigación de los valles (**ODS 6**). |
| **Misión 4** | Palacio Alquímico y Cámaras Solares | **Mama Churi la Alquimista** | Oro ceremonial, ofrendas rituales y contaminación de hornos (**ODS 12**). |
| **Misión 5 (Clímax)** | Cumbre Nevada del Intihuatana (5,000 m.s.n.m.) | **General Sayri el Usurpador** | El Trono Solar y el equilibrio cósmico del Tawantinsuyu (**ODS 16**). |

---

## 6. PLAN DE PRUEBAS DE CALIDAD (QA), MÉTRICAS Y CATÁLOGO DE RECURSOS

### 6.1. Métricas de Locomoción, Inercia y Auditoría Anti-Patinaje
| Estado de Locomoción | Velocidad Base del Clip (1×) | Tope de Cadencia | Velocidad Real Medida en Play | Porcentaje de Patinaje Medido |
| :--- | :---: | :---: | :---: | :---: |
| **Caminar (Stick al 50%)** | `1.07 m/s` (Ciclo 1.17 s) | `0.70× – 1.30×` | `1.23 m/s` | **1%** (Óptimo) |
| **Correr (Stick a fondo / Teclado)** | `3.70 m/s` (Ciclo 0.53 s) | `1.05×` | `4.14 m/s` | **2% – 9%** (Óptimo) |
| **Sprint (`RT` / `L3` / `Shift`)** | `3.96 m/s` (Ciclo 0.53 s) | `1.30×` | `5.60 m/s` | **3% – 9%** (Óptimo) |
| **Caminata Agachado** | `0.95 m/s` (Ciclo 1.03 s) | `1.40×` | `1.27 m/s` | **~10%** (Aceptable) |
| **Desplazamiento Lateral (*Lock-On*)** | `3.01 m/s` / `2.37 m/s` | `1.30×` | `2.69 m/s` / `2.76 m/s` | **3% – 5%** (Óptimo) |
| **Retroceso con Rival Fijado** | `1.67 m/s` (Ciclo 0.80 s) | `1.30×` | `2.33 m/s` | **10%** (Aceptable) |

### 6.2. Matriz Resumen de QA (`29` Casos Totales en [`PLAN_DE_PRUEBAS_QA.md`](PLAN_DE_PRUEBAS_QA.md))
| Bloque / Cobertura | Módulos Verificados | Resultado Resumido (`v0.18.1`) | Estado |
| :--- | :--- | :--- | :---: |
| **`TC-01` – `TC-12` (Combate, Parkour y Clímax)** | `AyniPrologueCast`, `AyniInput`, `YariTraversal`, `YariCombatController`, `FootIK`, `AmaruHunter`, `AyniJudgment`, `AyniReforestation` | Prólogo con Sayri 3D, cancelaciones tras impacto, *Parry* (`0.22 s`), ráfagas de 4 dardos, reverdecimiento de selva quemada (**ODS 15**) y rendición de rivales. | **PASS** |
| **`TC-13` – `TC-18` (Audio, HUD, WebGL y Fauna Base)** | `AyniAudio`, `AyniPauseMenu`, `AyniWebBuild`, `AyniRumble`, `PumaTerritory`, `AyniStaticLlamaSwap` | 45 SFX sin nulos, WebGL comprimido, háptica Xbox, sustitución de llamas estáticas por animadas y defensa en manada de los 8 pumas. | **PASS** |
| **`TC-19` – `TC-20` (Menú Principal y Opciones)** | `MenuController`, `MainMenuPanels`, `MenuButtonFeedback` | Transición a `SampleScene`, persistencia de audio/resolución/pantalla completa, restablecer y créditos animados. | **PASS** |
| **`TC-21` – `TC-23` (UI Inca, Yari Maduro, Turnos y Cámara)** | `AyniInkaUI`, `AyniDeathAging`, `AyniAgingSystem`, `AyniBossIntro`, `ThirdPersonSifuCamera` | Medallón animado, cambio automático a `Yari_Aged_Rigged` (`>35` años), turnos de IA (`0.70–1.15 s`), giro fluido en carrera y cámara bajo techo. | **PASS** |
| **`TC-24` – `TC-28` (Fauna 3D, Misiones, Música, Voz y Atmósfera)** | `FAUNA_ANDINA.md`, `AyniLevelBounds`, `AyniTamboCaptain`, `AyniApacheta`, `AyniCaptiveCages`, `AyniAmaruQuipus`, `AyniOfferings`, `AyniLevelMusic`, `AyniVoice`, `Atmosfera/` | 39 animales sin patinaje, música Suno sincronizada, 96 voces Piper, atmósfera reactiva y misiones del camino *(con ajuste manual abierto `BAL-01` para el cronómetro de `55 s` en Tejedoras)*. | **PASS** / **En Revisión (`K2`)** |
| **`TC-29` (Tráiler, `AudioRenderer` y Video Pitch)** | [`AyniTrailerRunner`](Assets/Editor/AyniTrailerRunner.cs), [`Trailer/montaje/`](Trailer/montaje/edit.py), [`placas_pitch.py`](Herramientas/Video/placas_pitch.py), [`montar_pitch.py`](Herramientas/Video/montar_pitch.py) | Captura determinista `1080p` a `30 fps`, activación de `AudioRenderer` (`6828933`), `6` tomas de feria y ensamblador Python + `ffmpeg` con placas **ODS 15** y modelo de negocio (`65bd9e4`, fusionados en `main` vía `e99538d`). | **PASS** *(en `main`)* |

### 6.3. Auditoría de Commits, Video Pitch y Continuidad (`v0.19.0+`)
La auditoría histórica documentada en [`AUDITORIA_CONTRIBUCIONES_Y_COMMITS.md`](AUDITORIA_CONTRIBUCIONES_Y_COMMITS.md) parte de **`301` commits integrados en `main` al merge `e99538d`** y suma los **`13` commits de consolidación técnica y documental** hasta alcanzar **`314` commits totales** (`Brayan09r`, `RagnarLoth21` / `BennJulius`, `Antonnyy` con `53`, `JuniorEspiritu` y `Jhosue2330`, con `0` ramas externas sin fusionar). Por su parte, [`SISTEMA_VIDEO_PITCH_Y_TRAILER.md`](SISTEMA_VIDEO_PITCH_Y_TRAILER.md) formaliza el modelo comercial y educativo proyectado por el equipo (lanzamiento en **Steam** / **itch.io** a `USD 7.99` / aprox. `S/ 30`, demo gratuita WebGL en Unity Play y licencia para colegios alineada con el **ODS 15**). Finalmente, con `GIT-01` cerrado tras la integración de `feat/video-pitch`, los pendientes abiertos `BAL-01`, `PRO-01` y `ART-01` quedan estructurados en [`DISENO_NIVELES_2_AL_5.md`](DISENO_NIVELES_2_AL_5.md) junto con la extensión de la reciprocidad *Ayni* hacia *Qullasuyu, Kuntisuyu, Chinchaysuyu* e *Intihuatana*.

---

## 7. CONCLUSIONES DEL PROYECTO

1. **Arquitectura Escalable y Libre de Conflictos (`83` Scripts Runtime / `41` Editor):** La evolución de **AYNI: El Retorno del Guardián (`v0.18.1`)** desde el prototipo `v0.3.0` hasta una vertical slice completa del Nivel 1 confirma la solidez del patrón *Runtime Bootstrap* desde `SifuCombatHUD` y `AyniAtmosphereRuntime`, permitiendo sumar menú completo, envejecimiento visual 3D, diez subsistemas de misiones, música, voces y clima sin romper el trabajo paralelo sobre `SampleScene.unity`.
2. **Respuesta Táctica, Combate Justo y Locomoción Calibrada:** La combinación de `AyniAnimationForge` (`11` clips `SinIK` sobre `45` clips FBX), rotación fluida en curvas, auto-salto corriendo, resolución instantánea de cámara bajo techo, turnos grupales (`0.70–1.15 s`) y pausa tras aturdimiento (`+0.42 s`) consolida un sistema de combate exigente, legible y justo.
3. **Reciprocidad Cultural Realizada en Jugabilidad y Sostenibilidad (ODS 15):** Más allá de la elección binaria al final del duelo, las mecánicas del camino (llamas del chasqui, tejedoras, Capitán del Tambo, apacheta, jaulas de fauna, quipus de Killa y ofrendas) materializan el principio andino del **Ayni** en consecuencias concretas contra **Amaru**, respaldadas por fauna propia, **96 voces sintetizadas** y regeneración de la selva quemada del Antisuyo.
4. **Trazabilidad Técnica, Audio Propio y Hoja de Ruta Documentada:** El uso de 6 shaders HLSL a medida, 45 efectos + 11 gritos sintéticos en Python, 39 animales low-poly propios, fuentes `SIL OFL 1.1`, la auditoría del historial completo de commits y el registro explícito en [`CATALOGO_RECURSOS_Y_LICENCIAS.md`](CATALOGO_RECURSOS_Y_LICENCIAS.md) dejan definidos tanto los requisitos previos a una distribución comercial como la ruta técnica hacia los Niveles 2 al 5.

---
*Documentación Integral del Proyecto — Ayni: El Retorno del Guardián (`v0.18.1`).*
