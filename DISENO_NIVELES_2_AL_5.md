# 🗺️ DISEÑO DE NIVELES 2 AL 5 Y EXPANSIÓN DEL MUNDO
# 🌄 AYNI: EL RETORNO DEL GUARDIÁN (`v0.18.1`)

> **Documento de Diseño de Niveles (Level Design), Jefes Multifase y Progresión Ecológica**  
> **Referencia Base:** [`GDD_AYNI.md`](GDD_AYNI.md) · [`ALDEA_INCA.md`](ALDEA_INCA.md) · [`MISIONES_Y_RECOMPENSAS_NIVEL_1.md`](MISIONES_Y_RECOMPENSAS_NIVEL_1.md) · [`NIVEL_1_PROLOGO_Y_JUGABILIDAD.md`](NIVEL_1_PROLOGO_Y_JUGABILIDAD.md)

---

## 📌 1. ARQUITECTURA DE PROGRESIÓN DEL JUEGO COMPLETO

Tras la consolidación completa de la **Misión 0 (Prólogo nocturno en el puente colgante con el General Sayri, Guardia de Bronce e incendio)** y la **Misión 1 (Valle de las Sombras — Amaru el Cazador, misiones Ayni de kancha y camino, fauna viva y selva quemada)**, el diseño de los **Niveles 2 al 5** reutiliza la arquitectura modular validada en producción: [`AyniEncounterSite`](Assets/Scripts/World/AyniEncounterSite.cs) con rutinas ambientales (`AyniRivalAmbient`), patrullas en ruta (`AyniRoadPatrols`), capitanes con mini juicio (`AyniTamboCaptain`), ofrendas y reliquias narrativas (`AyniOfferings`, `AyniAmaruQuipus`), [`YariTraversal`](Assets/Scripts/Player/YariTraversal.cs), [`EnemyController`](Assets/Scripts/Enemy/EnemyController.cs) con turnos grupales y `bossPhaseHealth` en dos fases, [`AyniBossPhaseDirector`](Assets/Scripts/Story/AyniBossPhaseDirector.cs), [`AyniDynamicLighting`](Assets/Scripts/World/AyniDynamicLighting.cs) junto a `World/Atmosfera/` y [`AyniJudgment`](Assets/Scripts/Story/AyniJudgment.cs).

### Secuencia de Misiones a lo largo del Tawantinsuyu
1. **Misión 0 (Prólogo):** *Puente Colgante en Llamas* — Emboscada nocturna del **General Sayri** (`GeneralSayri_Rigged.fbx`) y su guardia, caída al abismo y pacto visual con el Talismán Illa.
2. **Misión 1 (Antisuyo):** *Valle de las Sombras* — Travesía por las 4 kanchas con misiones de reciprocidad (quipu, llamas, tejedoras, Capitán del Tambo, apacheta, jaulas de fauna), ofrendas, quipus de **Killa**, fauna andina (`FAUNA_ANDINA.md`) y duelo contra **Amaru el Cazador** (**ODS 15**, jugable completo en `v0.18.1`).
3. **Misión 2 (Qullasuyu):** *Canteras de Piedra y Bronce* — Ascenso por las minas megalíticas contra **Túpac el Capataz de Bronce** (**ODS 8 y ODS 12**).
4. **Misión 3 (Kuntisuyu):** *Terrazas y Acueductos Sagrados* — Escalinatas y canales secos contra **Apo Rumi el Acaparador** (**ODS 6**).
5. **Misión 4 (Chinchaysuyu):** *Palacio Alquímico del Sol Corrupto* — Recinto imperial contra **Mama Churi la Alquimista** (**ODS 12**).
6. **Misión 5 (Cusco Sagrado — Clímax):** *Cumbre Nevada del Intihuatana* — Duelo final a 5,000 m.s.n.m. contra el **General Sayri el Usurpador** (**ODS 16**).

---

## ⛏️ 2. MISIÓN 2: LAS CANTERAS DE PIEDRA Y BRONCE (QULLASUYU)

