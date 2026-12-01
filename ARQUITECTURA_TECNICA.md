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

### 3.4. Módulo `Ayni.Enemy` (Inteligencia Artificial y Jefes)
| Script | Responsabilidad Principal |
| :--- | :--- |
| [`EnemyController.cs`](Assets/Scripts/Enemy/EnemyController.cs) | Máquina de estados de IA (`Idle`, `Chase`, `Windup`, `Recover`, `Stagger`, `Stunned`, `Downed`, `Dead`), telégrafos cromáticos (rojo = golpe alto, amarillo = barrido bajo), sistema de jefes multifase (`bossPhaseHealth = { 380f, 460f }`) con rutina de transición invulnerable (`PhaseTransitionRoutine`) y apertura del Juicio Ayni en la fase final (`≤ 40%` HP). |
| [`AmaruHunter.cs`](Assets/Scripts/Enemy/AmaruHunter.cs) | Comportamiento especializado de la Fase 2 de **Amaru el Cazador**: salto acrobático de `5.5 m` hacia atrás y disparo de ráfagas de 3 dardos envenenados con aviso verde (`0.5s`), esquivables, bloqueables o desviables con *Parry*. |

### 3.5. Módulo `Ayni.Story` (Dirección Cinemática y Reforestación)
| Script | Responsabilidad Principal |
| :--- | :--- |
| [`AyniPrologue.cs`](Assets/Scripts/Story/AyniPrologue.cs) | Secuencia cinemática-jugable *"La Noche de las Cenizas"* en el puente colgante (~43 s, omitible con `Tab`/`Esc`/`Menu`), con paneles visuales para el pacto de la Illa y el despertar al inicio del camino (`v0.8.0`). |
| [`AyniPrologueCast.cs`](Assets/Scripts/Story/AyniPrologueCast.cs) | Puesta en escena del prólogo en el puente colgante: carga el prefab dedicado `Resources/General_Sayri` (`GeneralSayri_Rigged.fbx` con caminata `Sayri_Walk` y su material PBR intacto sin sobre-tinte), instancia su guardia de bronce ajustando la altura al tablón más cercano (`OnDeck`), acopla la *Champi* al antebrazo y recrea el incendio nocturno. |
| [`AyniBossPhaseDirector.cs`](Assets/Scripts/Story/AyniBossPhaseDirector.cs) | Dirige la cinemática de transición entre la Fase 1 y Fase 2 de Amaru: caída en cámara lenta, órbita de cámara de 360°, rugido `Gen_Roar`, título *"SEGUNDA FASE · Desatado"* y generación del aura de brasas (`AyniEnrageAura`). |
| [`AyniJudgment.cs`](Assets/Scripts/Story/AyniJudgment.cs) | Ralentiza el tiempo a `0.15x` cuando la postura del jefe se rompe en su última fase y presenta la interfaz de decisión moral (**Venganza** vs. **Ayni**). |
| [`AyniLevelOutcome.cs`](Assets/Scripts/Story/AyniLevelOutcome.cs) | Ejecuta la cinemática de cierre del Nivel 1 según la decisión tomada, presenta el mensaje del **ODS 15** y despliega la tarjeta de estadísticas finales. |
| [`AyniReforestation.cs`](Assets/Scripts/Story/AyniReforestation.cs) | Genera proceduralmente en tiempo de ejecución mallas y texturas de un bosque de **queñuales (`Polylepis`)**, matas de **ichu** y flores de **cantuta** que emergen en ola concéntrica al perdonar a Amaru. |
| [`AyniReforestationRevival.cs`](Assets/Scripts/Story/AyniReforestationRevival.cs) | Extiende la ola de vida a lo largo de los 630 m del Qhapaq Ñan para hacer reverdecer los 56 árboles quemados en pie y 5 caídos. |
| [`AyniLevelAmbience.cs`](Assets/Scripts/Story/AyniLevelAmbience.cs) | Controla el sonido ambiental de viento andino y activa tambores rituales al entrar en las kanchas con rivales. |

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

### 3.7. Flujo de Escenas y Configuración de Build Profiles (`EditorBuildSettings.asset`)
El ciclo de arranque del ejecutable registra dos escenas ordenadas en [`ProjectSettings/EditorBuildSettings.asset`](ProjectSettings/EditorBuildSettings.asset):
1. **Índice `0` — `Assets/MianMenu/MainMenu.unity`:** Escena inicial de bienvenida construida sobre `Canvas` UGUI a pantalla completa con fondo panorámico andino dotado de movimiento dinámico (`fondo.jpg`), tipografía SDF `JosefinSans-SemiBold` en **TextMesh Pro**, `EventSystem` compatible con Unity 6 y navegación completa (**Nuevo Juego**, **Opciones**, **Créditos** y **Salir**) respaldada por `MainMenuPanels` y `MenuButtonFeedback`.
2. **Índice `1` — `Assets/network of paths/Scenes/SampleScene.unity`:** Escena jugable principal con jerarquía escénica ordenada de formaciones rocosas, fauna 3D y procedural del Antisuyo, selva quemada, encuadre inicial calibrado de `Main Camera` hacia `Yari_Hero` y auto-ensamblaje en `Start()` de todos los directores narrativos, de misiones y de combate.

