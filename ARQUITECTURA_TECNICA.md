# 🏗️ ARQUITECTURA TÉCNICA Y DE SOFTWARE
# 🌄 AYNI: EL RETORNO DEL GUARDIÁN (`v0.18.1`)

> **Documento de Ingeniería de Software y Arquitectura de Sistemas**  
> **Motor:** Unity 6 (`6000.3.23f1`) · **Pipeline Gráfico:** Universal Render Pipeline (URP `17.3.0`) · **Lenguajes:** C# 9.0, HLSL (ShaderLab), Python 3

---

## 📌 1. VISIÓN GENERAL DE LA ARQUITECTURA

**AYNI: El Retorno del Guardián (`v0.18.1`)** implementa una arquitectura modular desacoplada basada en **Componentes orientados a Eventos (Event-Driven Component Architecture)** y **Máquinas de Estados Finitos (FSM)** bajo el espacio de nombres raíz `Ayni.*`, escalando desde los 34 scripts iniciales hasta **83 scripts de tiempo de ejecución** y **41 herramientas de editor**.

### Principios de Diseño Aplicados
1. **Auto-Ensamblaje en Tiempo de Ejecución (*Runtime Bootstrap Pattern*):** Para evitar conflictos de fusión (*merge conflicts*) sobre el archivo de la escena principal (`Assets/network of paths/Scenes/SampleScene.unity`), el componente [`SifuCombatHUD`](Assets/Scripts/UI/SifuCombatHUD.cs) actúa como inyector de dependencias en su método `Start()`, instanciando dinámicamente casi una treintena de subsistemas: prólogo (`AyniPrologue`), presentación y réplicas del jefe (`AyniBossIntro`, `AyniBossBarks`, `AyniBossPhaseDirector`), juicio y desenlace (`AyniJudgment`, `AyniLevelOutcome`), objetivos, marcas y recompensas (`AyniLevelObjectives`, `AyniHoldPrompt`, `AyniRewardsHUD`, `AyniDartReadCue`, `AyniQuipuChase`, `AyniWeaversFire`, `AyniTamboCaptain`, `AyniApacheta`, `AyniCaptiveCages`, `AyniFreedAllies`, `AyniHunterStalker`, `AyniHunterTraps`, `AyniAmaruQuipus`, `AyniLlamaCorral`, `AyniOfferings`), límites y patrullas (`AyniLevelBounds`, `AyniRoadPatrols`), música y ambiente (`AyniLevelMusic`, `AyniLevelAmbience`) y menú de pausa/tutorial (`AyniPauseMenu`, `AyniTutorial`). De manera análoga, `AyniAtmosphereRuntime` instala en caliente la gradación de color y partículas climáticas sobre cualquier escena con `Ayni_Entorno` sin alterar el menú principal.
2. **Desacoplamiento por Eventos (`System.Action`):** Los sistemas troncales ([`StructureSystem`](Assets/Scripts/Combat/StructureSystem.cs), [`IllaTalismanSystem`](Assets/Scripts/Core/IllaTalismanSystem.cs), [`AyniPurificationManager`](Assets/Scripts/Core/AyniPurificationManager.cs), [`AyniEncounterSite`](Assets/Scripts/World/AyniEncounterSite.cs) y [`AyniRivalAmbient`](Assets/Scripts/Enemy/AyniRivalAmbient.cs)) publican eventos C# puros (`OnAgeChanged`, `OnProtectedFall`, `OnAlert`, `OnJudgmentReady`, `OnCleared`) sin depender directamente de la capa de presentación ni de la narrativa.
3. **Generación Procedural de Activos (*Code-Driven Content*):** Tanto los clips de esquiva, caída y parkour ([`AyniAnimationForge`](Assets/Editor/AyniAnimationForge.cs)), la aldea inca y la selva quemada ([`AyniVillageBuilder`](Assets/Editor/AyniVillageBuilder.cs), [`AyniBurntForest`](Assets/Editor/AyniBurntForest.cs)), la iluminación de braseros y rayos solares ([`AyniLightingSetup`](Assets/Editor/AyniLightingSetup.cs)), el kit visual de UI (`AyniInkaUI`), la fauna low-poly (`AyniFaunaSetup`), el bosque renaciente ([`AyniReforestation`](Assets/Scripts/Story/AyniReforestation.cs)) y el audio procedural ([`generar_sfx.py`](Herramientas/Audio/generar_sfx.py), [`generar_esfuerzos.py`](Herramientas/Audio/generar_esfuerzos.py), [`generar_voces.py`](Herramientas/Audio/generar_voces.py)) se generan por código reproducible.

---

## 🧩 2. ESTRUCTURA DE LA ARQUITECTURA EN CUATRO CAPAS

El sistema se organiza en cuatro niveles jerárquicos claramente diferenciados:

1. **Capa 1 — Entrada, Háptica, Voz y Estado Global (`Ayni.Core`):**
   - Captura teclado, ratón y mando de Xbox en `AyniInput` (incluyendo la acción de interacción sostenida `Interact` asignada a `V` / `LT`), coordina vibración XInput en `AyniRumble`, sincroniza 96 diálogos doblados en `AyniVoice` y controla el envejecimiento, protección de caídas (`ProtectedFalls`) y rejuvenecimiento en `IllaTalismanSystem`.
2. **Capa 2 — Control del Jugador, Envejecimiento 3D, Parkour y Combate (`Ayni.Player` y `Ayni.Combat`):**
   - `YariCombatController` procesa locomoción fluida en giro sin pérdida de impulso, combos con cancelación de recuperación, guardia y esquivas; `YariTraversal` ejecuta parkour contextual manual y auto-salto al correr hacia obstáculos bajos; `AyniAgingSystem` alterna la malla de Yari joven y Yari Maduro al superar los 35 años; y `ThirdPersonSifuCamera` evita el paso a través de muros o techo adaptando el encuadre al hombro.
3. **Capa 3 — IA Enemiga, Fauna Territorial, Misiones del Camino y Atmósfera (`Ayni.Enemy`, `Ayni.Fauna` y `Ayni.World`):**
   - `EnemyController` y `AyniRivalAmbient` orquestan rutinas previas al combate, combos variados por arquetipo, turnos grupales (`0.70–1.15 s`), segundos alientos y la rendición final; `PumaTerritory` gestiona la defensa en manada de los pumas guardianes; los directores de `Ayni.World` controlan el quipu de los chasquis, el corral de llamas, las tejedoras, el capitán del tambo, la apacheta, las jaulas, los quipus de Amaru, las ofrendas y los límites del cañón; mientras `World/Atmosfera/` y `World/Fauna/` sincronizan partículas, gradación de color y 39 animales.