### 2.1. Ambientación y Diseño Espacial
- **Bioma:** Desfiladero árido de roca granítica rosada y minas a tajo abierto a 3,800 m.s.n.m., con hornos de fundición (*huayras*) que emiten humo espeso.
- **Tramo del Qhapaq Ñan (700 m):** Calzada tallada directamente en la pared del cañón con rampas de arrastre de bloques megalíticos, andamios de troncos y socavones iluminados por antorchas (`AyniFireLight`).
- **Obstáculos de Parkour (`YariTraversal`):**
  1. Bloques bajos de granito (`0.3 a 1.3 m`) que Yari salta apoyando la mano (`Traverse_Vault`).
  2. Plataformas y cornisas de cantera (`1.3 a 2.4 m`) que exigen trepar agarrándose al borde (`Traverse_Climb`).
  3. Portadas megalíticas a medio labrar (`AyniMuroInca.shader` en modo `2 = Monolítico`).

### 2.2. Kanchas y Arquetipos de Rivales del Nivel 2
| Recinto (`AyniEncounterSite`) | Arquetipo de Rival | Perfil de Combate |
| :--- | :--- | :--- |
| **K1 · Puesto de Picapedreros** | **Quebrantador de Roca** (`160 HP`, `110 Postura`) | Combate cuerpo a cuerpo con guardias pesadas de cuero y golpes descendentes lentos pero de alto daño estructural (`25 pts`). |
| **K2 · Patio de las Huayras** | **Fundidor de Cobre** (`150 HP`, `100 Postura`) | Ataques rápidos con barridos bajos frecuentes (`lowAttackChance = 0.45`) entre los hornos de viento. |
| **K3 · Depósito de Lingotes** | **Capataz de Cuadrilla** (`180 HP`, `120 Postura`) | Enemigo corpulento con pectoral de bronce que encadena combos de dos golpes seguidos. |
| **K4 · Umbral de la Gran Cantera** | **Guardia de Bronce de Élite** (`200 HP`, `130 Postura`) | Custodio previo a la arena del jefe con ventana de anticipación reducida (`windupTime = 0.50 s`). |

### 2.3. Jefe del Nivel 2: **Túpac el Capataz de Bronce**
- **Referencia Visual:** `Assets/Art/Characters/04_jefe_tupac_pose_neutral.jpg`.
- **Estadísticas por Fases (`bossPhaseHealth`):**
  - **Fase 1 (`420 HP`, `160 Postura`):** Combate de fuerza bruta con guanteletes de bronce; sus golpes pesados generan ondas de polvo si Yari los bloquea pasivamente en lugar de desviarlos con *Parry* o esquivarlos con *Duck / Sway*.
  - **Fase 2 · *"Forja Incandescente"* (`500 HP`, `160 Postura`):** Tras la cinemática de `AyniBossPhaseDirector`, los guanteletes de Túpac se tornan incandescentes. Incorpora un pisotón sísmico de onda baja (que exige esquiva de salto `Avoid_Jump`) y embestidas de hombro.
- **Resolución del Juicio Ayni (ODS 8 y ODS 12):**
  - **Perdón Ayni:** Se apagan los hornos contaminantes, se liberan las herramientas para las comunidades agrícolas y el humo negro se disipa dejando ver el cielo limpio de la puna.
  - **Venganza:** Los hornos colapsan cubriendo la cantera de hollín y escoria ardiente.

---

## 💧 3. MISIÓN 3: TERRAZAS Y ACUEDUCTOS SAGRADOS (KUNTISUYU)

### 3.1. Ambientación y Diseño Espacial
- **Bioma:** Complejo monumental de andenes agrícolas escalonados y fuentes ceremoniales (*Tipón / Ollantaytambo*) actualmente secos y agrietados por el bloqueo de la represa superior.
- **Tramo del Qhapaq Ñan (680 m):** Escalinatas de piedra integradas en los muros de contención de los andenes (requiere uso intensivo de [`FootIK`](Assets/Scripts/Combat/FootIK.cs) y trepada de muros de terraza de hasta `2.4 m` con `YariTraversal`), canales secos de sillería fina y caídas verticales hacia terrazas inferiores.