---

## 🔗 4. RELACIÓN ENTRE CLASES, ESTADOS DE IA Y FLUJO DE COMBATE

### 4.1. Relaciones entre las Clases Principales del Dominio
- **Composición en el Jugador:** `YariCombatController` posee por composición directa una instancia de `StructureSystem` (su barra de postura), una instancia de `IllaTalismanSystem` (su edad y resurrección) y se coordina con `YariTraversal` para las acciones de parkour sobre obstáculos.
- **Composición y Extensión en los Enemigos:** Cada `EnemyController` posee su propio `StructureSystem`. En el caso de los jefes, la clase `AmaruHunter` extiende el comportamiento de `EnemyController` durante la segunda fase para añadir el salto evasivo hacia atrás y la ráfaga de tres dardos envenenados.
- **Mediación del Juicio Ayni:** `AyniPurificationManager` actúa como mediador entre el jugador, el jefe aturdido (`CanBeJudged == true`), el talismán (`DecreaseDeathCounter()`) y los sistemas del mundo (`AyniReforestation` y `AyniDynamicLighting`).

### 4.2. Descripción de la Máquina de Estados de la IA Enemiga
Los rivales y jefes transitan por ocho estados controlados en `EnemyController`:
1. **`Idle` (Reposo):** El rival aguarda en su posición dentro de la kancha hasta que Yari entra en el rango de detección (`aggroRange = 18 m`).
2. **`Chase` (Persecución):** El enemigo se desplaza hacia Yari (`3.2 m/s` base) y lo encara hasta situarse a distancia de golpe (`attackRange = 2.2 m`).
3. **`Windup` (Anticipación con Telégrafo):** Antes de descargar el golpe (`0.6 s`), el rival emite un destello **rojo** si prepara un ataque alto (70%) o **amarillo** si prepara un barrido bajo (30%), dando margen de lectura para esquivar o hacer *Parry*.
4. **`Recover` (Recuperación):** Pausa breve de `0.7 s` tras lanzar un golpe (se amplía `+0.4 s` si Yari esquiva el ataque con éxito).
5. **`Stagger` (Descolocado):** Interrupción de `0.3 s` al recibir un impacto ligero, o de `1.0 s` cuando Yari le aplica un Desvío Perfecto (*Parry*).
6. **`Downed` (Derribado):** Caída al suelo durante `0.6 s` tras recibir un golpe pesado contundente o durante la transición de fase de un jefe (`PhaseTransitionRoutine`).
7. **`Stunned` (Postura Rota):** Se activa cuando `StructureSystem.IsBroken` es verdadero (`4.0 s` en rivales comunes, o retenido indefinidamente con `HoldBroken = true` cuando un jefe está en su fase final con `≤ 40%` de vida).
8. **`Dead` (Resuelto):** Estado final alcanzado tras derrotar a un rival común o resolver el **Juicio Ayni** del jefe (por Venganza o por Perdón).

---

## 🦿 5. SUBSISTEMA DE ANIMACIÓN PROCEDURAL Y CALIBRACIÓN ANTI-PATINAJE

1. **Horneado de Tiempos y Velocidades ([`AyniAttackTimingBaker.cs`](Assets/Editor/AyniAttackTimingBaker.cs)):**
   - Al construir el `AnimatorController`, el editor simula cada clip de locomoción sobre el esqueleto de Yari, mide cuántos metros por segundo cubre cada zancada y serializa los datos en `Assets/Resources/YariAttackTimings.asset`.
   - En tiempo de ejecución, [`YariCombatController`](Assets/Scripts/Player/YariCombatController.cs) ajusta `animator.speed = velocidadReal / velocidadBaseDelClip` dentro de topes seguros (`maxRunCadence = 1.05x`, `maxSprintCadence = 1.3x`), reduciendo el patinaje de pies de ~94% a un rango imperceptible de **1% a 9%**.
2. **La Fragua de Animaciones ([`AyniAnimationForge.cs`](Assets/Editor/AyniAnimationForge.cs)):**
   - Sintetiza **11 clips `.anim`** en `Assets/Art/Characters/Animations/Generadas/` (`Yari_Avoid_Duck`, `Yari_Avoid_Jump`, `Yari_Avoid_SwayL/R`, `Yari_Back_Kick`, `Yari_Vault`, `Yari_Climb`, `Yari_Fall_Loop`, `Yari_Fall_Back`, `Yari_Land_Hard`, `Gen_Roar`) manipulando curvas de músculos del `HumanPoseHandler`.
3. **Aislamiento con Etiqueta `SinIK`:**
   - Como los clips generados por código no incluyen pistas de metas de IK de pies (*Foot IK goals*), [`AyniAnimatorUpgrade`](Assets/Editor/AyniAnimatorUpgrade.cs) etiqueta todos esos estados (incluidos `Traverse_Vault` y `Traverse_Climb`) con el tag `SinIK`, de modo que tanto `FootIK` como `AndeanCombatStanceModifier` ceden el control limpiamente durante esquivas, caídas, patadas traseras y movimientos de parkour.

