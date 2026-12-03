# 🧪 PLAN DE PRUEBAS DE CALIDAD (QA) Y MATRICES DE BALANCEO
# 🌄 AYNI: EL RETORNO DEL GUARDIÁN (`v0.18.1`)

> **Documento de Aseguramiento de Calidad (QA), Balanceo Matemático y Verificación Funcional**  
> **Motor:** Unity 6 (`6000.3.23f1`) · **Herramientas de Sondeo:** `AyniPlaytestProbe`, `AyniLocomotionProbe`, `AyniObjectivesProbe`, `AyniFaunaProbe`, `AyniAgentBridge`

---

## 📌 1. OBJETIVO Y ALCANCE DEL PLAN DE PRUEBAS

El presente documento establece el protocolo de aseguramiento de calidad (QA), las matrices de balanceo matemático y los casos de prueba funcionales aplicados al videojuego **AYNI: El Retorno del Guardián (`v0.18.1`)**. Su objetivo es verificar la estabilidad técnica, la precisión del sistema de combate marcial **Rumi Maki** (turnos grupales, combos variados, cancelaciones), la fluidez de cámara y parkour (`YariTraversal`, auto-salto en carrera), el sistema de iluminación y atmósfera reactiva andina (`AyniDynamicLighting`, `AyniAtmosphereRuntime`), la transición física de envejecimiento (`Yari_Aged_Rigged.fbx`), la fauna andina viva, las misiones del camino y la reproducción fiel de música Suno y 96 voces Piper tanto en PC como en **WebGL / Unity Play**.

---

## ⚖️ 2. MATRICES DE BALANCEO MATEMÁTICO

### 2.1. Curva de Envejecimiento, Protección y Rejuvenecimiento de la "Illa" ([`IllaTalismanSystem.cs`](Assets/Scripts/Core/IllaTalismanSystem.cs) y [`AyniAgingSystem.cs`](Assets/Scripts/Player/AyniAgingSystem.cs))

El personaje principal (**Yari**) inicia la partida con **20 años** (`startingAge = 20`) y una edad límite de **75 años** (`maxAge = 75`). Cada derrota incrementa `deathCounter++` y suma `CurrentAge += deathCounter` años (`reviveDelay = 2.2 s` en `YariCombatController`, animados con golpes de tambor en [`AyniDeathAging`](Assets/Scripts/UI/AyniDeathAging.cs) durante `2.9 s` y seguidos de `1.5 s` de `reviveInvulnerability`), salvo que conserve protección del Apu (`ProtectedFalls > 0`, obtenida mediante `GrantFallProtection()` en la **Apacheta**, donde la Illa resucita sin sumar años ni aumentar `deathCounter`). Adicionalmente:
- **Predicción de caída (`AgeAfterNextFall`):** `ProtectedFalls > 0 ? CurrentAge : CurrentAge + deathCounter + 1`.
- **Envejecimiento Visual 3D (`AyniAgingSystem`):** Al superar los **35 años** (`age > 35`), Yari cambia automáticamente de `Visual_Yari_3D` a `Visual_Yari_Aged_3D` (`Yari_Aged_Rigged.fbx`, +10 años de desgaste visual).
- **Rejuvenecimiento (`Rejuvenate`) y Purificación:** Perdonar mediante **Juicio Ayni** invoca `DecreaseDeathCounter()`; liberar a las vicuñas de `K4` devuelve **2 años** (`CurrentAge` queda acotado en `Mathf.Max(20, CurrentAge - years)`) y cada **3 ofrendas** (`EveryForYear = 3`) consagradas a la Pachamama devuelven **1 año** adicional.

| Etapa Vital (`AgeStage`) | Rango de Edad | Modelo 3D Activo (`AyniAgingSystem`) | Multiplicador de Daño | Multiplicador de Velocidad | Multiplicador de Salud Máxima | Salud Efectiva (Base 100 HP) | Velocidad Carrera (Base 3.6 m/s) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Juventud (`Youth`)** | 20 – 35 años | `Visual_Yari_3D` | `1.00×` | `1.15×` (+15%) | `1.00×` (100%) | **100 HP** | **4.14 m/s** |
| **Madurez (`Prime`)** | 36 – 55 años | `Visual_Yari_Aged_3D` | `1.25×` (+25%) | `1.00×` (Base) | `0.85×` (-15%) | **85 HP** | **3.60 m/s** |
| **Maestro Anciano (`Elder`)** | 56 – 75 años | `Visual_Yari_Aged_3D` | `1.60×` (+60%) | `0.85×` (-15%) | `0.60×` (-40%) | **60 HP** | **3.06 m/s** |