### 3.2. Jefe del Nivel 3: **Apo Rumi el Acaparador**
- **Referencia Visual:** `Assets/Art/Characters/02_jefe_apo_rumi_pose_neutral.jpg`.
- **Estadísticas por Fases (`bossPhaseHealth`):**
  - **Fase 1 (`440 HP`, `165 Postura`):** Maestro defensivo de postura monolítica; posee alta recuperación de estructura (`recoveryRate = 22 pts/s`) que obliga al jugador a ser agresivo y encadenar contraataques tras *Parry*.
  - **Fase 2 · *"Torrente Contenido"* (`520 HP`, `165 Postura`):** Apo Rumi rompe las compuertas laterales de la arena; combate con barridos circulares amplios y proyectiles de piedra de honda.
- **Resolución del Juicio Ayni (ODS 6: Agua Limpia y Saneamiento):**
  - **Perdón Ayni:** Las compuertas sagradas se abren, el agua cristalina (`AyniAguaQuebrada.shader`) vuelve a fluir por todos los acueductos y cascadas del nivel, y los andenes secos reverdecen con cultivos de maíz y quinua.
  - **Venganza:** La represa se fractura violentamente inundando de lodo turbio las terrazas inferiores.

---

## 🔥 4. MISIÓN 4: EL PALACIO ALQUÍMICO DEL SOL CORRUPTO (CHINCHAYSUYU)

### 4.1. Ambientación y Diseño Espacial
- **Bioma:** Recinto palaciego de sillería imperial almohadillada (`AyniMuroInca.shader` modo `1`) con patios ceremoniales, espejos de agua contaminados por mercurio/cinabrio y braseros rituales (`AyniFireLight`).
- **Tramo del Qhapaq Ñan (650 m):** Corredores trapezoidales interconectados, puentes de losa de piedra sobre patios hundidos y cámaras de fundición de oro.

### 4.2. Jefe del Nivel 4: **Mama Churi la Alquimista**
- **Referencia Visual:** `Assets/Art/Characters/03_jefe_mama_churi_pose_neutral.jpg`.
- **Estadísticas por Fases (`bossPhaseHealth`):**
  - **Fase 1 (`400 HP`, `155 Postura`):** Combatiente sumamente veloz y acrobática; utiliza fintas y ataques rápidos en cadena que premian el uso del balanceo lateral (`Avoid_SwayL/R`).
  - **Fase 2 · *"Transmutación Solar"* (`480 HP`, `155 Postura`):** Salta hacia atrás de forma similar a `AmaruHunter` y lanza polvos alquímicos cegadores/corrosivos en abanico que deben esquivarse antes de acortar distancia.
- **Resolución del Juicio Ayni (ODS 12: Producción y Consumo Responsables):**
  - **Perdón Ayni:** Los vapores tóxicos se purifican con lluvia dorada y las ofrendas solares son devueltas a los templos comunitarios.

---

## ☀️ 5. MISIÓN 5 (CLÍMAX): LA CUMBRE DEL INTIHUATANA

### 5.1. Ambientación y Diseño Espacial
- **Bioma:** Santuario de alta montaña en la cordillera nevada a **5,000 m.s.n.m.** (`AyniMontanasLejanas.shader` y `AyniNiebla.shader`), coronado por la plaza circular del reloj solar **Intihuatana** bajo una tormenta eléctrica andina.
- **Conexión Narrativa con el Prólogo:** El jugador cruza nuevamente un puente colgante monumental, cerrando el círculo iniciado en *"La Noche de las Cenizas"*, pero esta vez con el dominio completo del **Rumi Maki** y la sabiduría acumulada en el Talismán Illa.