4. **Capa 4 — Dirección Narrativa, Música, Interfaz Inca y Arranque (`MainMenu`, `Ayni.Story` y `Ayni.UI`):**
   - `MainMenu` gestiona portada, paneles de opciones/créditos (`MainMenuPanels`) y retroalimentación táctil/sonora de botones (`MenuButtonFeedback`); `Ayni.Story` dirige el prólogo, acecho de Amaru, presentación en el puente, réplicas en duelo, música reactiva sin mezcla cruzada de tempos (`AyniLevelMusic`), aliados liberados y reforestación; y `Ayni.UI` renderiza el HUD minimalista inca (`AyniInkaUI`), la pantalla ceremonial de envejecimiento (`AyniDeathAging`), el diario de objetivos y las fichas de recompensas.

---

## 📦 3. ORGANIZACIÓN DE MÓDULOS Y SCRIPTS DE RUNTIME (`Assets/Scripts/`)

El código de tiempo de ejecución consta de **83 scripts C#** distribuidos en **MainMenu** y **9 espacios de nombres funcionales**:

### 3.1. Módulo `Ayni.Core` (9 Scripts — Sistemas Nucleares)
| Script | Responsabilidad Principal |
| :--- | :--- |
| [`AyniInput.cs`](Assets/Scripts/Core/AyniInput.cs) | Capa de abstracción de entrada que unifica Teclado/Ratón y Mando de Xbox (`LightAttack`, `HeavyAttack`, `Guard`, `Jump`, `Interact` con `V`/`LT`, `Mercy`, `Execute`), detecta en tiempo real el dispositivo (`UsingGamepad`) e inyecta entradas de prueba. |
| [`AyniRumble.cs`](Assets/Scripts/Core/AyniRumble.cs) | Sistema de vibración del mando (XInput) con perfiles diferenciados de motor grave y agudo para golpes, remates, bloqueos, desvíos, esquivas y aterrizajes pesados. |
| [`IllaTalismanSystem.cs`](Assets/Scripts/Core/IllaTalismanSystem.cs) | Gestiona edad (`20–75` años), etapas (`Youth`, `Prime`, `Elder`), multiplicadores de daño/velocidad/salud, contador de muertes, caídas protegidas por la bendición del Apu (`ProtectedFalls`, `GrantFallProtection`) y rejuvenecimiento tras liberar vicuñas o entregar tres ofrendas (`Rejuvenate`). |
| [`AyniPurificationManager.cs`](Assets/Scripts/Core/AyniPurificationManager.cs) | Singleton que evalúa el dilema moral sobre jefes o el Capitán del Tambo (`TriggerExecutionAction`): **Venganza** (`killed: true`) o **Perdón Ayni** (`killed: false`, con reducción de `deathCounter`). |
| [`AyniVoice.cs`](Assets/Scripts/Core/AyniVoice.cs) | Reproduce en `AyniScreenFX.Caption` las **96 líneas habladas** desde `Resources/AyniVoces/v_<hash>.ogg` usando hash FNV-1a de 32 bits sobre texto normalizado (ignorando etiquetas e indicaciones de tecla entre corchetes `[V]`/`[LT]`) y atenúa la música al `55%` mientras alguien habla. |
| [`AyniAudio.cs`](Assets/Scripts/Core/AyniAudio.cs) | Motor de sonido sin dependencias externas; carga los clips `.wav` de `Resources/AyniAudio/`, aplica variación de tono, espacialización 3D, `Duck()` temporal para voces y mezcla de bucles ambientales. |
| [`AyniFootsteps.cs`](Assets/Scripts/Core/AyniFootsteps.cs) | Emite sonidos de pasos sobre piedra sincronizados con la distancia física de cada zancada en el suelo. |
| [`AyniGameState.cs`](Assets/Scripts/Core/AyniGameState.cs) | Banderas globales de bloqueo de entrada durante cinemáticas (`CinematicPlaying`, `InputLocked`). |
| [`AyniVersion.cs`](Assets/Scripts/Core/AyniVersion.cs) | Constante central de versionado semántico (`v0.18.1` — *Llamas del chasqui y ofrendas del camino*) mostrada en el HUD y sincronizada con los ajustes del editor. |

### 3.2. Módulo `Ayni.Player` (4 Scripts — Jugador, Envejecimiento 3D, Parkour y Cámara)
| Script | Responsabilidad Principal |
| :--- | :--- |
| [`YariCombatController.cs`](Assets/Scripts/Player/YariCombatController.cs) | Controlador principal de Yari. Locomoción de 3 marchas con inercia (`20 m/s²` / `26 m/s²`), rotación fluida al correr en curva sin perder velocidad (freno solo en media vuelta), cadencia anti-patinaje, guardia plantada, esquivas (`Duck`, `Jump`, `Sway L/R`), *Parry* (`0.22 s`), cancelación de recuperación tras impacto, selección direccional con stick, patada trasera y exposición de `StunRemaining`. |
| [`AyniAgingSystem.cs`](Assets/Scripts/Player/AyniAgingSystem.cs) | Escucha `IllaTalismanSystem.OnAgeChanged`: entre 20 y 35 años mantiene activo `Visual_Yari_3D`; al superar los 35 años (`age > 35`) conmuta automáticamente al modelo maduro `Visual_Yari_Aged_3D` (con `updateWhenOffscreen = true`) y refresca la referencia del `Animator`. |
| [`YariTraversal.cs`](Assets/Scripts/Player/YariTraversal.cs) | Sistema de parkour contextual estilo *Sifu*: `Espacio`/`A` ejecuta salto de obstáculo (`0.3–1.3 m`, `Traverse_Vault`), subida o trepada de cornisa (`1.3–2.4 m`, `Traverse_Climb`) y salto largo sobre huecos; además, al correr directamente contra un obstáculo bajo, ejecuta el salto automático sin frenar la carrera. |
| [`ThirdPersonSifuCamera.cs`](Assets/Scripts/Player/ThirdPersonSifuCamera.cs) | Cámara cinemática en tercera persona con resolución instantánea de oclusiones ante muros y terreno (`Unblocked`, ignorando personajes y fauna), encuadre bajo techo sobre el hombro (`UpdateIndoor`), ocultación del cuerpo si queda pegada a Yari, plano cercano de `8 cm`, *Lock-On* adaptativo a distancia y empujón direccional con rebote en impactos. |

