# 🌄 AYNI: EL RETORNO DEL GUARDIÁN

[![Unity 6](https://img.shields.io/badge/Unity-6000.3.23f1-blue.svg)](https://unity.com/)
[![Render Pipeline](https://img.shields.io/badge/URP-Universal%20Render%20Pipeline-green.svg)](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@latest)
[![Genre](https://img.shields.io/badge/Genre-3D%20Beat%20'em%20up%20%7C%20Martial%20Arts-orange.svg)](#)
[![Version](https://img.shields.io/badge/Version-v0.18.1-brightgreen.svg)](CHANGELOG.md)

**AYNI: El Retorno del Guardián (`v0.18.1`)** es un videojuego tridimensional de acción y combate táctico en tercera persona (estilo *Sifu* / *Beat 'em up*) ambientado en un mundo andino mítico del Tawantinsuyu. El jugador encarna a **Yari**, el último guardián que recorre `630 m` del Qhapaq Ñan tras la traición del General Sayri para auxiliar a las comunidades del Antisuyo, descifrar el pasado de **Amaru el Cazador** y restaurar el equilibrio bajo la ley de reciprocidad del **Ayni**.

---

## 🎮 Mecánicas Principales (Inspiradas en Sifu)

1. **Sistema de Estructura / Postura (Posture / Structure Bar):**
   - El combate se decide por la postura tanto como por la vida: golpear y desviar ataques llena la barra de Estructura del oponente hasta habilitar el juicio o remate (*Takedown*).
   - Los rivales atacan por turnos grupales (`0.70–1.15 s` entre golpes), ejecutan combos variados con `11` animaciones de ataque y respetan una ventana mínima de `+0.42 s` tras aturdir a Yari para permitir esquivar o desviar.
2. **Defensa Táctica, Cancelación de Golpes y Evasiones (Avoid System):**
   - **Guardia (`Clic Derecho` / `G` / `LB`):** Bloquea impactos a costa de estructura propia, corta de inmediato la recuperación tras conectar un golpe y activa el **Desvío Perfecto (*Parry*)** al defender en el último instante (`0.22 s`).
   - **Esquivas (*Avoid / Slip*):** Agacharse (`S`), dar un saltito (`W` / `Espacio`) o balancearse lateralmente (`A` / `D`) sin moverse del sitio para abrir un contraataque con `+60%` de daño a la postura.
3. **Parkour Contextual Estilo Sifu (`YariTraversal`):**
   - Sin salto libre: `Espacio` / `A` franquea troncos y muros bajos (`0.3–1.3 m`), sube plataformas y trepa cornisas (`1.3–2.4 m`); al correr con `Shift`, Yari salta automáticamente los obstáculos bajos sin perder impulso y puede realizar saltos largos sobre huecos (`~3.6 m`).
4. **Talismán Sagrado "Illa" y Envejecimiento 3D (`IllaTalismanSystem` / `AyniAgingSystem`):**
   - Al caer en combate, la Illa revive a Yari consumiendo años de vida en una pantalla ceremonial (`AyniDeathAging`, de `20` a `75` años): aumenta su poder de ataque, pero reduce su salud máxima.
   - Al superar los **35 años**, el modelo cambia automáticamente a **Yari Maduro** (`Yari_Aged_Rigged.fbx`). Las ofrendas y la bendición de la **Apacheta** (`ProtectedFalls`) permiten proteger caídas y rejuvenecer (`Rejuvenate`).
5. **Arte Marcial Ancestral "Rumi Maki":**
   - Encadenamientos de golpes directos, codazos, patadas circulares, patadas hacia atrás contra ataques por la espalda y remates inspirados en el combate andino (*Rumi Maki* / *Takanakuy*).
6. **Reciprocidad Moral, Misiones del Camino y Mundo Vivo:**
   - Cuatro *Kanchas* con misiones interconectadas (`AyniQuipuChase`, corral de llamas `AyniLlamaCorral`, rescate de tejedoras `AyniWeaversFire`, mini juicio del Capitán del Tambo `AyniTamboCaptain`, Apacheta y jaulas de fauna `AyniCaptiveCages`), `4` quipus de Amaru/Killa, `7` ofrendas a la Pachamama, fauna andina reactiva (`FAUNA_ANDINA.md`), atmósfera por clima, música adaptativa Suno y `96` voces en castellano generadas con Piper.

---

## 🕹️ Controles del Jugador (Yari)

| Acción | Teclado & Ratón | Mando Xbox / Descripción |
| :--- | :--- | :--- |
| **Moverse (Trotar)** | `W` `A` `S` `D` | Stick izq. — Movimiento en 3ª persona relativo a la cámara |
| **Correr / Esprintar** | `Shift Izquierdo` (mantener) | Stick a fondo (correr) / `RT` o `L3` (sprint) con auto-salto en obstáculos bajos |
| **Agacharse / Cuclillas** | `C` (alternar) o `Ctrl Izq` (mantener) | `B` — Reduce el perfil de colisión y activa sigilo |
| **Saltar obstáculo / Trepar** | `Espacio` | `A` — Parkour contextual sobre obstáculos (`0.3–1.3 m`), trepa (`1.3–2.4 m`) o salto largo |
| **Guardia / Bloqueo** | `Clic Derecho` o `G` (mantener) | `LB` — Planta la postura, corta recuperación de golpe y ejecuta *Parry* en el último instante |
| **Esquivas Estilo Sifu** | Guardia + `S` / `W`·`Espacio` / `A`·`D` | `LB` + stick ↓ (agachada), ↑/`A` (saltito) o ← → (balanceo lateral) sin moverse del sitio |
| **Ataque Ligero / Pesado** | `Clic Izquierdo` / `Q` o `E` | `X` (combinación rápida Rumi Maki) / `Y` (patada pesada rompedora de postura) |
| **Fijar rival** | `Tab` o `Clic central` | `RB` o `R3` — Fija cámara y objetivo sobre el oponente seleccionado |
| **Interactuar (Misiones / Quipus)** | `V` (mantener) | `LT` — Abre jaulas, suelta trancas del corral, rescata tejedoras, lee quipus y ofrece en la Apacheta |
| **Juicio Ayni (Venganza / Perdón)** | `F` (Venganza) / `X` (Ayni) | `B` (botón rojo) / `A` (botón verde) — Decisión moral ante el Capitán del Tambo o Amaru |
| **Controles / Tutorial / Pausa** | `H` / `F1` / `Tab`·`Esc` (`R` reintentar) | `Cruceta ↑` (controles) · `View` (tutorial) · `Menu` (saltar escena o abrir pausa) |

**Mando de Xbox:** compatibilidad completa con **vibración háptica XInput** (`AyniRumble`) y detección automática de iconos en HUD según el último dispositivo pulsado. Tabla detallada en [CONTROLES.md](CONTROLES.md).

---

## 🏔️ Requisitos del Proyecto

- **Motor:** Unity 6 (`6000.3.23f1` o superior)
- **Pipeline de Renderizado:** Universal Render Pipeline (URP)
- **Plataformas:** PC (Windows / Linux / macOS) y Navegador Web (WebGL)

---

## 🚀 Instalación y Ejecución

1. Clona el repositorio:
   ```bash
   git clone https://github.com/Brayan09r/Ayni-El-Retorno-del-Guardian.git
   ```
2. Abre **Unity Hub** y añade el proyecto seleccionando la carpeta raíz.
3. Abre el proyecto en Unity 6.
4. En el menú superior de la barra de herramientas, ejecuta (si deseas regenerar la configuración del nivel):
   - `Ayni` ➔ `2. Integrar Combate en el Mapa de Caminos`
5. Para iniciar el flujo completo del juego, abre la escena del menú principal en `Assets/MianMenu/MainMenu.unity` y pulsa **Play (▶)** (al elegir **Nuevo Juego**, `MenuController` cargará la escena del nivel). También puedes abrir directamente `Assets/network of paths/Scenes/SampleScene.unity` para pruebas rápidas en el cañón.

---

## 🌐 Jugar en el Navegador (Unity Play — WebGL)

El Nivel 1 completo (**Valle de las Sombras / El Camino del Antisuyo**) se encuentra publicado y disponible para jugar directamente en el navegador sin instalación:
- 🎮 **[Jugar AYNI: El Retorno del Guardián en Unity Play](https://play.unity.com/en/games/66b8abca-71ca-4703-8580-d51948d2be29/ayninivel1)**

---

## 📚 Índice Completo de Documentación del Proyecto

| Documento | Descripción y Alcance |
| :--- | :--- |
| 📘 **[DOCUMENTACION_INTEGRAL_AYNI.md](DOCUMENTACION_INTEGRAL_AYNI.md)** | **Documento Maestro Consolidado (`v0.18.1`):** Ficha técnica (`83` scripts runtime + `41` editor), narrativa, flujo `MainMenu` ➔ `SampleScene`, GDD, parkour, arquitectura, `6` shaders URP parametrizados, puente IPC/WebGL, iluminación/atmósfera, fauna, 29 casos QA, auditoría/pitch y conclusiones. |
| 📜 **[GDD_AYNI.md](GDD_AYNI.md)** | **Game Design Document (GDD — `v0.18.1`):** Historia ilustrada, mecánicas centrales, ventanas cuantitativas de combate/locomoción (`YariCombatController` / `StructureSystem`), envejecimiento visual >35 años, misiones del Nivel 1, audio/voces y redacción técnica sin diagramas. |
| 🏗️ **[ARQUITECTURA_TECNICA.md](ARQUITECTURA_TECNICA.md)** | **Arquitectura de Software (`v0.18.1`):** Arquitectura en 4 capas, `83` scripts C# de runtime (`AyniInkaUI`, `AyniVoice` FNV-1a, `MainMenuPanels`, `AyniLevelObjectives`, `Atmosfera/`, `Fauna/`), `6` shaders URP, protocolo `AyniAgentBridge` / `AyniWebBuild` y `41` herramientas de editor. |
| 🧪 **[PLAN_DE_PRUEBAS_QA.md](PLAN_DE_PRUEBAS_QA.md)** | **Aseguramiento de Calidad y Balanceo (`v0.18.1`):** Fórmulas exactas de la Illa (`ProtectedFalls`, `Rejuvenate`), tiempos de cuadro Rumi Maki, turnos de IA, Capitán del Tambo, Amaru de 4 dardos, **29 casos funcionales (`TC-01`–`TC-29`)**, sondas y backlog (`BAL-01`/`PRO-01`/`ART-01`). |
| 🏔️ **[NARRATIVA_Y_CULTURA_ANDINA.md](NARRATIVA_Y_CULTURA_ANDINA.md)** | **Fundamentación Cultural y ODS (`v0.18.1`):** Reciprocidad del camino, *Illa*, *Rumi Maki / Takanakuy*, glosario Quechua–Español ampliado (*Killa, Apacheta, Hucha, Chumpi, Mullu*), guion, *barks* (`KillaMoment`) y alineación con los **ODS 15, 6, 12 y 16**. |
| 🔥 **[ILUMINACION_ANDINA.md](ILUMINACION_ANDINA.md)** | **Iluminación Dinámica, Shaders y Atmósfera:** Braseros ceremoniales incas, fogones con ruido Perlin, rayos solares volumétricos, 5 estados climáticos y módulo reactivo `World/Atmosfera/`. |
| 🦙 **[FAUNA_ANDINA.md](FAUNA_ANDINA.md)** | **Fauna Andina Viva del Antisuyo:** Diseño procedural de `39` animales sin colisionadores (cóndores, llamas, alpacas, vicuñas, vizcachas y zorros) e integración con modelos 3D animables (`AyniFauna3DSetup`). |
| 🗺️ **[DISENO_NIVELES_2_AL_5.md](DISENO_NIVELES_2_AL_5.md)** | **Diseño de Niveles 2 al 5 (`v0.18.1`):** Expansión hacia las Canteras de Bronce (*Túpac*), Terrazas de Agua (*Apo Rumi*), Palacio Alquímico (*Mama Churi*) e Intihuatana (*General Sayri*), contratos reutilizables de runtime y checklist técnico `v0.19.0+`. |
| 📦 **[CATALOGO_RECURSOS_Y_LICENCIAS.md](CATALOGO_RECURSOS_Y_LICENCIAS.md)** | **Catálogo de Recursos y Auditoría de Licencias (`v0.18.1`):** Personajes (`Yari_Aged_Rigged.fbx`, `GeneralSayri_Rigged.fbx`, fauna 3D y procedural), `6` shaders URP con propiedades, `45` clips Mixamo + `11` procedurales, `45` SFX + `11` esfuerzos, `3` pistas Suno, `96` voces Piper (perfiles `generar_voces.py`), `31` láminas y suite de tráiler/pitch. |
| 🎬 **[SISTEMA_VIDEO_PITCH_Y_TRAILER.md](SISTEMA_VIDEO_PITCH_Y_TRAILER.md)** | **Tráiler, Video Pitch y Modelo de Negocio:** Arquitectura de `AyniTrailerRunner` (`AudioRenderer` integrado en `main` vía `e99538d`), síntesis offline *Karplus-Strong* y masterización (`synth.py` / `music.py`), `Herramientas/Video/`, impacto **ODS 15** y sostenibilidad (`USD 7.99` / licencia educativa). |
| 🔍 **[AUDITORIA_CONTRIBUCIONES_Y_COMMITS.md](AUDITORIA_CONTRIBUCIONES_Y_COMMITS.md)** | **Auditoría Histórica Git (`314` commits en `main` tras consolidación técnica):** Contribución verificada por integrante, hitos `v0.3.0`–`v0.18.1`, trazabilidad por subsistema y brechas abiertas. |
| 🏘️ **[ALDEA_INCA.md](ALDEA_INCA.md)** · **[ENTORNO_ACANTILADOS.md](ENTORNO_ACANTILADOS.md)** | Diseño técnico de las 4 *Kanchas* incas, `8` obstáculos variados (`O1`–`O8`), `RoadSpine` y ofrendas, corral de llamas `K1`, parámetros de cámara/música, *Selva Quemada*, límites (`AyniLevelBounds`) y relieve del cañón. |
| 🕹️ **[CONTROLES.md](CONTROLES.md)** · **[NIVEL_1_PROLOGO_Y_JUGABILIDAD.md](NIVEL_1_PROLOGO_Y_JUGABILIDAD.md)** | Guía ilustrada de controles (Teclado/Ratón y Xbox, incl. `V`/`LT`) y notas técnicas de jugabilidad del Nivel 1 hasta `v0.18.1`. |
| 🪶 **[MISIONES_Y_RECOMPENSAS_NIVEL_1.md](MISIONES_Y_RECOMPENSAS_NIVEL_1.md)** | **El camino del Nivel 1 (`v0.11.0` a `v0.18.1`):** misiones de cada kancha (quipu, llamas, tejedoras, capitán, jaulas), apacheta, quipus de Amaru, ofrendas a la Pachamama, impacto en el duelo con Amaru, voces y comandos de prueba. |
| 🎨 **[ConceptArt/Rivales/prompts.md](ConceptArt/Rivales/prompts.md)** · **[ConceptArt/Jefes_y_Prologo/prompts.md](ConceptArt/Jefes_y_Prologo/prompts.md)** | Prompts técnicos en A-pose simétrica (frente y espalda) y estado de producción 3D de rivales (`11` ataques), el General Sayri y jefes. |
| 📋 **[CHANGELOG.md](CHANGELOG.md)** · **[COLLABORATORS.md](COLLABORATORS.md)** | Historial detallado de versiones (`v0.3.0` a `v0.18.1`) y normas de contribución en Git. |

---

## 👥 Equipo de Desarrollo y Colaboradores

- **Brayan (`@Brayan09r`):** Dirección técnica y artística, arquitectura de entorno andino, modelos 3D/animaciones (`GeneralSayri_Rigged.fbx`, `Yari_Aged_Rigged.fbx`, fauna 3D y variedad de ataques), aldea inca y selva quemada procedural, reforestación, tráiler y compilación WebGL.
- **Benn / Ragnar (`@BennJulius` / `@RagnarLoth21`):** Programación de sistemas de juego (prólogo escénico con Sayri, mando Xbox con vibración, esquivas, parkour y combate por turnos estilo Sifu, misiones del Nivel 1, HUD inca, síntesis SFX en Python, `96` voces Piper, música Suno, menú de pausa y sistema de Video Pitch con `AudioRenderer`).
- **Jhosue (`@Jhosue2330`):** Sistema de iluminación andina (`AyniDynamicLighting`, `AyniFireLight`, braseros ceremoniales incas y shader de rayos solares volumétricos), atmósfera reactiva por clima (`World/Atmosfera/`) y fauna andina procedural (`FAUNA_ANDINA.md`).
- **Junior (`@JuniorEspiritu`):** Escena e interfaz completa del Menú Principal (`MainMenu.unity`, `MenuController`, `MainMenuPanels` y créditos animados), ambientación territorial de pumas (`Puma_Tripo.fbx`) y fauna, reorganización de formaciones rocosas, encuadre de cámara y depuración de activos.
- **Gilmer Antonny (`@Antonnyy`):** Ingeniería de documentación técnica (`v0.18.1`), arquitectura de software, aseguramiento de calidad (QA con `29` casos y matrices de balanceo), auditoría histórica de commits, catálogo/licencias, fundamentación cultural/ODS y proyección de niveles.

Desarrollado como proyecto de combate 3D andino y acción táctica para Unity 6.