### 5.2. Jefe Final: **General Sayri el Usurpador**
- **Activo 3D Integrado y Referencias Visuales:** Malla PBR riggeada [`Assets/Art/Characters/GeneralSayri_Rigged.fbx`](Assets/Art/Characters/GeneralSayri_Rigged.fbx) (`2.15 m` de estatura, prefab base [`Assets/Prefabs/General_Sayri.prefab`](Assets/Prefabs/General_Sayri.prefab) ya operativo en el puente colgante del prólogo mediante `AyniAmaruSetup.SetupSayri()`), respaldada por las láminas simétricas [`jefe_general_sayri_frente.png`](ConceptArt/Jefes_y_Prologo/jefe_general_sayri_frente.png) y [`jefe_general_sayri_espalda.png`](ConceptArt/Jefes_y_Prologo/jefe_general_sayri_espalda.png).
- **Estadísticas por Fases (`bossPhaseHealth` — Escalado sobre el Prefab Base de `250 HP`):**
  - **Fase 1 (`500 HP`, `180 Postura`):** General maestro del Rumi Maki corrupto y portador de la maza real (*Champi*). Combina ataques altos demoledores con barridos bajos y desvíos propios si el jugador repite el mismo golpe sin variar el combo.
  - **Fase 2 · *"El Caudillo de las Cenizas"* (`600 HP`, `200 Postura`):** Sayri invoca el fuego de la traición; sus ataques tienen un multiplicador de velocidad de `×1.20` y exigen dominar las tres esquivas (`Duck`, `Jump`, `Sway`) y el *Parry* perfecto (`0.22 s`) para quebrar su estructura de 200 puntos.
- **Resolución Final del Juego (ODS 16: Paz, Justicia e Instituciones Sólidas):**
  - **Camino del Ayni (Final Verdadero — *Sumak Kawsay*):** Yari desarma la Champi de Sayri sin quitarle la vida, restaurando el pacto cósmico en el Intihuatana. El sol emerge entre las nubes nevadas iluminando los cuatro *suyus* restaurados. Si el jugador además perdonó a los jefes anteriores y llegó con menos de 35 años, obtiene el rango legendario **Guardián del Sumak Kawsay**.
  - **Camino de la Venganza (Final Kármico):** Yari ejecuta a Sayri, pero el Talismán Illa se resquebraja consumido por la ira, dejando a Yari solitario en una cumbre cubierta de ceniza perpetua.

---

## 🔄 6. EXTENSIÓN DEL CICLO DE RECIPROCIDAD *AYNI* (`v0.18.1`) A LOS NIVELES 2 AL 5

La maduración del Nivel 1 entre `v0.11.0` y `v0.18.1` demostró que el combate gana profundidad cuando cada tramo del *Qhapaq Ñan* ofrece misiones opcionales de reciprocidad cuyas consecuencias alteran el duelo contra el jefe. La arquitectura de `SifuCombatHUD`, [`AyniLevelObjectives`](Assets/Scripts/UI/AyniLevelObjectives.cs), [`AyniPathRewards`](Assets/Scripts/World/AyniPathRewards.cs), [`AyniVoice`](Assets/Scripts/Core/AyniVoice.cs) y `World/Atmosfera/` permite replicar este esquema en las cuatro regiones restantes:

| Eje de Reciprocidad (Base Nivel 1) | Misión 2 · Qullasuyu (*Túpac*) | Misión 3 · Kuntisuyu (*Apo Rumi*) | Misión 4 · Chinchaysuyu (*Mama Churi*) | Misión 5 · Intihuatana (*Sayri*) |
| :--- | :--- | :--- | :--- | :--- |
| **Evento en K1–K2** *(ref. `AyniQuipuChase` / `AyniWeaversFire`)* | Interceptar mensajero de mina y liberar cuadrilla atrapada junto a una *huayra* activa (otorga faja minera reductora de daño de quemadura). | Interceptar saboteador de compuerta y rescatar a los *yaku kamayoq* (otorga emblema de equilibrio frente a barridos hidráulicos). | Evitar fuga de heraldo solar y purificar depósito de cinabrio antes de la explosión (otorga amuleto resistente a toxinas alquímicas). | Auxiliar a los últimos *amautas* retenidos antes de cruzar el puente monumental hacia el reloj solar. |
| **Mini Juicio en K3 + Apacheta** *(ref. `AyniTamboCaptain` / `AyniApacheta`)* | **Capataz de Cuadrilla arrepentido:** perdonarlo retira escoltas de K4 y habilita la *Apacheta* de puna (`ProtectedFalls`); ejecutarlo otorga maza templada `+20%` daño vs. Túpac con carga de *Hucha*. | **Guardia de Compuerta:** perdonarlo abre un atajo seco con recarga de vida y bendición del *Apu* en la apacheta del andén; ejecutarlo da honda ceremonial `+20%` daño estructural. | **Acólito del Palacio:** perdonarlo reduce la densidad de vapores en K4 y mantiene el favor de la *Apacheta*; ejecutarlo concede broquel áureo con coste espiritual. | **Comandante de la Guardia de Bronce:** resolución moral previa al puente que define la templanza de Yari frente al traidor. |
| **Fauna Aliada y Ofrendas** *(ref. `AyniCaptiveCages` / `AyniOfferings`)* | Rescate de **vizcachas y llamas de carga** empleadas en acarreo de mineral; `6+1` ofrendas de hoja de coca regeneran salud y devuelven años (`Rejuvenate`). | Liberación de **cóndores de desfiladero y vicuñas** atrapadas junto a las acequias secas; alianza aérea que telegrafía ataques en Fase 2. | Liberación de **aves andinas y crías de zorro** (`Atoq`) usadas para pruebas de laboratorio; ofrendas de *mullu* purifican el *bloom* solar. | Sin animales cautivos en la cumbre nevada; las bendiciones acumuladas del *Ayni* en los cuatro *suyus* respaldan la resistencia de Yari. |
| **4 Reliquias Narrativas** *(ref. `AyniAmaruQuipus`)* | `4` quipus de cantera que revelan la extracción forzada impuesta a Túpac para fundir las armas de Sayri (reduce su postura inicial al invocarse). | `4` quipus hidráulicos sobre la sequía manipulada que quebró la fe de Apo Rumi. | `4` quipus de taller imperial sobre cómo Mama Churi buscó en vano curar el desgaste de los suyus. | `4` estelas de memoria sobre **"La Noche de las Cenizas"** y la ruptura entre Yari y el General Sayri. |
| **Atmósfera, Música y Voces** | Gradación ocre/humo mineral en `World/Atmosfera/`, `3` pistas rítmicas (mina/combate/Túpac) y guion en `voces_guion.txt` (~90 voces Piper estimadas). | Gradación cálida seca ➔ azul turquesa cristalino al restaurar el agua (**ODS 6**), percusión líquida y guion Piper dedicado. | Gradación púrpura/áurea en patios solares ➔ lluvia limpia dorada (**ODS 12**) y sincronización musical sin mezcla de tempos. | Tormenta eléctrica andina ➔ amanecer *Sumak Kawsay* sobre los Andes nevados (**ODS 16**) con réplica dialogada completa. |

---

## 🛠️ 7. PROTOCOLO DE CIERRE DEL NIVEL 1 Y CHECKLIST DE PRODUCCIÓN POR NIVEL

### 7.1. Criterios Técnicos para Cerrar los Pendientes Abiertos del Nivel 1 ([`MISIONES_Y_RECOMPENSAS_NIVEL_1.md` §11](MISIONES_Y_RECOMPENSAS_NIVEL_1.md#L222-L229))
1. **Balance de la casa en llamas (`AyniWeaversFire`):** Mantener el cronómetro de `55 s` (`timeLimit = 55f`, `holdSeconds = 1.6f`), pero sustituir la penalización que reduce a la mitad el avance de `V` / `LT` por una pausa limpia durante el *stagger*, evitando bloqueos artificiales ante la llegada de refuerzos Saqueadores.
2. **Compuerta narrativa del puente colgante (`AyniBossIntro`):** Definir mediante interruptor serializado en `AyniLevelObjectives` si el acceso al duelo final contra Amaru requiere haber despejado las 4 *kanchas* (`K1`–`K4`) o si se conserva el acceso directo para *speedruns* y pruebas rápidas.
3. **Presencia física de Sayri en el impacto inicial del prólogo (`AyniPrologue`):** Encuadrar temporalmente la instancia riggeada `GeneralSayri_Rigged.fbx` en el instante previo a la caída del puente para reforzar la continuidad visual sin afectar el arco lento posterior sobre el medallón Illa.