### 3.3. Módulo `Ayni.Combat` (Física Marcial y Postura)
| Script | Responsabilidad Principal |
| :--- | :--- |
| [`StructureSystem.cs`](Assets/Scripts/Combat/StructureSystem.cs) | Gestiona la barra de Estructura/Postura (`100` en rivales comunes, `150` en jefes). Tras `1.2s` sin recibir golpes se recupera a `18 pts/s`. Al saturarse activa `IsBroken` durante `4.0s` (o indefinidamente si `HoldBroken = true` durante el Juicio Ayni). |
| [`AndeanCombatStanceModifier.cs`](Assets/Scripts/Combat/AndeanCombatStanceModifier.cs) | Modificador procedural en `LateUpdate` sobre el rig Humanoid que aplica la postura tradicional **Takanakuy / Rumi Maki** (descenso de cadera `-12 cm`, inclinación de torso `8°`, apertura de codos `14°`) y micro-pausas de impacto (*Hitstop* de `0.065s`). |
| [`FootIK.cs`](Assets/Scripts/Combat/FootIK.cs) | Cinemática inversa de pies para adaptar el apoyo de Yari a pendientes y peldaños de los andenes. Se inhibe automáticamente cuando el estado del Animator contiene la etiqueta `SinIK`. |
| [`AttackTimingTable.cs`](Assets/Scripts/Combat/AttackTimingTable.cs) | `ScriptableObject` (`YariAttackTimings.asset`) que almacena el segundo exacto de impacto de cada animación de combate y la velocidad base en `m/s` de cada clip de locomoción. |
| [`CombatFeedback.cs`](Assets/Scripts/Combat/CombatFeedback.cs) | Coordina el *Game Feel*: temblor suave de cámara mediante ruido Perlin (`v0.8.0`), cámara lenta breve al esquivar/romper postura y disparo de sonidos y vibración de golpe. |
| [`CombatTypes.cs`](Assets/Scripts/Combat/CombatTypes.cs) | Enumeraciones compartidas (`AttackHeight.High`, `AttackHeight.Low`) para lectura de esquivas. |
| [`RootMotionRelay.cs`](Assets/Scripts/Combat/RootMotionRelay.cs) | Reenvía el desplazamiento `OnAnimatorMove` del sub-objeto del modelo 3D hacia el controlador raíz. |

### 3.4. Módulos `Ayni.Enemy` (3 Scripts) y `Ayni.Fauna` (1 Script — IA y Territorio)
| Script | Responsabilidad Principal |
| :--- | :--- |
| [`EnemyController.cs`](Assets/Scripts/Enemy/EnemyController.cs) | Máquina de estados de IA (`Idle`, `Chase`, `Windup`, `Recover`, `Stagger`, `Stunned`, `Downed`, `Dead`), combos diferenciados por arquetipo usando 11 animaciones de ataque, turnos grupales (`nextGroupAttackAt`, `0.7–1.15 s`), espera tras aturdimiento (`0.42 s`), segundo aliento (`SecondWinds`), soporte de `Unkillable`/`JudgedLikeBoss`, multiplicador `IncomingDamageMultiplier` y transición multifase en jefes (`bossPhaseHealth = { 380f, 460f }`). |
| [`AmaruHunter.cs`](Assets/Scripts/Enemy/AmaruHunter.cs) | Comportamiento de Fase 2 de **Amaru el Cazador**: salto acrobático de `5.5 m` hacia atrás y disparo de ráfagas de **4 dardos envenenados** (`dartsPerVolley = 4`, intervalo `0.30 s`) con aviso verde y moduladores por recompensas (`ExtraTelegraph` del cóndor, `PoisonSecondsMultiplier` del chumpi y progreso para `AyniDartReadCue`). |
| [`AyniRivalAmbient.cs`](Assets/Scripts/Enemy/AyniRivalAmbient.cs) | Comportamiento previo al combate (`Guard`, `Patrol` con estado `Ambient_Walk`, `Rest` arrodillado): los rivales aguardan visibles en la kancha hasta ver (`sightRange = 11 m`) u oír (`hearRange = 4.5 m`) a Yari, emitiendo `OnAlert` para coordinar al grupo y sincronizar la entrada musical. |
| [`PumaTerritory.cs`](Assets/Scripts/Fauna/PumaTerritory.cs) | Controla los 8 pumas territoriales: vigilan los bordes del camino, atacan si Yari invade su radio y nunca mueren definitivamente (huyen heridos `8 s` a su guarida para recuperarse); si Yari los golpea, la manada (`AyniPumaPack`) y refuerzos del cerro lo persiguen brevemente (*ODS 15*). |