#### Progresión Acumulada de Edad por Muertes Consecutivas (Sin Purificación Ayni ni Bendición del Apu)
| N° de Muerte Consecutiva | Valor de `deathCounter` | Años Perdidos en esa Caída | Edad Resultante de Yari | Etapa Vital Activa |
| :---: | :---: | :---: | :---: | :--- |
| Inicio | `0` | `0` | **20 años** | `Youth` (`Visual_Yari_3D`) |
| 1ª Muerte | `1` | `+1` | **21 años** | `Youth` |
| 2ª Muerte | `2` | `+2` | **23 años** | `Youth` |
| 3ª Muerte | `3` | `+3` | **26 años** | `Youth` |
| 4ª Muerte | `4` | `+4` | **30 años** | `Youth` |
| 5ª Muerte | `5` | `+5` | **35 años** | `Youth` |
| 6ª Muerte | `6` | `+6` | **41 años** | `Prime` (Cambia a `Visual_Yari_Aged_3D`) |
| 7ª Muerte | `7` | `+7` | **48 años** | `Prime` |
| 8ª Muerte | `8` | `+8` | **56 años** | `Elder` (Cambio de etapa) |
| 9ª Muerte | `9` | `+9` | **65 años** | `Elder` |
| 10ª Muerte | `10` | `+10` | **75 años** | **Muerte Definitiva (`OnTrueDeath`)** |

---

### 2.2. Parámetros de Combate, Defensa y Turnos de IA ([`YariCombatController.cs`](Assets/Scripts/Player/YariCombatController.cs) y [`StructureSystem.cs`](Assets/Scripts/Combat/StructureSystem.cs))

| Parámetro Técnico | Valor en Código | Comportamiento y Regla de Negocio |
| :--- | :---: | :--- |
| **Daño Base Ataque Ligero / Pesado** | `18.0 HP` / `35.0 HP` | Cadencia `lightStrikeSpeed = 1.3×` (`lightWindup = 0.26 s`, `followThrough = 0.20 s`, `recover = 0.46 s`) y pesado `1.2×` (`heavyWindup = 0.46 s`, `followThrough = 0.30 s`, `recover = 0.66 s`). |
| **Memoria, Reinicio y Alcance Marcial** | `0.30 s` / `0.60 s` / `120°` | `inputBufferTime = 0.30 s`, `comboResetTime = 0.60 s`, `attackRange = 2.0 m`, arco `120°`, auto-encare `autoFaceRange = 3.5 m`, tope de paso `lungeStopDistance = 1.3 m` y asistencia `attackReachAssist = 0.4 m`. |
| **Cancelación de Cola de Golpe** | Post-impacto | Al terminar la ventana `followThrough` tras el impacto, pulsar Guardia o mover el stick cancela la recuperación restante del clip (`attackBlendTime = 0.09 s`). |
| **Ventana de Desvío (*Parry*)** | `0.22 s` | Si se activa Guardia dentro de `0.22 s` antes del golpe, anula el daño e inflige `35` de postura al rival. |
| **Ventana Esquiva (*Duck / Jump*)** | `0.45 s` | Invulnerabilidad en el sitio ante ataques altos (`Duck`) o barridos bajos (`Jump` / trampas de lazo). |
| **Ventana Balanceo (*Sway L/R*)** | `0.36 s` | Invulnerabilidad lateral ante cualquier ataque (incluidos dardos de cerbatana). |
| **Bono de Contraataque** | `1.60×` (+60%) | Durante `0.80 s` tras una esquiva o *Parry*, el siguiente golpe multiplica por `1.6` su daño a la postura. |
| **Recuperación de Estructura** | `18.0 pts/s` | Se inicia tras `1.20 s` sin recibir daño en la barra de postura. |
| **Duración de Postura Rota** | `4.00 s` | Estado `Stunned` en rivales comunes (`HoldBroken = true` indefinido en Jefes y Capitán del Tambo). |
| **Turnos Grupales de IA (`v0.17`–`v0.18.1`)** | `0.70–1.15 s` | `EnemyController.nextGroupAttackAt` escalona ataques entre rivales; tras aturdir a Yari dentro de un combo deja `+0.42 s` (`BeginComboStep`) para reaccionar. |
| **Selección Direccional y Patada Trasera** | `6.0 m / 55°` · `2.6 m / >115°` | Dirige golpes hacia el rival indicado con stick/WASD o ejecuta `Atk_BackKick` sin girar antes. |
| **Inercia y Giro Fluido en Curva (`v0.10.0`)** | `20 m/s²` / `26 m/s²` | Acelera y frena con inercia; gira corriendo en curvas sin perder velocidad (frena solo en media vuelta). |