### 7.2. Lista de Verificación Estándar para Instanciar un Nuevo Nivel (`v0.19.0+`)
Todo nuevo *suyu* construido en Unity 6 sobre la arquitectura vigente sigue esta secuencia reproducible de 8 pasos:
1. **Terreno y Sombreado Triplanar:** Elevar `Terrain` a `y = -40` para excavación de quebradas/socavones, asignar `AyniTerrenoAndino.shader` con losas calibradas a `0.60 m` y definir pasillo lateral en [`AyniLevelBounds`](Assets/Scripts/World/AyniLevelBounds.cs).
2. **Conjuntos y Obstáculos:** Colocar las 4 `Kanchas` con `AyniVillageBuilder`, calibrar los `8` obstáculos variados (`0.3–1.3 m` salto automático/manual, `1.3–2.4 m` trepa) e incrustar muros con `AyniMuroInca.shader`.
3. **Iluminación, Ambiente y Atmósfera:** Poblar fogones/antorchas con [`AyniFireLight`](Assets/Scripts/World/AyniFireLight.cs), rayos volumétricos (`AyniRayosSol.shader`) y perfiles climáticos en `AyniDynamicLighting` sincronizados con `World/Atmosfera/`.
4. **Enemigos y Jefe Multifase:** Configurar prefabs PBR Humanoid con los `11` clips variados de ataque, turnos grupales (`0.70–1.15 s`), jefe en 2 fases (`AyniBossPhaseDirector`) y su guion de réplicas (`AyniBossBarks`).
5. **Fauna Nativa y Misiones *Ayni*:** Poblar fauna sin colisionadores adaptada al bioma (o mallas 3D animadas) e inyectar desde `SifuCombatHUD` los scripts de evento, apacheta, ofrendas y quipus narrativos.
6. **Audio, Música y Voces Piper:** Importar `3` pistas *streaming* en `AyniMusicImport`, añadir líneas al archivo `Herramientas/Audio/voces_guion.txt` y regenerar `.ogg` en `Assets/Resources/AyniVoces/` con `generar_voces.py` manteniendo la clave FNV-1a sin corchetes.
7. **Sondas QA Automatizadas:** Verificar movimiento sin patinaje (`AyniLocomotionProbe`), misiones (`AyniObjectivesProbe`), envejecimiento 3D (`TestAgingSwap`) y fauna (`AyniFaunaProbe`).
8. **Empaquetado WebGL y Tráiler:** Validar memoria comprimida con [`AyniWebBuild`](Assets/Editor/AyniWebBuild.cs) y registrar tomas representativas mediante `AyniTrailerRunner` (incluyendo captura sonora por `AudioRenderer`).

### 7.3. Contratos Reutilizables en Runtime para Niveles 2 al 5
- **Salas y refuerzos ([`AyniEncounterSite.cs`](Assets/Scripts/World/AyniEncounterSite.cs)):** en `Awake()` clona una plantilla oculta (`*_Plantilla`) para generar patrullas y refuerzos en caliente vía `CreateRival(position, rotation, name)`, otorga `SecondWinds = 1` desde el final de `rivals`, calcula refuerzos por defecto según `Order` (`1, 2, 2, 3` cuando `reinforcements = -1`) y expone `All`, `OnPlayerEntered` y `OnCleared`.
- **Cinematografía de Fase 2 ([`AyniBossPhaseDirector.cs`](Assets/Scripts/Story/AyniBossPhaseDirector.cs)):** se suscribe a `EnemyController.OnPhaseTransitionStarted` / `OnPhaseStarted`, bloquea entrada (`AyniGameState.CinematicPlaying` / `LockInput()`), posiciona a Yari en guardia a `4.5 m` (`HoldForCinematic`), ejecuta cámara lenta (`timeScale = 0.4` durante `1.1 s`), orbita sobre el jefe y dispara `juicio`, `postura_rota` y `titulo_golpe` tras `1.3 s` con el rótulo `"SEGUNDA FASE"` (`"<Jefe> · Desatado"`).
- **Plantilla de reciprocidad ([`AyniPathRewards.cs`](Assets/Scripts/World/AyniPathRewards.cs)):** encapsula los `8` estados de camino (`Quipu`, `AmaruWarned`, `Chumpi`, `WeaversLost`, `CaptainSpared`, `CaptainSlain`, `ApuBlessing`, `ApuRejected`, más `ChampiDamageBonus = 1.2f`) con reinicio automático vía `SubsystemRegistration` y notificación reactiva `OnChanged`.

---
*Documento de Diseño de Niveles y Expansión — Proyecto Ayni: El Retorno del Guardián (`v0.18.1`).*