### 3.5. Módulo `Ayni.Story` (14 Scripts — Dirección Cinemática, Aliados, Música y Reforestación)
| Script | Responsabilidad Principal |
| :--- | :--- |
| [`AyniPrologue.cs`](Assets/Scripts/Story/AyniPrologue.cs) | Secuencia *"La Noche de las Cenizas"* sin pantalla negra (~43 s, omitible con `Tab`/`Esc`/`Menu`), cielo oscuro nocturno y brasas restaurado al finalizar, primer plano orbital de la Illa latiendo y despertar al inicio del camino. |
| [`AyniPrologueCast.cs`](Assets/Scripts/Story/AyniPrologueCast.cs) | Puesta en escena del prólogo en el puente colgante: carga `Resources/General_Sayri` (`GeneralSayri_Rigged.fbx` con `Sayri_Walk` y PBR intacto), instancia dos escoltas de su Guardia de Bronce ajustando su altura al tablón (`OnDeck`), acopla la *Champi* y recrea el incendio con doble resplandor para iluminar la pelea. |
| [`AyniBossIntro.cs`](Assets/Scripts/Story/AyniBossIntro.cs) | Presentación de Amaru al acercarse a `26 m` del puente: el jefe patrulla el estribo mirando el camino, encara a Yari con plano sobre el hombro y contrapicado rugiendo su título, desciende caminando y dispara subtítulos doblados (omitible con `Tab`/`Esc`/`Menu`). |
| [`AyniBossBarks.cs`](Assets/Scripts/Story/AyniBossBarks.cs) | Réplicas dinámicas de Amaru durante el combate: provoca en pleno duelo, ruge en Fase 2, se burla si la Illa cobra años, flaquea a baja vida y ejecuta `KillaMoment` (cuando se leyeron los 4 quipus y está por debajo del `80%` de vida, Yari nombra a Killa reduciendo su postura en un `40%`). |
| [`AyniHunterStalker.cs`](Assets/Scripts/Story/AyniHunterStalker.cs) | Cuatro apariciones de acecho de Amaru a lo largo del recorrido (inicio con dardo de aviso y salidas de `K1`, `K2` y `K3`), adaptando su diálogo según lo ocurrido con el Capitán del Tambo y activando respuestas de Yari. |
| [`AyniHunterTraps.cs`](Assets/Scripts/Story/AyniHunterTraps.cs) | Trampas de lazo ocultas con hojas alrededor de la plaza cuando el Rastreador del quipu logra escapar de `K1`; activan golpe bajo evitable con saltito (*Avoid Jump*). |
| [`AyniFreedAllies.cs`](Assets/Scripts/Story/AyniFreedAllies.cs) | Alianzas animales en el duelo contra Amaru: la puma madre desciende del cerro en Fase 2 para romperle la postura si se liberó a su cría, mientras el cóndor alerta cada ráfaga de dardos añadiendo `+0.35 s` de anticipación. |
| [`AyniBossPhaseDirector.cs`](Assets/Scripts/Story/AyniBossPhaseDirector.cs) | Cinemática de transición entre Fase 1 y Fase 2 de Amaru: caída a cámara lenta, órbita de 360°, rugido `Gen_Roar`, título *"SEGUNDA FASE · Desatado"* y aura de brasas (`AyniEnrageAura`). |
| [`AyniJudgment.cs`](Assets/Scripts/Story/AyniJudgment.cs) | Ralentiza el tiempo a `0.15x` al quebrar la postura del jefe en fase final o del Capitán del Tambo (`AyniJudgment.Open`) y gestiona la elección moral (**Venganza** vs. **Ayni**). |
| [`AyniLevelOutcome.cs`](Assets/Scripts/Story/AyniLevelOutcome.cs) | Ordena la rendición (`StandDown`) de cualquier rival restante al llegar al Juicio final, ejecuta la cinemática de desenlace (incluyendo línea sobre *Killa*), proyecta el cierre del **ODS 15** y detalla todas las decisiones del Nivel 1 en la tarjeta final. |
| [`AyniReforestation.cs`](Assets/Scripts/Story/AyniReforestation.cs) | Genera proceduralmente mallas y texturas del bosque de **queñuales (`Polylepis`)**, matas de **ichu** y flores de **cantuta** en ola concéntrica al perdonar a Amaru. |
| [`AyniReforestationRevival.cs`](Assets/Scripts/Story/AyniReforestationRevival.cs) | Extiende la ola de vida sobre el camino y laderas para reverdecer los árboles quemados de obstáculos y de la selva quemada (`AyniBurntTree`). |
| [`AyniLevelMusic.cs`](Assets/Scripts/Story/AyniLevelMusic.cs) | Controla las 3 pistas propias de Suno en streaming (`exploración ~78 bpm`, `combate ~96 bpm`, `Amaru ~76 bpm`), cortando al instante en el golpe fuerte al iniciar combate y reanudando exploración/combate en su punto exacto tras pausar con viento. |
| [`AyniLevelAmbience.cs`](Assets/Scripts/Story/AyniLevelAmbience.cs) | Gestiona bucles ambientales (viento, fuego, lluvia) y tambores de apertura al iniciarse las escaramuzas en kanchas. |

### 3.6. Módulo `MainMenu` (3 Scripts) y `Ayni.UI` (11 Scripts — HUD Minimalista Inca e Interfaz)
| Script | Responsabilidad Principal |
| :--- | :--- |
| [`MenuController.cs`](Assets/Scripts/MainMenu/MenuController.cs) | Controlador de la escena de arranque [`MainMenu.unity`](Assets/MianMenu/MainMenu.unity): transición desde **Nuevo Juego** (`NewGame()`) hacia `SampleScene` y salida limpia (`QuitGame()`). |
| [`MainMenuPanels.cs`](Assets/Scripts/MainMenu/MainMenuPanels.cs) | Paneles modales de **Opciones** (volúmenes separados General, Efectos y Música guardados en `PlayerPrefs`, pantalla completa, selector de resolución de pantalla y botón *Restablecer*) y **Créditos** con desplazamiento vertical animado. |
| [`MenuButtonFeedback.cs`](Assets/Scripts/MainMenu/MenuButtonFeedback.cs) | Efecto táctil y sonoro en los botones del menú principal (`IPointerEnterHandler`/`IPointerExitHandler`) con interpolación exponencial de escala, tinte dorado y reproducción de `ui_mover` / `ui_confirmar`. |
| [`AyniInkaUI.cs`](Assets/Scripts/UI/AyniInkaUI.cs) | Kit visual procedural de interfaz incaica minimalista: genera en memoria texturas radiales de disco y aro, la **Chakana** de tres peldaños, franja *tocapu* escalonada y paleta armónica (`Bone`, `Ochre`, `Grana`, `Jade`). |
| [`AyniDeathAging.cs`](Assets/Scripts/UI/AyniDeathAging.cs) | Pantalla ceremonial de resurrección al caer (`Duration = 2.9 s`): ralentiza el tiempo, oscurece la escena con franjas de cine, orbita la cámara sobre Yari y cuenta año a año con golpes de tambor en el medallón de la Illa antes de descender al HUD. |
| [`SifuCombatHUD.cs`](Assets/Scripts/UI/SifuCombatHUD.cs) | Dibuja el HUD táctico minimalista (medallón de la Illa con edad y aviso rojo del costo de la próxima caída, vida/postura con tramo reciente perdido, barra superior del rival y rombos por fase) e inyecta en `Start()` los directores del nivel. |
| [`AyniLevelObjectives.cs`](Assets/Scripts/UI/AyniLevelObjectives.cs) | Diario de misión superior derecho: muestra la tarea vigente, rivales en pie, distancia al objetivo, kanchas despejadas (`x / 4`), notas contextuales (llamas, jaulas, capitán, apacheta) y marcador dorado de destino. |
| [`AyniHoldPrompt.cs`](Assets/Scripts/UI/AyniHoldPrompt.cs) | Sistema compartido de rombos direccionales (dorado para destino/ofrendas, jade para jaulas/llamas, rojo para Amaru) que evita solapamientos y muestra barras de progreso al mantener `V` / `LT`. |
| [`AyniDartReadCue.cs`](Assets/Scripts/UI/AyniDartReadCue.cs) | Recompensa visual del quipu de los chasquis: dibuja un anillo verde que se contrae sobre el pecho de Amaru indicando el instante exacto de esquivar cada dardo y su número dentro de la ráfaga. |
| [`AyniRewardsHUD.cs`](Assets/Scripts/UI/AyniRewardsHUD.cs) | Fichas compactas encima del nombre de Yari reflejando ventajas ganadas para el duelo (*Quipu*, *Chumpi*, *Capitán/Champi*, *Apu*, *Puma*, *Kuntur*, *Killa*, *Ofrendas*) y alertas negativas (*Amaru avisado*). |
| [`AyniPauseMenu.cs`](Assets/Scripts/UI/AyniPauseMenu.cs) | Menú de pausa (`Esc` / `Menu`) con control persistente de volúmenes (`PlayerPrefs`), consulta del tutorial y reinicio rápido. |
| [`AyniTutorial.cs`](Assets/Scripts/UI/AyniTutorial.cs) | Tutorial paginado adaptable a Teclado/Ratón o Mando de Xbox que se despliega automáticamente al iniciar el primer combate de la partida. |
| [`AyniScreenFX.cs`](Assets/Scripts/UI/AyniScreenFX.cs) | Fundidos, franjas cinematográficas (*letterbox*), carteles de título, viñeta de veneno y subtítulos sincronizados con `AyniVoice.Speak`. |
| [`AyniGamepadTester.cs`](Assets/Scripts/UI/AyniGamepadTester.cs) | Depurador superpuesto en vivo (`F9`) para inspeccionar ejes y botones del mando Xbox conectado. |

