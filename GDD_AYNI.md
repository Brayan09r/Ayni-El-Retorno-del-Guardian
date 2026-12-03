# 📜 GAME DESIGN DOCUMENT (GDD)
# 🌄 AYNI: EL RETORNO DEL GUARDIÁN

> **"Ayni":** *Principio andino sagrado de reciprocidad cósmica: "Hoy por ti, mañana por mí. Lo que tomas de la tierra y de tus hermanos, debes devolverlo en sagrada armonía."*

---

## 📌 FICHA TÉCNICA DEL PROYECTO

| Parámetro | Detalle |
| :--- | :--- |
| **Título del Proyecto** | **AYNI: El Retorno del Guardián (`v0.18.1`)** |
| **Género** | 3D Martial Arts Beat 'em up / Acción Táctica en Tercera Persona |
| **Perspectiva** | Tercera persona sobre el hombro (*Close Over-The-Shoulder* adaptable bajo techo y en combate) |
| **Inspiración de Combate** | *Sifu*, *Sekiro*, artes marciales andinas (*Rumi Maki* / *Takanakuy*) y cosmovisión del Tawantinsuyu |
| **Motor & Gráficos** | Unity 6 (`6000.3.23f1`) con Universal Render Pipeline (`URP 17.3.0`) |
| **Plataformas Objetivo** | PC (Windows / Linux / macOS) y Navegador Web (WebGL en Unity Play) |
| **Público Objetivo** | Jugadores de combate técnico exigente y entusiastas de la narrativa y mitología andina |

---

## 📖 1. HISTORIA DEL JUEGO (NARRATIVA CORTA E ILUSTRADA)

### Prólogo: La Caída del Ayni y la Noche del Fuego

En las altas cumbres del Tawantinsuyu, los templos sagrados custodiaban el equilibrio entre los hombres, los Apus (espíritus tutelares de las montañas) y la Pachamama bajo la ley sagrada del **Ayni**. Sin embargo, la ambición corrompió al **General Sayri**, quien formó una camarilla de cuatro lugartenientes renegados para apoderarse de los recursos vitales del imperio.

![La Caída del Templo del Sol](Assets/Art/GDD_Art/01_prologue_temple_fall.jpg)

En una noche de tempestad y fuego, el ejército usurpador asaltó la Ciudadela Sagrada, arrasó con la orden de los Guardianes del Sol y saqueó los tributos sagrados, sumiendo los valles en el hambre, la sequía y la opresión.

---

### El Despertar: El Talismán Sagrado "Illa"

Dado por muerto entre los escombros humeantes, el joven guardián **Yari** es rescatado por el anciano chamán de los Apus. Al borde de cruzar al *Uku Pacha* (el inframundo), el chamán inserta en el pecho de Yari el mítico **Talismán Illa**, forjado con oro sagrado y obsidiana solar.

![El Ritual Chamánico y el Despertar del Talismán Illa](Assets/Art/GDD_Art/02_talisman_awakening.jpg)

El talismán otorga una bendición implacable: **Yari no morirá en batalla**, pues cada vez que caiga derrotado resucitará al instante con energía solar. No obstante, el tributo del Ayni es ineludible: **cada resurrección consume años de su juventud**, envejeciendo su cuerpo físico mientras concentra su sabiduría espiritual.

---

### La Travesía por el Qhapaq Ñan

Guiado por la sabiduría ancestral, Yari empuña el arte marcial del **Rumi Maki** (*Puño de Piedra*) y emprende una odisea a lo largo del **Qhapaq Ñan** (el Gran Camino Inca), cruzando gargantas profundas, puentes de cuerda colgantes y terrazas agrícolas para liberar a los pueblos subyugados y confrontar a los 5 usurpadores.

![El Qhapaq Ñan y el Mundo de los Cuatro Valles](Assets/Art/GDD_Art/05_qhapaq_nan_world.jpg)

---

### El Clímax: El Juicio del Ayni en el Intihuatana

En la cima del nevado sagrado, junto al reloj solar del *Intihuatana*, Yari confronta al General Sayri. Al derrotar a sus enemigos y romper su postura, el jugador se enfrenta al dilema supremo: ¿ejecutar por venganza personal o perdonar bajo la ley del Ayni para purificar el cosmos?

![El Dilema Moral del Ayni en la Cumbre Sagrada](Assets/Art/GDD_Art/06_ayni_moral_dilemma.jpg)

---

## ⚙️ 2. MECÁNICAS PRINCIPALES DEL JUEGO

El combate y la progresión del jugador se articulan en torno a cuatro pilares interdependientes:

1. **Ofensiva y Lectura de Postura:** Al entrar en combate en una kancha o patrulla, Yari encadena golpes ligeros y pesados del **Rumi Maki** (con cancelación inmediata de recuperación al cubrirse o desplazarse), incrementa la barra de Estructura del rival y aprovecha desvíos perfectos o esquivas en el sitio para responder con contraataques potenciados.
2. **Ruptura y Juicio Moral:** Una vez llena la barra de postura (`100` puntos en rivales comunes, `150` en Amaru y multiplicada en capitanes), los enemigos clave abren el **Juicio Ayni**, ralentizando el tiempo para decidir entre la ejecución letal (**Venganza**, `F` / `B`) o el desarme restaurativo (**Perdón Ayni**, `X` / `A`).
3. **Resurrección y Envejecimiento Progresivo:** Si la salud de Yari llega a cero o cae al abismo sin protección del Apu, la pantalla ceremonial de la **Illa** (`AyniDeathAging`) cuenta con golpes de tambor los años cobrados según el contador consecutivo de caídas, actualizando sus atributos y cambiando su modelo 3D al superar los **35 años**.
4. **Reciprocidad del Camino (Misiones Opcionales del Ayni):** Cada acción compasiva o de riesgo fuera del combate directo —recuperar el quipu robado, soltar las llamas del corral, salvar a las tejedoras, perdonar al Capitán del Tambo, honrar la apacheta, leer los quipus de Killa, consagrar ofrendas a la Pachamama o abrir jaulas de fauna— repercute directamente en ventaja táctica y narrativa durante el duelo final contra el jefe.

---

### A. Sistema de Estructura / Postura (*Posture Bar*)
Inspirado directamente en la precisión táctica de *Sifu* y *Sekiro*:
- Cada personaje posee dos barras minimalistas en el HUD (`AyniInkaUI`): **Salud (grana)** y **Estructura (oro)**.
- Bloquear pasivamente absorbe el golpe pero acumula daño en la postura propia; la postura se regenera tras `1.2 s` sin recibir impactos (`18 pts/s`).
- **Desvío Perfecto (*Parry*):** Activar la guardia dentro de `0.22 s` antes del impacto anula el daño, inflige `35` puntos de postura al agresor y habilita contraataque (`+60%` de daño estructural).
- **Turnos y Combos Justos (`v0.18.1`):** Los rivales se turnan (`0.70–1.15 s` entre ataques de grupo) y dejan `0.42 s` de reacción tras aturdir a Yari dentro de un combo (`StructureSystem` conserva `brokenDuration = 4 s` o retención indefinida con `HoldBroken` ante jefes).

| Subsistema (`YariCombatController` / `StructureSystem`) | Parámetros Cuantitativos Verificados en Código |
| :--- | :--- |
| **Ofensiva Ligera / Pesada Rumi Maki** | Daño base `18` / `35`, velocidades `1.3×` / `1.2×`, preparación `0.26 s` / `0.46 s`, recorte de combo `0.20 s` / `0.30 s`, recuperación `0.46 s` / `0.66 s`, mezcla `0.09 s`, *buffer* `0.30 s` y reinicio `0.60 s`. |
| **Alcance, Selección y Patada Trasera** | Alcance `2.0 m` (`attackReachAssist = 0.4 m`, `lungeStopDistance = 1.3 m`), arco `120°`, giro automático `3.5 m`, selección con stick `6.0 m` / `55°` y patada trasera `> 115°` dentro de `2.6 m`. |
| **Defensa, Esquivas y Contraataque** | *Parry* `0.22 s`, *Duck* `0.45 s`, *Jump* `0.45 s`, *Sway L/R* `0.36 s` (`avoidCooldown = 0.38 s`, umbral stick `0.55`), ventana de contraataque `0.80 s` y postura de combate sostenida `4.5 s`. |
| **Locomoción, Cadencia y Saltos** | Umbral de carrera `0.75` (`0.85–1.2 m/s` caminando, `0.72` mínimo al cruzar), topes de cadencia (`1.05×` correr, `1.3×` sprint/strafe, `1.4×` agachado), auto-salto desde `0.85`, salto largo (`leapMinPace = 0.7`, impulso `1.3×`, altura `1.05 m`, control aéreo `50°/s`). |

![Combate Rumi Maki e Impacto de Estructura](Assets/Art/GDD_Art/03_rumi_maki_combat.jpg)

---