---

### 2.3. Balanceo de Rivales, Prefab del General Sayri, Capitán y Amaru ([`EnemyController.cs`](Assets/Scripts/Enemy/EnemyController.cs), [`AmaruHunter.cs`](Assets/Scripts/Enemy/AmaruHunter.cs) y [`AyniTamboCaptain.cs`](Assets/Scripts/World/AyniTamboCaptain.cs))

| Entidad / Fase | Salud Máxima (HP) | Estructura Máxima | Daño Base | Cooldown / Cadencia | Velocidad | Mecánicas, Combos y Configuración |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Rastreador (`K1`)** | `150 HP` | `100 pts` | `15 HP` | `2.00 s` | `3.20 m/s` | 5 combos ágiles; uno huye con el quipu en `K1` (`3.1 m/s`, fuga a `60 m` o `30 s`). |
| **Saqueador (`K2`)** | `150 HP` | `100 pts` | `15 HP` | `2.00 s` | `3.20 m/s` | 5 combos pesados con empujón, cabezazo y volea en `K2`. |
| **Guardia del Tambo (`K3`)** | `150 HP` | `100 pts` | `15 HP` | `2.00 s` | `3.20 m/s` | Combos de guardia en `K3`; patrullan por parejas el Qhapaq Ñan (`AyniRoadPatrols`). |
| **Capitán del Tambo (`K3`)** | `240 HP` (`×1.6`) | `150 pts` (`×1.5`) | `17.25 HP` (`×1.15`) | `2.00 s` | `3.20 m/s` | Mini-jefe inmortal (`Unkillable`) con penacho rojo; entra `1 s` tras caer sus guardias y abre mini **Juicio Ayni** (`Perdón`: chicha + 1 Cazador menos; `Venganza`: Champi `+20%` daño vs. Amaru). |
| **Cazador de Élite (`K4`)** | `150 HP` | `100 pts` | `15 HP` | `2.00 s` | `3.20 m/s` | Custodio de la Portada (`K4`); soporta *Segundo Aliento* (`SecondWinds`) y refuerza a Amaru en Fase 2. |
| **General Sayri (Prólogo / Prefab Base)** | `250 HP` | `150 pts` | `25 HP` (`30` postura) | `Windup 0.50 s` / `Rec. 0.65 s` | `3.20 m/s` | Malla PBR riggeada de `2.15 m` (`radius = 0.52 m`), `aggroRange = 22 m` y caminata `Sayri_Walk` (`SetupSayri`). |
| **Jefe: Amaru (Fase 1)** | `380 HP` | `150 pts` | `15 HP` | `2.00 s` | `3.20 m/s` | 5 combos tácticos; patrulla el estribo (`AyniBossIntro`) y al vaciar HP dispara `PhaseTransitionRoutine`. |
| **Jefe: Amaru (Fase 2 · Desatado)** | `460 HP` | `150 pts` | `18 HP` (`×1.2`) | `1.44 s` (`×0.72`) | `3.68 m/s` (`×1.15`) | Aura de brasas, salto atrás de `5.5 m`, ráfagas de **4 dardos envenenados** (`0.30 s` entre dardos, modulables por Cóndor `+0.35 s`, Chumpi `×0.5` veneno, Quipu y Killa `-40%` postura) + **Juicio Ayni** al `≤ 40%` HP. |

> **Nota de Integridad Espacial y Fauna Guardiana (`SampleScene.unity`):** La escena mantiene jerarquía ordenada de rocas, encuadre calibrado de `Main Camera`, el pasillo de límites `AyniLevelBounds` del inicio al puente y los 8 pumas territoriales `Puma_Tripo.fbx` con respuesta de manada (`PumaTerritory`).

---

## 🦶 3. AUDITORÍA DE LOCOMOCIÓN Y MEDICIÓN ANTI-PATINAJE

Mediante la herramienta [`AyniLocomotionProbe.MeasureSlide`](Assets/Editor/AyniLocomotionProbe.cs) y `TraceSpeed` se auditó en tiempo real la correspondencia entre el desplazamiento del `CharacterController`, la curva de aceleración/frenada y la cobertura real de los pies en los clips de Mixamo horneados en `YariAttackTimings.asset`:

| Prueba de Movimiento | Cobertura del Clip a `1×` | Tope de Cadencia (`maxCadence`) | Velocidad Medida (Illa Joven `1.15×`) | Deslizamiento / Patinaje Medido | Criterio de Calidad |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Caminar (Stick al 50%)** | `1.07 m/s` (1.17 s) | `0.70× – 1.30×` | `1.23 m/s` | **1 %** | Excelente (`< 10%`) |
| **Correr (Stick a fondo / Teclado)** | `3.70 m/s` (0.53 s) | `1.05×` | `4.14 m/s` | **2 % – 9 %** | Excelente (`< 10%`) |
| **Sprint (`RT` / `L3` / `Shift`)** | `3.96 m/s` (0.53 s) | `1.30×` | `5.60 m/s` | **3 % – 9 %** | Excelente (`< 10%`) |
| **Caminata Agachado (`C` / `B`)** | `0.95 m/s` (1.03 s) | `1.40×` | `1.27 m/s` | **~10 %** | Aceptable (`≤ 10%`) |
| **Fijado Lateral Izquierdo (`Strafe L`)** | `3.01 m/s` (0.67 s) | `1.30×` | `2.69 m/s` | **5 %** | Excelente (`< 10%`) |
| **Fijado Lateral Derecho (`Strafe R`)** | `2.37 m/s` (0.67 s) | `1.30×` | `2.76 m/s` | **3 %** | Excelente (`< 10%`) |
| **Fijado Hacia Atrás (`Walk Back`)** | `1.67 m/s` (0.80 s) | `1.30×` | `2.33 m/s` | **10 %** | Aceptable (`≤ 10%`) |
| **Fijado Hacia el Rival** | `3.70 m/s` (0.53 s) | `1.05×` | `4.03 m/s` | **4 %** | Excelente (`< 10%`) |

---

## ✅ 4. MATRIZ DE CASOS DE PRUEBA FUNCIONALES (TEST CASES)