### 3.7. Módulo `Ayni.World` (17 Scripts Raíz — Misiones del Camino, Iluminación, Límites y Mundo)
| Script | Responsabilidad Principal |
| :--- | :--- |
| [`AyniEncounterSite.cs`](Assets/Scripts/World/AyniEncounterSite.cs) | Gestiona cada una de las 4 kanchas (`K1`–`K4`): rutinas ambientales de espera, refuerzos en segunda oleada, activación de *Segundo Aliento* (`SecondWinds`) en un rival al caer su compañero y evento `OnCleared`. |
| [`AyniRoadPatrols.cs`](Assets/Scripts/World/AyniRoadPatrols.cs) | Instancia parejas de guardias patrullando cuatro tramos del Qhapaq Ñan entre obstáculos para dar continuidad táctica fuera de las kanchas sin bloquear el progreso de recinto. |
| [`AyniLevelBounds.cs`](Assets/Scripts/World/AyniLevelBounds.cs) | Pasillo navegable de `17` vértices alrededor del camino (del inicio al puente): evita caídas fuera del mapa o retrocesos tras el arranque mediante aviso a `5 m` y aparición del puma más cercano si Yari insiste `1.5 s`. |
| [`AyniQuipuChase.cs`](Assets/Scripts/World/AyniQuipuChase.cs) | Misión de `K1`: persecución del Rastreador portador del quipu a lo largo del camino (`60 m` o `30 s`). Recuperarlo habilita `AyniDartReadCue`; si escapa, siembra trampas en la plaza. |
| [`AyniLlamaCorral.cs`](Assets/Scripts/World/AyniLlamaCorral.cs) | Misión de `K1`: corral procedural con tres llamas amarradas; soltar la tranca (`V`/`LT`, `1.3 s`) las libera al ayllu, cura a Yari y otorga una ofrenda. |
| [`AyniWeaversFire.cs`](Assets/Scripts/World/AyniWeaversFire.cs) | Misión de `K2`: incendio con cuenta atrás de `55 s` y fuego dinámico (`AyniFireLight`); rescatar a las tejedoras (`1.6 s`) otorga el *Chumpi*, reduciendo a la mitad el veneno de Amaru (`PoisonSecondsMultiplier`). |
| [`AyniTamboCaptain.cs`](Assets/Scripts/World/AyniTamboCaptain.cs) | Misión de `K3`: mini-jefe inmortal (`Unkillable`) con `×1.6` vida, `×1.5` postura y `×1.15` daño que observa hasta caer su guardia; su mini Juicio otorga *Chicha* y deserción de un Cazador en `K4` (Perdón) o el *Champi de bronce* (`+20%` daño a Amaru, Venganza). |
| [`AyniApacheta.cs`](Assets/Scripts/World/AyniApacheta.cs) | Montículo ritual a la salida de `K3`: otorga la *Bendición del Apu* (vida llena y `GrantFallProtection`) si se perdonó al capitán, o rechaza la piedra por *Hucha* si fue ejecutado. |
| [`AyniCaptiveCages.cs`](Assets/Scripts/World/AyniCaptiveCages.cs) | Misión de `K4`: tres jaulas procedurales de palos atados con cría de puma, cóndor y dos vicuñas; liberarlas activa aliados contra Amaru o rejuvenecimiento inmediato (`+2 años`). |
| [`AyniAmaruQuipus.cs`](Assets/Scripts/World/AyniAmaruQuipus.cs) | Cuatro quipus biográficos escondidos dentro de casas (evitando `BurningHouse`); leer los cuatro revela la historia de **Killa** y habilita `KillaMoment`. |
| [`AyniOfferings.cs`](Assets/Scripts/World/AyniOfferings.cs) | Seis ofrendas a la Pachamama (hojas de coca, *mullu* y flores) distribuidas fuera del empedrado a lo largo del Qhapaq Ñan (sumando 7 con la del corral): curan `30%` de vida y devuelven `1` año cada tres aceptadas. |
| [`AyniPathRewards.cs`](Assets/Scripts/World/AyniPathRewards.cs) | Almacén centralizado de estado y recompensas acumuladas entre kanchas (`ChampiDamageBonus`, quipu, chumpi, aliados, ofrendas y lectura de historia). |
| [`AyniVisualClone.cs`](Assets/Scripts/World/AyniVisualClone.cs) | Genera copias visuales limpias (sin colisionadores ni IA) de personajes o animales existentes para el acecho de Amaru, el capitán junto a la apacheta y los aliados liberados. |
| [`AyniDynamicLighting.cs`](Assets/Scripts/World/AyniDynamicLighting.cs) | Interpola sol, cielo, niebla e intensidad de braseros a través de 5 estados climáticos narrativos (*Hora Dorada*, *Combate en Kancha*, *Fase 2 Brasas*, *Amanecer Sagrado* y *Ocaso de Cenizas*). |
| [`AyniFireLight.cs`](Assets/Scripts/World/AyniFireLight.cs) | Parpadeo orgánico mediante ruido Perlin de doble octava y *Distance Culling* para cumplir el límite de luces puntuales en URP. |
| [`AyniAbyssRescue.cs`](Assets/Scripts/World/AyniAbyssRescue.cs) | Detecta caídas a la garganta (`y < -3 m`), dispara `FallToDeath` y devuelve a Yari al último punto seguro cobrando años salvo que esté activo `ProtectedFalls`. |
| [`AyniBurntTree.cs`](Assets/Scripts/World/AyniBurntTree.cs) | Registra geometría y puntos de rebrote de árboles quemados en obstáculos (`61`) y de la selva quemada cercana/lejana del Antisuyo. |