### B. Mecánica de Envejecimiento del Talismán "Illa"
- Yari comienza su viaje a los **20 años** (`Youth`).
- Cada vez que cae derrotado o se precipita a la quebrada (salvo que conserve una caída protegida por la **Bendición del Apu** en la apacheta), el talismán suma `+1`, `+2`, `+3`... años según el contador acumulado (`deathCounter`).
- **Evolución física y visual (`AyniAgingSystem`):**
  - **Juventud (`20 – 35` años):** Máxima agilidad (`1.15×`), `100%` de salud (`100 HP`) y modelo joven (`Yari_Rigged.fbx`).
  - **Madurez (`36 – 55` años):** Transición automática al modelo 3D de **Yari Maduro (`Yari_Aged_Rigged.fbx`)**, mayor pegada espiritual (`1.25×`) y `85%` de salud física (`85 HP`).
  - **Gran Maestro Anciano (`56 – 75` años):** Poder espiritual devastador (`1.60×` de daño), velocidad reducida (`0.85×`) y salud frágil (`60 HP`). Al alcanzar **75 años**, la Illa se quiebra (*Muerte Definitiva*).
- **Rejuvenecimiento Compasivo:** Liberar las vicuñas de `K4` devuelve `2` años de vida y cada `3` ofrendas a la Pachamama devuelven `1` año, además de reducir el contador con cada Perdón Ayni.

![Mecánica de Envejecimiento de Yari](Assets/Art/GDD_Art/04_aging_mechanic.jpg)

---

### C. El Dilema Moral: Venganza vs. Purificación (Ayni)
Al romper la estructura de jefes y líderes como el Capitán del Tambo (`K3`) o Amaru el Cazador:
1. **Ejecutar (`F` / `B` — Venganza):**
   - Yari acaba con el adversario. Conduce a degradación climática (*Ocaso de Cenizas* en el valle), rechazo de la apacheta por *Hucha* si ejecutó al capitán y pérdida definitiva de la redención en el desenlace.
2. **Perdonar (`X` / `A` — Purificación Ayni):**
   - Yari desarma al oponente sin matarlo. Reduce en `1` el contador consecutivo de muertes de la Illa, gana aliados y hace que los rivales rezagados se rindan, desatando lluvia purificadora y el renacimiento del bosque de queñuales (**ODS 15**).

---

## 🗺️ 3. ESTRUCTURA DE MISIONES Y JEFES

La campaña progresa de forma secuencial desde el prólogo nocturno en llamas hasta las cuatro regiones conflictivas del imperio y el clímax final en la cordillera:

| Misión | Escenario Andino | Jefe Rival | Recurso Usurpado y Enfoque ODS |
| :--- | :--- | :--- | :--- |
| **0. Prólogo** | Puente colgante sobre la garganta (*La Noche de las Cenizas*) | **General Sayri** y su Guardia de Bronce | Ruptura de la orden y despertar del Talismán Illa. |
| **1. Valle de las Sombras** | Qhapaq Ñan (630 m), 4 Kanchas, Fauna del Antisuyo y Selva Quemada | **Amaru el Cazador** (2 Fases + Cerbatana) | Fauna sagrada y bosques de queñuales (**ODS 15** — Jugable completo en `v0.18.1`). |
| **2. Canteras de Piedra** | Minas de cobre y canteras megalíticas | **Túpac el Capataz de Bronce** | Trabajo decente, herramientas y metales (**ODS 8 y ODS 12** — Diseñado). |
| **3. Terrazas y Acueductos** | Andenes de cultivo y acueductos secos | **Apo Rumi el Acaparador** | Aguas sagradas y canales de riego (**ODS 6** — Diseñado). |
| **4. Palacio Alquímico** | Cámaras ceremoniales de transmutación | **Mama Churi la Alquimista** | Oro solar y producción responsable (**ODS 12** — Diseñado). |
| **5. Cumbre del Intihuatana** | Cordillera nevada a 5,000 m.s.n.m. | **General Sayri el Usurpador** | El Trono Solar y justicia restaurativa (**ODS 16** — Diseñado). |

---

## 🎮 4. ESQUEMA COMPLETO DE CONTROLES

El sistema `AyniInput` detecta en vivo si el jugador utiliza teclado/ratón o mando de Xbox, actualizando automáticamente los iconos en pantalla:

| Acción del Personaje | Teclado y Ratón (PC) | Mando (Xbox) | Descripción de Comportamiento |
| :--- | :--- | :--- | :--- |
| **Moverse (Caminar / Correr)** | `W` `A` `S` `D` + mantener `Shift Izq.` | Stick Izquierdo (3 tramos) + `RT` / `L3` | Locomoción con inercia física (`20 m/s²`), rotación fluida en curva sin perder impulso y sprint (`4.9 m/s`). |
| **Agacharse / Sigilo** | `C` (alternar) / `Ctrl Izq.` (mantener) | Botón `B` | Reduce la cápsula de colisión (`2.0 m` ➔ `1.15 m`) para pasar zonas bajas. |
| **Parkour Contextual / Saltar Obstáculo** | `Espacio` (también automático corriendo) | Botón `A` | `YariTraversal` sin salto libre: salta obstáculos (`0.3–1.3 m`), trepa cornisas (`1.3–2.4 m`) o salta huecos corriendo (`3.6 m`). |
| **Guardia y Desvío (*Parry*)** | Mantener `Clic Derecho` o `G` | Mantener `LB` | Planta los pies, corta recuperación tras golpear y ejecuta *Parry* en `0.22 s`. |
| **Esquivas en el Sitio (*Avoid*)** | Guardia + `S` / `W` / `A`·`D` | Guardia + Stick (`↓` / `↑` / `← →`) | Agachada (*Duck*), saltito (*Jump*) y balanceo lateral (*Sway L/R*) sin desplazarse del punto. |
| **Ataque Ligero / Pesado Rumi Maki** | `Clic Izquierdo` / `Q` o `E` | `X` / `Y` | Combos rápidos, golpes pesados, selección direccional y patada hacia atrás (`>115°`). |
| **Fijar Blanco (*Lock-On*)** | `Tab` / `Clic Central` | `RB` o `R3` | Bloquea el encuadre compartido sobre el rival más cercano. |
| **Interactuar (Misiones del Camino)** | Mantener `V` | Mantener `LT` | Libera llamas y jaulas, rompe trancas en llamas, lee quipus de Amaru, coloca piedra en la apacheta y consagra ofrendas. |
| **Juicio Ayni (Venganza / Perdón)** | `F` (Venganza) / `X` (Perdón) | `B` (Rojo) / `A` (Verde) | Decisión moral cuando Amaru (Fase 2 `≤40%` HP) o el Capitán del Tambo tienen la postura rota. |
| **Tutorial / Ayuda HUD / Pausa** | `F1` / `H` / `Esc` | `View` / Cruceta `↑` / `Menu` | Abre tutorial, alterna resumen de controles en pantalla o abre el menú de pausa con volumen persistente. |

---

## 🔄 5. BUCLE DE JUGABILIDAD (*GAMEPLAY LOOP*)

El bucle jugable del Nivel 1 entrelaza tres momentos continuos que retroalimentan tanto la destreza táctica como la narrativa ética:

1. **Exploración Viva y Decisiones en Tránsito:** Yari recorre el Qhapaq Ñan sorteando los ocho obstáculos variados (mediante parkour manual o auto-salto en carrera), esquivando o enfrentando patrullas móviles entre kanchas, observando la fauna andina viva (cóndores, llamas, alpacas, vicuñas, vizcachas y pumas guardianes) y eligiendo si desvía su ruta para honrar ofrendas, leer quipus biográficos de Amaru o aceptar la bendición de la apacheta.
2. **Combate Táctico con Riesgo y Reciprocidad:** Dentro de cada kancha los rivales esperan visibles en rutinas ambientales (`Guard`, `Patrol`, `Rest`) y atacan por turnos usando telégrafos cromáticos. Simultáneamente, el jugador decide bajo presión de combate si protege objetivos secundarios (atrapar al corredor del quipu en `K1`, soltar el corral de llamas, abrir la puerta en llamas en `55 s` en `K2` o abrir las tres jaulas en `K4`) antes de pasar el umbral.
3. **Resolución Moral, Evolución Física y Clímax Adaptativo:** Las decisiones acumuladas modifican mecánicamente la batalla en el puente contra **Amaru el Cazador** (anillo lector de dardos, veneno a la mitad, aliados animales, deserción de un Cazador de Élite o trampas de lazo) y culminan en el **Juicio Ayni**: perdonar regenera la selva quemada del Antisuyo (**ODS 15**), restaura la edad moral en la Illa y habilita el camino hacia el rango legendario **"Sumak Kawsay" (Guardián del Buen Vivir)**.

### Características Clave de la Experiencia:
1. **Sensación de Impacto (*Game Feel*):** Cada puñetazo y patada de Rumi Maki posee micro-pausas de impacto (*hitstop*), chispas de sudor y polvo congeladas en el golpe, empuje direccional de cámara con ruido Perlin, vibración háptica XInput y música dinámica en tres tiempos sin cruces disonantes.
2. **Cámara Cinematográfica Adaptativa:** Se ajusta instantáneamente frente a muros y techos bajos (`UpdateIndoor`), se acerca sobre el hombro sin atravesar geometría ni mostrar el interior de la malla y encuadra objetivos lejanos.
3. **Interfaz Minimalista Inca y Narración Doblada:** El kit procedural `AyniInkaUI`, el medallón animado de `AyniDeathAging`, el diario `AyniLevelObjectives` y las 96 líneas habladas de `AyniVoice` eliminan el ruido visual manteniendo al jugador orientado en todo momento.

---
*Documento de Diseño de Juego (GDD) — Ayni: El Retorno del Guardián (`v0.18.1`).*