| ID | Módulo / Componente | Descripción del Caso de Prueba | Pasos de Ejecución | Resultado Esperado | Estado |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **TC-01** | `AyniPrologue` / `AyniPrologueCast` | Ejecución y omisión del prólogo *"La Noche de las Cenizas"* con modelo 3D riggeado de Sayri | 1. Iniciar Play Mode con prólogo activo.<br>2. Verificar presencia del modelo PBR `GeneralSayri_Rigged.fbx` (`2.15 m`, sin re-tintado) caminando con `Sayri_Walk` junto a su escolta y fuego.<br>3. Verificar láminas visuales del Pacto y Despertar.<br>4. Reiniciar y pulsar `Tab`/`Esc`/`Menu`. | Sayri avanza con materiales PBR íntegros sobre los tablones del puente colgante, se muestran las tarjetas del pacto con la Illa y al omitir se posiciona a Yari con la `Main Camera` calibrada al inicio del camino. | **PASS** |
| **TC-02** | `AyniInput` / `AyniTutorial` | Conmutación dinámica entre Teclado/Ratón y Mando de Xbox + apertura en primer combate | 1. Avanzar hasta la primera kancha.<br>2. Verificar apertura automática del tutorial en el primer encuentro.<br>3. Presionar un botón del mando Xbox. | El tutorial se abre al entrar en combate por primera vez y `AyniInput.UsingGamepad` cambia todas las leyendas en caliente a botones de Xbox. | **PASS** |
| **TC-03** | `YariTraversal` | Parkour contextual estilo Sifu (Salto de valla, Trepada y Salto de hueco) | 1. Pulsar `Espacio` / `A` en terreno llano sin obstáculos.<br>2. Pulsar `Espacio` / `A` frente a tronco o murete bajo (`0.3–1.3 m`).<br>3. Pulsar frente a cornisa media (`1.3–2.4 m`). | En llano no salta en vacío; frente a tronco bajo ejecuta `Traversal_Vault` (`0.55 s`) apoyando la mano; frente a cornisa ejecuta `Traversal_Climb` (`0.78 s`). | **PASS** |
| **TC-04** | `AyniAbyssRescue` | Muerte por caída a la garganta y rescate de la Illa | 1. Saltar hacia el cañón profundo (`y < -3 m`). | La cámara permanece arriba mostrando `Fall_Back` a cámara lenta, suena el chapuzón en el río y Yari resucita en el último suelo firme sumando años. | **PASS** |
| **TC-05** | `YariCombatController` | Desvío Perfecto (*Parry*), cancelación de recuperación y bono de contraataque | 1. Lanzar un golpe ligero y pulsar Guardia inmediatamente tras el impacto.<br>2. Ejecutar *Parry* (`< 0.22 s`) y contraatacar en `< 0.8 s`. | La guardia cancela la cola de recuperación del golpe al instante; el *Parry* anula el daño, inflige `35` de postura al rival y otorga bono `×1.6`. | **PASS** |
| **TC-06** | `AyniAnimationForge` / `FootIK` | Esquivas en el sitio (`Duck`, `Jump`, `Sway`) con etiqueta `SinIK` | 1. Mantener Guardia sobre pendiente.<br>2. Ejecutar `Guardia + Abajo`, `Arriba`, `Izquierda` y `Derecha`. | Yari no se desplaza del sitio; la etiqueta `SinIK` inhibe `FootIK` y `AndeanCombatStanceModifier`, evitando encogimiento de piernas. | **PASS** |
| **TC-07** | `YariCombatController` | Elección direccional de rival con stick y patada trasera | 1. Rodearse de dos rivales.<br>2. Inclinar el stick hacia el rival a la espalda (`>115°`, `<2.6 m`) y pulsar ataque ligero. | Yari ejecuta `Atk_BackKick` hacia atrás sin girarse primero y posteriormente encara al enemigo golpeado. | **PASS** |
| **TC-08** | `AyniEncounterSite` / `AyniDynamicLighting` | Activación de las 4 Kanchas Incas (`K1` a `K4`) y transición lumínica | 1. Avanzar por el Qhapaq Ñan y entrar al patio de cada kancha.<br>2. Derrotar a los rivales del recinto. | Los rivales se activan al cruzar el umbral, la iluminación transiciona a *Combate en Kancha*, suenan los tambores y al despejar vuelve a *Hora Dorada*. | **PASS** |
| **TC-09** | `EnemyController` / `AyniBossPhaseDirector` | Transición cinemática a la Segunda Fase de Amaru e iluminación de brasas | 1. Vaciar los `380 HP` de la primera barra de Amaru en la plaza principal. | Amaru cae a cámara lenta, la cámara orbita 360°, ruge (`Gen_Roar`), el cielo pasa a *FaseDosBrasas* (`#FF8C42`), gana aura de fuego y rellena `460 HP`. | **PASS** |
| **TC-10** | `AmaruHunter` / `AyniBossBarks` | Ráfaga de 4 dardos envenenados en Fase 2 y réplicas en combate | 1. En Fase 2, mantener distancia media frente a Amaru. | Amaru salta `5.5 m` atrás, brilla en verde (`0.5 s`), dispara **4 dardos** consecutivos (`0.30 s`) con provocaciones y aplica viñeta verde al impactar. | **PASS** |
| **TC-11** | `AyniJudgment` / `AyniPurificationManager` | Resolución del Juicio Ayni por el camino de la Venganza (`F` / `B`) | 1. En Fase 2 con Amaru `≤ 40%` HP, romper su postura (`150 pts`).<br>2. Pulsar `F` / `B` (Venganza). | El tiempo baja a `0.15×`; Yari ejecuta un remate letal, la iluminación pasa a *OcasoVenganza*, cae ceniza sobre el valle y se muestra el resumen final. | **PASS** |
| **TC-12** | `AyniReforestation` / `AyniBurntForest` | Resolución del Juicio Ayni por Perdón (`X` / `A`), ODS 15 y reverdecimiento de selva | 1. En el Juicio Ayni de Amaru, pulsar `X` / `A` (Perdón Ayni). | Amaru es desarmado, los rivales restantes se rinden (`StandDown`), la luz pasa a *AmanecerAyni*, llueve, brota el bosque y reverdecen los 61 árboles y la selva quemada (`Selva_Mallas.asset`). | **PASS** |
| **TC-13** | `AyniAudio` / `AyniFootsteps` | Reproducción de los 45 SFX, pasos por zancada y desactivación de gritos | 1. Caminar, correr, golpear, bloquear y liberar fauna/jaulas. | Todos los clips `.wav` de `Resources/AyniAudio/` suenan sin referencias nulas, los pasos coinciden con el apoyo y `GruntsEnabled = false` evita gritos sintéticos molestos. | **PASS** |
| **TC-14** | `AyniPauseMenu` / `AyniHud` | Persistencia de volúmenes y panel de controles oculto por defecto (`H` / Cruceta Arriba) | 1. Iniciar partida y verificar que el panel de controles inicia oculto.<br>2. Pulsar `H` / `Cruceta ↑` para desplegarlo.<br>3. Ajustar volúmenes en `Esc` y reiniciar. | El HUD luce limpio mostrando solo la pastilla `[H] Controles`; al pulsarla se despliega la tarjeta y los volúmenes persisten en `PlayerPrefs`. | **PASS** |
| **TC-15** | `AyniWebBuild` | Ejecución en navegador WebGL (Unity Play) | 1. Abrir la compilación WebGL en navegador.<br>2. Verificar texturas de vegetación (`Resources/AyniVegetacion`) y controles. | La descarga comprimida Gzip (~68 MB) carga correctamente y las hojas de queñua/cantuta mantienen su recorte alfa sin cuadros opacos. | **PASS** |
| **TC-16** | `AyniRumble` / `ThirdPersonSifuCamera` | Sacudida direccional de cámara y vibración XInput en impactos | 1. Conectar mando Xbox en Windows.<br>2. Ejecutar golpe ligero, golpe pesado, *Parry* y ruptura de postura. | La cámara aplica un *punch* direccional con ruido Perlin y los motores izquierdo/derecho del mando vibran con intensidades diferenciadas. | **PASS** |
| **TC-17** | `AyniFireLight` / `AyniRayosSol.shader` | Parpadeo orgánico de 24 antorchas, 5 fogatas y 6 rayos volumétricos | 1. Recorrer la aldea de Urqupampa desde el inicio hasta la plaza de Amaru. | Las 29 luminarias oscilan suavemente con ruido Perlin sin caer en *frame drops* y los 6 haces solares se desvanecen al acercar la cámara. | **PASS** |
| **TC-18** | Fauna 3D, Territorial y Depuración | Sustitución de estatuas de llamas, pumas Tripo (`PumaTerritory`) y depuración de tigres | 1. Iniciar Play y revisar las antiguas llamas de `Llama.obj`.<br>2. Golpear un puma en los bordes (`Puma_Tripo.fbx`).<br>3. Verificar ausencia de `Assets/Tiger/`. | `AyniStaticLlamaSwap` sustituye las estatuas por llamas 3D animadas; los pumas nunca mueren sino que huyen heridos `8 s` mientras la manada defiende su territorio (*ODS 15*). | **PASS** |
| **TC-19** | `MenuController` / `MainMenu.unity` | Arranque desde el Menú Principal, fondo a pantalla completa y transición a escena jugable | 1. Abrir `Assets/MianMenu/MainMenu.unity` (índice `0` en Build Profiles).<br>2. Verificar fondo `fondo.jpg`, tipografía `JosefinSans-SemiBold SDF` y respuesta del `EventSystem` sobre *Nuevo Juego, Opciones, Créditos* y *Salir*.<br>3. Pulsar *Nuevo Juego*. | El menú renderiza sin recortes en relación de aspecto panorámica, los botones responden a puntero/interacción y `MenuController.NewGame()` carga limpiamente `SampleScene` (índice `1`). | **PASS** |
| **TC-20** | `MainMenuPanels` / `MenuButtonFeedback` | Paneles de Opciones (audio separado, pantalla completa, resolución), restablecer y Créditos | 1. Pasar el puntero y hacer clic en los botones de `MainMenu`.<br>2. Abrir *Opciones*, cambiar volúmenes, pantalla completa y resolución; reiniciar y validar `Restablecer`.<br>3. Abrir *Créditos*. | Los botones escalan y tiñen en dorado con sonido UI; las preferencias persisten en `PlayerPrefs` (incluyendo resolución) y la pantalla de *Créditos* desplaza los integrantes automáticamente. | **PASS** |
| **TC-21** | `AyniInkaUI` / `AyniDeathAging` / `AyniAgingSystem` | HUD minimalista inca, pantalla de muerte año a año y cambio a Yari Maduro (`> 35` años) | 1. Ejecutar `HurtYari` o `TestResurrectionAging` hasta superar los 35 años.<br>2. Observar `AyniDeathAging` y el medallón de la Illa. | El HUD exhibe chakana, tocapu y aviso rojo de próxima caída; `AyniDeathAging` cuenta año a año con tambor (`2.9 s`) y `AyniAgingSystem` activa `Visual_Yari_Aged_3D` al pasar de 35 años. | **PASS** |
| **TC-22** | `AyniBossIntro` / `AyniRivalAmbient` / `EnemyController` | Presentación de Amaru en el puente, rutinas ambientales, patrullas y combate por turnos | 1. Observar rivales antes de entrar en `K1`–`K4` y patrullas del camino.<br>2. Enfrentar grupos con `2+` rivales.<br>3. Acercarse a `26 m` de Amaru en el estribo. | Los rivales patrullan/descansan visibles, atacan por turnos (`0.70–1.15 s`) dejando `+0.42 s` tras aturdir a Yari; Amaru espera en el puente, ruge al ver a Yari y se salta con `Tab`/`Esc`/`Menu`. | **PASS** |
| **TC-23** | `ThirdPersonSifuCamera` / `YariTraversal` / `YariCombatController` | Cámara bajo techo y muros (`Unblocked`), giro fluido corriendo y auto-salto en carrera | 1. Entrar dentro de una casa en `K1`–`K3` y pegar la cámara contra un muro.<br>2. Correr trazando curvas y directo hacia `O1` o `O5`. | La cámara no atraviesa muros ni terreno, se encuadra sobre el hombro bajo techo (`UpdateIndoor`), Yari gira corriendo sin tirones y salta automáticamente obstáculos bajos. | **PASS** |
| **TC-24** | `FAUNA_ANDINA.md` / `AyniFauna3DSetup` / `AyniLevelBounds` | Fauna andina animada y pasillo límite del nivel | 1. Acercarse a cóndores, llamas, alpacas, vicuñas y vizcachas.<br>2. Intentar retroceder tras el inicio o salir por el borde lateral `1.5 s`. | Las pezuñas/alas siguen su paso sin patinar (`AyniFaunaProbe`), vicuñas y vizcachas huyen primero, y `AyniLevelBounds` avisa a `5 m` enviando un puma si se insiste en salir. | **PASS** |
| **TC-25** | `AyniQuipuChase` / `AyniLlamaCorral` / `AyniWeaversFire` | Misiones de `K1` y `K2` (quipu, corral de llamas y casa en llamas) | 1. Interceptar o dejar huir al Rastreador del quipu.<br>2. Mantener `V`/`LT` en la tranca del corral (`1.3 s`) y en la puerta ardiente (`1.6 s`, límite `55 s`). | Recuperar el quipu activa el anillo lector en Amaru; si escapa, surgen trampas en la plaza. Las llamas curan y dan 1 ofrenda; salvar a las tejedoras da *Chumpi* (`×0.5` veneno). | **En Revisión** *(balance manual de `55 s` con refuerzos)* |
| **TC-26** | `AyniTamboCaptain` / `AyniApacheta` / `AyniCaptiveCages` / `AyniAmaruQuipus` / `AyniOfferings` | Misiones de `K3`, Apacheta, `K4`, 4 quipus de Amaru y 6 ofrendas | 1. Resolver el mini Juicio del Capitán del Tambo (`Perdón` o `Venganza`) y visitar la Apacheta.<br>2. Abrir jaulas de `K4`, leer los 4 quipus ocultos y recoger ofrendas. | Perdonar al capitán activa bendición del Apu (`ProtectedFalls`), chicha y `-1` Cazador (si se ejecuta, la apacheta rechaza por *Hucha* y otorga Champi `+20%`); aliados/Killa/ofrendas alteran el duelo. | **PASS** |
| **TC-27** | `AyniLevelMusic` / `AyniVoice` | Pistas Suno sin mezcla disonante y 96 voces Piper sincronizadas por hash | 1. Pasar de exploración a combate y entrar al duelo de Amaru.<br>2. Escuchar diálogos alternando teclado (`[V]`) y mando (`[LT]`). | El combate arranca en el golpe fuerte de la pista sin cruzar tempos y retoma exploración donde se quedó; `AyniVoice` baja música al `55%` y reproduce la misma voz ignorando teclas entre corchetes. | **PASS** |
| **TC-28** | `Atmosfera/` (`AyniAtmosphereRuntime`) / `AyniVisualPolish` | Gradación de color, motas flotantes y sombras de nubes según el clima dinámico | 1. Recorrer los 5 climas mediante `Ayni > Iluminación > En Play`. | Los volúmenes aditivos, motas/brasas y cookies de nubes transicionan suavemente sincronizados con `AyniDynamicLighting` sin quemar el *bloom* en Fase 2 ni alterar `MainMenu`. | **PASS** |
| **TC-29** | [`AyniTrailerRunner.cs`](Assets/Editor/AyniTrailerRunner.cs) / [`montar_pitch.py`](Herramientas/Video/montar_pitch.py) | Captura `1080p` a `30 fps` con `AudioRenderer` y montaje de placas con subtítulos *(integrado vía `e99538d`)* | 1. Ejecutar `AyniTrailer.GameViewHD`, `Arm prologo` y `Shot pitch_jefe` directamente desde `main`.<br>2. Ejecutar [`placas_pitch.py`](Herramientas/Video/placas_pitch.py) y [`montar_pitch.py`](Herramientas/Video/montar_pitch.py) con `ffmpeg`. | `AudioRenderer` desactiva `audioMasterMute` para grabar música/SFX sin ceros, `GodLoop` y `PreparePitch` evitan bloqueos del tutorial y `montar_pitch.py` produce MP4 H.264 + AAC `48 kHz` sincronizado. | **PASS** *(en `main`, `e99538d`)* |