### 3.8. Submódulos `Ayni.World` (`Atmosfera/` · 5 Scripts y `Fauna/` · 9 Scripts)
- **Atmósfera Reactiva por Clima (`Assets/Scripts/World/Atmosfera/`):** [`AyniAtmosphereRuntime.cs`](Assets/Scripts/World/Atmosfera/AyniAtmosphereRuntime.cs) instala en ejecución los componentes [`AyniClimateBlend.cs`](Assets/Scripts/World/Atmosfera/AyniClimateBlend.cs) (lector continuo de pesos del clima), [`AyniClimateGrade.cs`](Assets/Scripts/World/Atmosfera/AyniClimateGrade.cs) (volúmenes globales aditivos de gradación de color sobre `Ayni_PostProcess_Profile`), [`AyniLightMotes.cs`](Assets/Scripts/World/Atmosfera/AyniLightMotes.cs) (motas doradas y brasas ascendentes) y [`AyniCloudShadows.cs`](Assets/Scripts/World/Atmosfera/AyniCloudShadows.cs) (cookie de nubes sin costuras sobre la luz direccional).
- **Fauna Andina (`Assets/Scripts/World/Fauna/`):** [`AyniFaunaPrimitives.cs`](Assets/Scripts/World/Fauna/AyniFaunaPrimitives.cs) centraliza materiales URP compartidos; [`AyniCondorModel.cs`](Assets/Scripts/World/Fauna/AyniCondorModel.cs), [`AyniCondorWings.cs`](Assets/Scripts/World/Fauna/AyniCondorWings.cs) y [`AyniCondorFlight.cs`](Assets/Scripts/World/Fauna/AyniCondorFlight.cs) gobiernan el planeo térmico con alas articuladas y transición tras salir de jaula; [`AyniCamelidModel.cs`](Assets/Scripts/World/Fauna/AyniCamelidModel.cs) y [`AyniGrazingAnimal.cs`](Assets/Scripts/World/Fauna/AyniGrazingAnimal.cs) animan llamas, alpacas y vicuñas en paso de andadura y galope sincronizado (`-1` en clips Walk/Run 3D); [`AyniCritterModel.cs`](Assets/Scripts/World/Fauna/AyniCritterModel.cs) y [`AyniVizcacha.cs`](Assets/Scripts/World/Fauna/AyniVizcacha.cs) modelan vizcachas y zorros (*Atoq*); y [`AyniStaticLlamaSwap.cs`](Assets/Scripts/World/Fauna/AyniStaticLlamaSwap.cs) sustituye automáticamente las 10 estatuas iniciales de `Llama.obj` por prefabs animados al comenzar el nivel.

### 3.9. Flujo de Escenas y Configuración de Build Profiles (`EditorBuildSettings.asset`)
El ciclo de arranque del ejecutable registra dos escenas ordenadas en [`ProjectSettings/EditorBuildSettings.asset`](ProjectSettings/EditorBuildSettings.asset):
1. **Índice `0` — `Assets/MianMenu/MainMenu.unity`:** Escena inicial de bienvenida construida sobre `Canvas` UGUI a pantalla completa con fondo panorámico andino dotado de movimiento dinámico (`fondo.jpg`), tipografía SDF `JosefinSans-SemiBold` en **TextMesh Pro**, `EventSystem` compatible con Unity 6 y navegación completa (**Nuevo Juego**, **Opciones**, **Créditos** y **Salir**) respaldada por `MainMenuPanels` y `MenuButtonFeedback`.
2. **Índice `1` — `Assets/network of paths/Scenes/SampleScene.unity`:** Escena jugable principal con jerarquía escénica ordenada de formaciones rocosas, fauna 3D y procedural del Antisuyo, selva quemada, encuadre inicial calibrado de `Main Camera` hacia `Yari_Hero` y auto-ensamblaje en `Start()` de todos los directores narrativos, de misiones y de combate.

---

## 🔗 4. RELACIÓN ENTRE CLASES, ESTADOS DE IA Y FLUJO DE COMBATE

### 4.1. Relaciones entre las Clases Principales del Dominio
- **Composición en el Jugador:** `YariCombatController` coordina a `StructureSystem`, `IllaTalismanSystem`, `AyniAgingSystem` (intercambio visual entre Yari joven y maduro) y `YariTraversal` (parkour contextual y auto-salto corriendo).
- **Composición y Extensión en los Enemigos:** Cada `EnemyController` incorpora `StructureSystem` y, dentro de las kanchas o patrullas, trabaja coordinado con `AyniRivalAmbient` antes del combate. En **Amaru el Cazador**, `AmaruHunter` añade en Fase 2 el salto evasivo y ráfagas de 4 dardos moduladas por las recompensas del camino (`ExtraTelegraph`, `PoisonSecondsMultiplier` y progreso para `AyniDartReadCue`).
- **Mediación del Juicio y Reciprocidad (`AyniPathRewards`):** `AyniPurificationManager` resuelve tanto el duelo final contra Amaru como el mini Juicio de `AyniTamboCaptain`, notificando a `IllaTalismanSystem`, `AyniReforestation`, `AyniReforestationRevival`, `AyniDynamicLighting` y `AyniLevelOutcome` (que induce la rendición de cualquier rival rezagado).