---

## 🎨 6. PIPELINE DE 6 SHADERS URP A MEDIDA (`Assets/Shaders/`)

| Shader | Técnica Gráfica Implementada |
| :--- | :--- |
| [`AyniTerrenoAndino.shader`](Assets/Shaders/AyniTerrenoAndino.shader) | Mapeo **Triplanar** sin estiramiento en los acantilados verticales de la garganta (`y = -18m`), dibujo procedural de losas del *Qhapaq Ñan* y mampostería en los taludes de los andenes agrícolas mediante máscara de control (`Ayni_Control.png`). |
| [`AyniMuroInca.shader`](Assets/Shaders/AyniMuroInca.shader) | Genera mampostería incaica 100% en el *Fragment Shader* usando coordenadas UV en metros reales: modo **0 = Pirca rústica**, **1 = Sillería imperial** y **2 = Piedra monolítica**. |
| [`AyniRayosSol.shader`](Assets/Shaders/AyniRayosSol.shader) | Haces de luz solar volumétricos (*God Rays*) para URP con fundido suave por profundidad (`SampleSceneDepth`) y ángulo de visión sobre el puente colgante, cañones y portadas incas. |
| [`AyniAguaQuebrada.shader`](Assets/Shaders/AyniAguaQuebrada.shader) | Superficie de río de montaña con desplazamiento de ondas normales, espuma en las orillas y reflejo cálido de Hora Dorada. |
| [`AyniNiebla.shader`](Assets/Shaders/AyniNiebla.shader) | Planos de niebla volumétrica suave para el fondo del cañón con desvanecimiento por profundidad. |
| [`AyniMontanasLejanas.shader`](Assets/Shaders/AyniMontanasLejanas.shader) | Siluetas perimetrales de la cordillera de los Andes con nieve en las cumbres según altitud y perspectiva atmosférica. |

---

## 🛠️ 7. AUTOMATIZACIÓN DE EDITOR Y PUENTE DE AGENTES (`Assets/Editor/`)

El directorio `Assets/Editor/` contiene **29 herramientas de automatización** que permiten reconstruir el nivel, configurar la iluminación, auditar el rendimiento y ejecutar pruebas automatizadas:

- **Construcción del Mundo e Iluminación:** [`AyniEnvironmentBuilder.cs`](Assets/Editor/AyniEnvironmentBuilder.cs), [`AyniAtmosphere.cs`](Assets/Editor/AyniAtmosphere.cs), [`AyniLightingSetup.cs`](Assets/Editor/AyniLightingSetup.cs), [`AyniVillageBuilder.cs`](Assets/Editor/AyniVillageBuilder.cs), [`AyniVillageGeometry.cs`](Assets/Editor/AyniVillageGeometry.cs), [`AyniVillageObstacles.cs`](Assets/Editor/AyniVillageObstacles.cs) y [`AyniRivalSetup.cs`](Assets/Editor/AyniRivalSetup.cs).
- **Integración Automatizada de Jefes ([`AyniAmaruSetup.cs`](Assets/Editor/AyniAmaruSetup.cs)):** Expone menús dedicados para configurar avatares Humanoid, escalas en metros reales, materiales PBR URP, `AnimatorController` y prefabs tanto de **Amaru** (`SetupAmaruBoss`) como del **General Sayri** (`SetupSayri`, calibrado a `2.15 m` con `Sayri_Walk.fbx` en bucle y captura automática de primer plano `ShotSayri` en `DebugCaptures/sayri_close_up.png`).
- **Puente Asíncrono para Agentes ([`AyniAgentBridge.cs`](Assets/Editor/AyniAgentBridge.cs)):** Escucha comandos en `UserSettings/AyniAgent/cmd.txt` y descarta automáticamente la cola de Play si detecta errores de compilación para evitar bloqueos (`v0.8.0`).
- **Sondas de Verificación ([`AyniPlaytestProbe.cs`](Assets/Editor/AyniPlaytestProbe.cs) y [`AyniLocomotionProbe.cs`](Assets/Editor/AyniLocomotionProbe.cs)):** Incluyen `MeasureSlide` (patinaje de pies), `TraceSpeed` (registro de velocidad e inercia cada `0.05 s`), `Traversal` (auditoría de qué obstáculos puede saltar o trepar Yari), `GoToEncounter` (teletransporte a kanchas con rivales) y simulación completa de combates contra jefes.
- **Producción y Despliegue:** [`AyniTrailerRunner.cs`](Assets/Editor/AyniTrailerRunner.cs) (grabación automatizada en 1080p a 30 fps) y [`AyniWebBuild.cs`](Assets/Editor/AyniWebBuild.cs) (compilación optimizada WebGL para **Unity Play**).

---
*Documento de Arquitectura de Software — Proyecto Ayni: El Retorno del Guardián (`v0.8.0`).*