---

## 🤖 5. PROTOCOLO DE PRUEBAS AUTOMATIZADAS (`AyniAgentBridge` y Sondas de Editor)

El proyecto dispone de un protocolo de verificación reproducible mediante comandos enviados a `UserSettings/AyniAgent/cmd.txt`, complementado por sondas dedicadas para combate, envejecimiento 3D, misiones del camino y fauna:

```text
refresh
call Ayni.Editor.AyniStoryMenu.SetPrologue 0
play
wait 2
call Ayni.Editor.AyniPlaytestProbe.CloseTutorial
call Ayni.Editor.AyniPlaytestProbe.TestAgingSwap
call Ayni.Editor.AyniLocomotionProbe.TraceRun 2
call Ayni.Editor.AyniFaunaProbe.Watch llama 0 caminar 8 0.25 4 1.2
call Ayni.Editor.AyniObjectivesProbe.Report
call Ayni.World.AyniLlamaCorral.TestFree
call Ayni.World.AyniOfferings.TestTake 1
call Ayni.World.AyniAmaruQuipus.TestLearnAll
call Ayni.Editor.AyniPlaytestProbe.PlaceYariNearBoss 3 0
call Ayni.Editor.AyniPlaytestProbe.HitBoss 400 0
wait 7
call Ayni.Editor.AyniPlaytestProbe.HitBoss 300 999
wait 3
call Ayni.Core.AyniInput.Simulate Mercy 0.15
wait 8
screenshot verificacion_ods15_reforestacion 3
stop
```