### 4.2. Descripción de la Máquina de Estados, Combos y Turnos de IA
Los rivales y jefes combinan su estado ambiental previo con los ocho estados de `EnemyController`:
1. **`Ambient` (`AyniRivalAmbient` — `Guard`, `Patrol`, `Rest`):** Los rivales aguardan visibles en la kancha o patrullando el camino (`AyniRoadPatrols`) hasta ver (`11 m`) u oír (`4.5 m`) a Yari, emitiendo `OnAlert` para coordinar al grupo.
2. **`Idle` y `Chase`:** Tras entrar en alerta, los rivales persiguen a Yari (`3.2 m/s` base) y esperan turno colectivo (`nextGroupAttackAt`, intervalo de `0.70–1.15 s`) para evitar golpes simultáneos injustos.
3. **`Windup` y `Recover`:** Cada arquetipo (`Rastreador`, `Saqueador`, `Guardia`, `Cazador de Élite` y `Amaru Fase 1/2`) selecciona combos variados de 11 animaciones con avisos cromáticos (rojo alto / amarillo bajo). Si un impacto aturde a Yari, el siguiente paso del combo (`BeginComboStep`) agrega `+0.42 s` de margen para esquivar o desviar.
4. **`Stagger` y `Downed`:** Interrupción de `0.3 s` por impacto ligero, `1.0 s` tras *Parry* o derribo en golpes pesados y en `PhaseTransitionRoutine`. Algunos enemigos cuentan con `SecondWinds = 1` para levantarse furiosos cuando cae un compañero.
5. **`Stunned` y `Dead`:** Ruptura de postura (`4.0 s` en rivales comunes; retenida con `HoldBroken = true` en Amaru con `≤ 40%` de vida o en el Capitán del Tambo `Unkillable`), seguida por la resolución final o rendición (`StandDown`).

---

## 🦿 5. SUBSISTEMA DE ANIMACIÓN PROCEDURAL Y CALIBRACIÓN ANTI-PATINAJE

1. **Horneado de Tiempos y Velocidades ([`AyniAttackTimingBaker.cs`](Assets/Editor/AyniAttackTimingBaker.cs)):**
   - Simula cada clip sobre el esqueleto de Yari, mide la velocidad de desplazamiento real de zancada y serializa los datos en `Assets/Resources/YariAttackTimings.asset`, incluyendo la corrección de giro fluido en carrera sin pérdida de impulso y velocidades ajustadas para fauna 3D (`Llama` `1.3 m/s` y `Vicuña` `0.6 m/s` en galope con inversión `-1` en Walk/Run).
2. **La Fragua de Animaciones ([`AyniAnimationForge.cs`](Assets/Editor/AyniAnimationForge.cs)):**
   - Sintetiza **11 clips `.anim`** en `Assets/Art/Characters/Animations/Generadas/` (`Yari_Avoid_Duck`, `Yari_Avoid_Jump`, `Yari_Avoid_SwayL/R`, `Yari_Back_Kick`, `Yari_Vault`, `Yari_Climb`, `Yari_Fall_Loop`, `Yari_Fall_Back`, `Yari_Land_Hard`, `Gen_Roar`) mediante curvas musculares de `HumanPoseHandler`.
3. **Aislamiento con Etiqueta `SinIK`:**
   - [`AyniAnimatorUpgrade`](Assets/Editor/AyniAnimatorUpgrade.cs) etiqueta los estados generados (incluidos `Traverse_Vault` y `Traverse_Climb`) con `SinIK` para ceder el control de `FootIK` y `AndeanCombatStanceModifier`, evitando deformaciones.

---

## 🎨 6. PIPELINE DE 6 SHADERS URP A MEDIDA (`Assets/Shaders/`)

| Shader | Técnica Gráfica Implementada |
| :--- | :--- |
| [`AyniTerrenoAndino.shader`](Assets/Shaders/AyniTerrenoAndino.shader) | Mapeo **Triplanar** en los acantilados verticales de la garganta (`y = -18 m`), dibujo procedural de losas del *Qhapaq Ñan* calibradas a `0.60 m` (`SetPaveSize`) y mampostería en los andenes agrícolas mediante `Ayni_Control.png`. |
| [`AyniMuroInca.shader`](Assets/Shaders/AyniMuroInca.shader) | Mampostería incaica en el *Fragment Shader* con UV en metros reales: modo **0 = Pirca rústica**, **1 = Sillería imperial** y **2 = Piedra monolítica**. |
| [`AyniRayosSol.shader`](Assets/Shaders/AyniRayosSol.shader) | Haces solares volumétricos (*God Rays*) para URP con fundido suave por profundidad (`SampleSceneDepth`) y ángulo de visión. |
| [`AyniAguaQuebrada.shader`](Assets/Shaders/AyniAguaQuebrada.shader) | Superficie de río de montaña con ondas normales animadas, espuma de orilla y reflejo de Hora Dorada. |
| [`AyniNiebla.shader`](Assets/Shaders/AyniNiebla.shader) | Planos de niebla volumétrica suave para el fondo del cañón con desvanecimiento por profundidad. |
| [`AyniMontanasLejanas.shader`](Assets/Shaders/AyniMontanasLejanas.shader) | Siluetas perimetrales de la cordillera de los Andes con nieve según altitud y perspectiva atmosférica. |

---

## 🛠️ 7. AUTOMATIZACIÓN DE EDITOR Y PUENTE DE AGENTES (`Assets/Editor/`)

El directorio `Assets/Editor/` reúne **41 herramientas de automatización** que permiten construir el escenario, calibrar personajes y fauna, inspeccionar el juego en ejecución y compilar entregas:

- **Construcción del Mundo, Obstáculos e Iluminación:** [`AyniEnvironmentBuilder.cs`](Assets/Editor/AyniEnvironmentBuilder.cs), [`AyniEnvironmentDebug.cs`](Assets/Editor/AyniEnvironmentDebug.cs), [`AyniAtmosphere.cs`](Assets/Editor/AyniAtmosphere.cs), [`AyniLightingSetup.cs`](Assets/Editor/AyniLightingSetup.cs), [`AyniVisualPolish.cs`](Assets/Editor/AyniVisualPolish.cs) (luz de relleno y posprocesado de cámara), [`AyniClimateLiveMenu.cs`](Assets/Editor/AyniClimateLiveMenu.cs) (previsualización viva de los 5 climas), [`AyniTerrainDump.cs`](Assets/Editor/AyniTerrainDump.cs), [`AyniVegetationMaterials.cs`](Assets/Editor/AyniVegetationMaterials.cs), [`AyniSceneSetup.cs`](Assets/Editor/AyniSceneSetup.cs), [`AyniVillageBuilder.cs`](Assets/Editor/AyniVillageBuilder.cs), [`AyniVillageGeometry.cs`](Assets/Editor/AyniVillageGeometry.cs), [`AyniVillageObstacles.cs`](Assets/Editor/AyniVillageObstacles.cs), [`AyniVillageO1Repair.cs`](Assets/Editor/AyniVillageO1Repair.cs), [`AyniVillageTextures.cs`](Assets/Editor/AyniVillageTextures.cs) y [`AyniBurntForest.cs`](Assets/Editor/AyniBurntForest.cs) (`Selva_Mallas.asset`).
- **Configuración de Personajes, Animaciones y Fauna:** [`AyniRivalSetup.cs`](Assets/Editor/AyniRivalSetup.cs), [`AyniRivalAmbientSetup.cs`](Assets/Editor/AyniRivalAmbientSetup.cs) (estado `Ambient_Walk`), [`AyniAmaruSetup.cs`](Assets/Editor/AyniAmaruSetup.cs) (`SetupAmaruBoss` y `SetupSayri` / `ShotSayri`), [`AyniYariAgedSetup.cs`](Assets/Editor/AyniYariAgedSetup.cs) (importación Humanoid, material PBR y prefab de Yari Maduro), [`AyniAnimationForge.cs`](Assets/Editor/AyniAnimationForge.cs), [`AyniAnimatorUpgrade.cs`](Assets/Editor/AyniAnimatorUpgrade.cs), [`AyniAttackTimingBaker.cs`](Assets/Editor/AyniAttackTimingBaker.cs), [`AyniNewCombatAnimationsImporter.cs`](Assets/Editor/AyniNewCombatAnimationsImporter.cs), [`AyniFaunaSetup.cs`](Assets/Editor/AyniFaunaSetup.cs) (fauna procedural) y [`AyniFauna3DSetup.cs`](Assets/Editor/AyniFauna3DSetup.cs) (clips y prefabs de fauna 3D).
- **Audio, Mando, Historia y Versionado:** [`AyniAudioImport.cs`](Assets/Editor/AyniAudioImport.cs), [`AyniMusicImport.cs`](Assets/Editor/AyniMusicImport.cs) (importación *streaming* Vorbis para pistas Suno), [`AyniGamepadSetup.cs`](Assets/Editor/AyniGamepadSetup.cs), [`AyniStoryMenu.cs`](Assets/Editor/AyniStoryMenu.cs), [`AyniTuning.cs`](Assets/Editor/AyniTuning.cs) y [`AyniVersionMenu.cs`](Assets/Editor/AyniVersionMenu.cs) (sincronización automática de `AyniVersion.Number` con `PlayerSettings`).
- **Puente Asíncrono y Sondas de QA en Play Mode:** [`AyniAgentBridge.cs`](Assets/Editor/AyniAgentBridge.cs) (con soporte de capturas supermuestreadas), [`AyniPlayCapture.cs`](Assets/Editor/AyniPlayCapture.cs), [`AyniPlaytestProbe.cs`](Assets/Editor/AyniPlaytestProbe.cs) (`Report`, `TeleportYari`, `PlaceYariOnGround`, `GoToEncounter`, `HurtYari`, `HitBoss`, `ScanGround`, `TopDown`, `ListFauna`, `WhereIsYari`, `HitNearest`, `ListRivals`, `CloseTutorial`, `PlaceCamera`, `FollowCamera`, `TestAgingSwap`, `TestResurrectionAging`), [`AyniLocomotionProbe.cs`](Assets/Editor/AyniLocomotionProbe.cs) (`MeasureSlide`, `TraceSpeed`, `TraceRun`, `Traversal`), [`AyniObjectivesProbe.cs`](Assets/Editor/AyniObjectivesProbe.cs) (`Report`, `ClearSite`, `KeepYariAlive`, `GoToCage`), [`AyniFaunaProbe.cs`](Assets/Editor/AyniFaunaProbe.cs) (`List`, `Watch`, `GaitSpeed`, `ClipBones`), [`AyniOutcomePreview.cs`](Assets/Editor/AyniOutcomePreview.cs) y [`AyniAutomatedTests.cs`](Assets/Editor/AyniAutomatedTests.cs) (archivo legado `v0.3.0` protegido bajo `#if AYNI_TESTS_V030`).
- **Producción Audiovisual, Tráiler y Despliegue:** [`AyniTrailerRunner.cs`](Assets/Editor/AyniTrailerRunner.cs) (grabación a `30 fps` en `1920×1080` vía `MediaEncoder`, extendida con captura sonora `AudioRenderer` y tomas de feria en `e99538d`), suite offline en [`Trailer/montaje/`](Trailer/montaje/edit.py) (síntesis andina a `44100 Hz` y paneles de código), [`placas_pitch.py`](Herramientas/Video/placas_pitch.py) / [`montar_pitch.py`](Herramientas/Video/montar_pitch.py) y compilación comprimida [`AyniWebBuild.cs`](Assets/Editor/AyniWebBuild.cs). Ver [`SISTEMA_VIDEO_PITCH_Y_TRAILER.md`](SISTEMA_VIDEO_PITCH_Y_TRAILER.md) y [`AUDITORIA_CONTRIBUCIONES_Y_COMMITS.md`](AUDITORIA_CONTRIBUCIONES_Y_COMMITS.md).

---
*Documento de Arquitectura de Software — Proyecto Ayni: El Retorno del Guardián (`v0.18.1`).*