> **Sondas adicionales disponibles en Play:** `AyniPlaytestProbe.TestResurrectionAging` (ciclo completo de resurrección y cambio a Yari Maduro), `AyniPlaytestProbe.HurtYari`, `AyniPlaytestProbe.ListRivals`, `AyniPlaytestProbe.ListFauna`, `AyniObjectivesProbe.ClearSite <1..4>`, `AyniObjectivesProbe.GoToCage <0..2>`, `AyniTamboCaptain.TestBreak` / `TestResolve`, `AyniApacheta.TestOffer`, `AyniFaunaProbe.GaitSpeed` / `ClipBones`, y `AyniClimateLiveMenu` (menú *Ayni > Iluminación > En Play*).

---

## 🩺 6. SEGUIMIENTO DE INCIDENCIAS CONOCIDAS Y PENDIENTES (`v0.18.1`)

| ID | Componente | Descripción de la Incidencia / Pendiente | Severidad | Acción Planificada |
| :--- | :--- | :--- | :---: | :--- |
| **`BAL-01`** | [`AyniWeaversFire.cs`](Assets/Scripts/World/AyniWeaversFire.cs) | La cuenta atrás de `55 s` en `K2` puede resultar demasiado exigente con refuerzos si los golpes cortan al `50%` el progreso de `V` / `LT`. | Media | Prueba manual con jugadores y cambio sugerido a pausa limpia del progreso durante el impacto (`MISIONES_Y_RECOMPENSAS_NIVEL_1.md` §11). |
| **`PRO-01`** | [`AyniBossIntro.cs`](Assets/Scripts/Story/AyniBossIntro.cs) | El duelo con Amaru inicia por cercanía sin bloquear antes la entrada si el jugador omite *kanchas* previas. | Baja / Diseño | Decidir en equipo si el estribo del puente exige liberar `K4` o mantiene acceso abierto (`DISENO_NIVELES_2_AL_5.md` §7). |
| **`ART-01`** | `AyniPrologue` | En el golpe inicial del prólogo, Sayri ataca parcialmente fuera de cuadro antes de arrojar a Yari. | Baja / Visual | Encuadrar el modelo `GeneralSayri_Rigged.fbx` en la toma previa a la caída. |
| **`GIT-01`** | [`placas_pitch.py`](Herramientas/Video/placas_pitch.py) / `feat/video-pitch` | Integración en `main` de `6828933` (`AudioRenderer`) y `65bd9e4` (`Herramientas/Video/`). | **Cerrado (`e99538d`)** | **Fusionado en `main` el `1 de diciembre` (`e99538d`).** Solo queda pendiente migrar tipografías Windows a `OFL` si se compila en Linux. |

---
*Documento de Aseguramiento de Calidad (QA) — Proyecto Ayni: El Retorno del Guardián (`v0.18.1`).*
