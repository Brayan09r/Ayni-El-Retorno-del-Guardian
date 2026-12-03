# 🏔️ FUNDAMENTACIÓN CULTURAL ANDINA, GLOSARIO QUECHUA Y ENFOQUE ODS
# 🌄 AYNI: EL RETORNO DEL GUARDIÁN (`v0.18.1`)

> **Documento de Investigación Cultural, Narrativa Histórica y Sostenibilidad Ambiental (Agenda 2030)**  
> **Ejes Temáticos:** Cosmovisión del Tawantinsuyu · Arte Marcial *Rumi Maki / Takanakuy* · Ingeniería del *Qhapaq Ñan* · Fauna y Flora Andina · Objetivos de Desarrollo Sostenible (ODS)

---

## 📌 1. FUNDAMENTACIÓN EN LA COSMOVISIÓN ANDINA

El diseño narrativo y mecánico de **AYNI: El Retorno del Guardián** traduce conceptos filosóficos, arquitectónicos y rituales de los Andes centrales en sistemas interactivos de juego:

### 1.1. El Principio del *Ayni* (Reciprocidad Cósmica en el Combate y el Camino)
En la organización social y espiritual andina, el **Ayni** constituye la ley de reciprocidad simétrica (*"Hoy por ti, mañana por mí"*). No se limita al intercambio de trabajo agrícola (*minka*) entre familias del *ayllu*, sino que rige la relación sagrada entre los seres humanos, la **Pachamama** (Madre Tierra) y los **Apus** (espíritus tutelares de las montañas).
- **Traducción mecánica en los juicios:** Cuando un líder usurpador rompe el equilibrio saqueando o depredando el territorio, la violencia letal (**Venganza** / *Hucha*) perpetúa la degradación (*Ocaso de Cenizas* en `AyniDynamicLighting`), mientras que el **Perdón Ayni** en [`AyniPurificationManager.cs`](Assets/Scripts/Core/AyniPurificationManager.cs) y [`AyniTamboCaptain.cs`](Assets/Scripts/World/AyniTamboCaptain.cs) desarma al adversario, obliga a restituir lo tomado, reduce el contador de caídas del talismán (`DecreaseDeathCounter()`) y desencadena la restauración del valle.
- **Traducción mecánica en la travesía del Nivel 1 (`v0.11.0`–`v0.18.1`):** Todo lo que Yari entrega durante el recorrido regresa multiplicado en el duelo del puente: liberar a las **llamas del chasqui** y hacer **ofrendas a la Pachamama** devuelve vida y juventud; rescatar a las **tejedoras** brinda un *chumpi* que mitiga a la mitad el veneno; perdonar al **Capitán del Tambo** habilita la **bendición del Apu** en la **apacheta**; y abrir las **jaulas de la Portada** hace que la puma madre y el *kuntur* retribuyan la compasión asistiendo a Yari frente a Amaru.

### 1.2. El Talismán Sagrado *Illa*, la *Hucha* y la Energía Vital (*Kamaq*)
Las **Illas** son amuletos líticos o metálicos tallados con formas sagradas que condensan la fuerza vital o *Kamaq* otorgada por el rayo (*Illapa*) y el sol (*Inti*), mientras que la **Hucha** designa la carga o falta grave generada al actuar con crueldad y romper la armonía comunitaria.
- **Traducción mecánica:** En [`IllaTalismanSystem.cs`](Assets/Scripts/Core/IllaTalismanSystem.cs), la Illa resucita a **Yari** cada vez que cae, cobrándole años de juventud a cambio de sabiduría y pegada (y cambiando visualmente su cuerpo al modelo de **Yari Maduro** mediante `AyniAgingSystem` al superar los 35 años). Si Yari camina con justicia (perdonando al capitán), la **Apacheta** (`AyniApacheta`) le otorga la protección del Apu (`ProtectedFalls`, la próxima caída no cobra años); si se mancha de **Hucha** al ejecutarlo, la piedra rueda cuesta abajo y la bendición le es negada.

### 1.3. El Arte Marcial Ancestral *Rumi Maki* y el *Takanakuy*
El sistema de combate se inspira en las tradiciones marciales prehispánicas (*Rumi Maki*, "Mano o Puño de Piedra") y en el **Takanakuy** ("golpearse mutuamente"), práctica ritual vigente en los Andes peruanos (particularmente en Chumbivilcas, Cusco) donde los contendientes resuelven conflictos a puño limpio en un círculo comunitario para cerrar rencores y empezar el nuevo ciclo en paz.
- **Traducción mecánica:** [`AndeanCombatStanceModifier.cs`](Assets/Scripts/Combat/AndeanCombatStanceModifier.cs) ajusta proceduralmente el esqueleto Humanoid de Yari para sostener la postura característica del Takanakuy: centro de gravedad bajo (cadera `-12 cm`), torso inclinado adelante (`8°`), guardia alta protegiendo los pómulos y codos abiertos (`14°`), culminando los duelos decisivos con la elección ética del Ayni.

---

## 📖 2. GLOSARIO TERMINOLÓGICO QUECHUA–ESPAÑOL DEL PROYECTO

| Término Quechua / Andino | Significado Etimológico y Cultural | Aplicación en el Videojuego |
| :--- | :--- | :--- |
| **Ayni** | Reciprocidad mutua, correspondencia y equilibrio comunitario. | Sistema moral central (`AyniJudgment`, `AyniPurificationManager`) y reciprocidad de misiones en el Nivel 1. |
| **Yari** | Nombre propio inspirado en el coraje y la luz solar que despierta. | Protagonista y último Guardián del Sol; evoluciona visualmente entre su versión joven (`20–35`) y madura (`36+`). |
| **Amaru** | Serpiente mítica alada vinculada a los ríos, la selva alta y las fuerzas telúricas. | Jefe del Nivel 1 (*Amaru el Cazador*): antiguo niño del ayllu marcado por la sequía que dejó atrás a su hermana **Killa**; acecha por el camino, patrulla el puente (`AyniBossIntro`) y combate en dos fases. |
| **Killa** | "Luna"; nombre propio femenino quechua. | Hermana menor de Amaru cuyo nudo en el cuarto quipu revela su historia; nombrarla en el duelo hace dudar a Amaru y reduce un `40%` su postura (`KillaMoment`). |
| **Sayri** | Príncipe o caudillo militar. | Antagonista principal (*General Sayri el Usurpador*), integrado con su propio modelo 3D PBR riggeado (`GeneralSayri_Rigged.fbx`, `2.15 m`) y caminata (`Sayri_Walk`) sobre el puente colgante del prólogo (`AyniPrologueCast`). |
| **Illa** | Reliquia sagrada portadora de luz, fortuna y energía vital. | Talismán que resucita a Yari a cambio de envejecer (`IllaTalismanSystem`) y cuenta los años al caer (`AyniDeathAging`). |
| **Ayllu** | Comunidad familiar extendida andina basada en territorio común y trabajo mutuo. | Destino al que retornan las llamas liberadas, las vicuñas y el propio Amaru si recibe el perdón Ayni. |
| **Rumi Maki** | *Rumi* (piedra) + *Maki* (mano/puño): "Puño de Piedra". | Estilo de combate cuerpo a cuerpo de Yari (combos ligeros, pesados, patada trasera y desvíos). |
| **Takanakuy** | De *takay* (golpear) y *-nakuy* (mutuamente): duelo ritual comunitario. | Postura de guardia plantada y filosofía de resolución sin muerte del oponente. |
| **Qhapaq Ñan** | El Gran Camino Inca que integraba las cuatro regiones del Tawantinsuyu. | Calzada empedrada de 630 m (`0.60 m` por losa) que articula kanchas, patrullas, ofrendas y obstáculos del Nivel 1. |
| **Tawantinsuyu** | "Las cuatro regiones unidas" (*Chinchaysuyu, Antisuyu, Qullasuyu, Kuntisuyu*). | Mundo en el que transcurren las cinco misiones del juego. |
| **Antisuyu** | Región oriental de ceja de selva y bosques nubosos andinos. | Bioma del Nivel 1 (*Valle de las Sombras*), marcado por su selva quemada hasta la restauración final. |
| **Kancha** | Recinto rectangular amurallado con estructuras dispuestas en torno a un patio central. | Las 4 arenas de combate (`K1` a `K4`) generadas por [`AyniVillageBuilder.cs`](Assets/Editor/AyniVillageBuilder.cs), con iconografía de *Chakana* y *Tocapu* en la UI (`AyniInkaUI`). |
| **Tambo (*Tampu*)** | Albergue y centro de acopio estatal situado a lo largo del Qhapaq Ñan. | Recinto `K3 · Tambo del Camino`, gobernado por el **Capitán del Tambo** (`AyniTamboCaptain`). |
| **Chasqui (*Chaski*)** | Mensajero corredor del imperio que transmitía recados y *quipus* por relevos. | Arquetipo de `K1 · Puesto de Chasquis`, su corral de llamas (`AyniLlamaCorral`) y la persecución del quipu (`AyniQuipuChase`). |
| **Quipu (*Khipu*)** | Sistema incaico de cuerdas y nudos para registros contables y memoria histórica. | Tanto el quipu robado de los chasquis (desbloquea `AyniDartReadCue`) como los cuatro quipus biográficos de Amaru (`AyniAmaruQuipus`). |
| **Chumpi** | Faja textil andina tejida a mano con iconografía protectora y de identidad del ayllu. | Recompensa entregada por las tejedoras rescatadas (`AyniWeaversFire`) que reduce a la mitad la duración del veneno. |
| **Apacheta y Apu** | Montículo ceremonial de piedras en pasos de altura donde el caminante ofrenda una piedra al espíritu tutelar (*Apu*) de la montaña. | Santuario al salir del Tambo (`AyniApacheta`): concede vida llena y una caída sin costo de edad (`ProtectedFalls`). |
| **Hucha** | Culpa moral o desequilibrio ritual que ensombrece la relación con lo sagrado. | Motivo por el cual la apacheta rechaza la piedra si Yari ejecutó al Capitán del Tambo. |
| **Mullu** | Concha marina roja (*Spondylus*) altamente sagrada y usada en pagos rituales por lluvia y fertilidad. | Componente central junto con hojas de coca y flores en las 6 ofrendas a la Pachamama (`AyniOfferings`). |
| **Pirca (*Pirqa*) y Huanca** | Muro de piedra rústica con mortero de barro y monolito vertical ceremonial. | Modo `0` de [`AyniMuroInca.shader`](Assets/Shaders/AyniMuroInca.shader), hitos de las ofrendas y monolito del patio de `K1`. |
| **Champi** | Maza incaica de combate con cabezal estrellado de bronce o piedra. | Arma que el General Sayri empuña en el prólogo y trofeo que el Capitán del Tambo otorga si se opta por la Venganza (`+20%` daño a Amaru). |
| **Kuntur (Cóndor)** | Cóndor andino (*Vultur gryphus*), mensajero sagrado del *Hanan Pacha* (mundo superior). | Cinco cóndores planeando en térmicas y el cóndor liberado en `K4` que alerta cada dardo de Amaru (`+0.35 s`). |
| **Puma y Llama** | Felino guardián del *Kay Pacha* (mundo terrenal) y camélido doméstico de carga. | Ocho pumas territoriales en manada protectora (`PumaTerritory`), la puma madre aliada en `K4` y rebaños vivos de llamas animadas (`AyniLlamaCorral`, `FAUNA_ANDINA.md`). |
| **Alpaca, Vicuña y *Chaccu*** | Camélidos finos de altura y técnica ancestral comunitaria de arreo sostenible sin sacrificio de vicuñas. | Rebaños pastando cerca de las kanchas (alpacas lanudas y vicuñas ariscas) y liberación compasiva en `K4` (`+2 años`). |
| **Vizcacha y Atoq (Zorro)** | Roedor altoandino de roquedales (*Lagidium peruanum*) y zorro andino (*Lycalopex culpaeus*). | Colonias de vizcachas tomando sol en rocas y zorros rondando con trote diagonal los linderos (`FAUNA_ANDINA.md`). |
| **Queñual, Ichu y Cantuta** | Árbol altoandino (*Polylepis*), gramínea de puna y flor sagrada nacional inca. | Especies generadas por [`AyniReforestation.cs`](Assets/Scripts/Story/AyniReforestation.cs) al perdonar a Amaru. |
| **Intihuatana y *Sumak Kawsay*** | "Lugar donde se amarra el Sol" (observatorio monolítico) y "El Buen Vivir" en armonía comunitaria y natural. | Escenario clímax de la Misión 5 y rango legendario máximo de recompensa ética. |

---

## 🌱 3. ALINEACIÓN CON LOS OBJETIVOS DE DESARROLLO SOSTENIBLE (ODS — AGENDA 2030)

El proyecto integra la educación ambiental, la protección de la biodiversidad y la justicia restaurativa como reglas jugables reales. En particular, **todo el Nivel 1 vertebra el ODS 15 (Vida de Ecosistemas Terrestres)** desde tres planos complementarios:

1. **Protección Activa de la Fauna (*PumaTerritory* y *AyniCaptiveCages*):** Golpear a los pumas guardianes enfurece a su manada bajo la consigna *"La Pachamama defiende a sus hijos"*, mientras que liberar a la cría de puma, al cóndor y a las vicuñas capturadas por Amaru recompensa directamente la compasión con salud, juventud y ayuda táctica.
2. **Ofrendas a la Pachamama y Prácticas del Ayllu (`AyniLlamaCorral` y `AyniOfferings`):** Soltar a las llamas de carga y consagrar los pagos de *mullu* y coca junto al sendero refuerza el cuidado respetuoso de la naturaleza y las comunidades altoandinas.
3. **Resolución del Juicio Ayni — El Bosque de Queñuales (*Polylepis*) y la Selva Quemada:**
   Los bosques de **Queñual (`Polylepis`)** capturan la humedad de las nubes altoandinas y regulan las cabeceras de cuenca. En el Nivel 1, las consecuencias de la quema se reflejan tanto en los **61 árboles de los obstáculos** como en la **Selva Quemada** de troncos calcinados a ambos lados del Qhapaq Ñan ([`AyniBurntForest.cs`](Assets/Editor/AyniBurntForest.cs)). Cuando Yari perdona a Amaru:
   - La iluminación transiciona a *AmanecerAyni* con gradación cromática fresca (`AyniClimateGrade`) y lluvia purificadora.
   - Una ola expansiva ([`AyniReforestation.cs`](Assets/Scripts/Story/AyniReforestation.cs)) hace brotar queñuales adultos de corteza rojiza, ichu y cantutas en la plaza, mientras [`AyniReforestationRevival.cs`](Assets/Scripts/Story/AyniReforestationRevival.cs) propaga el reverdecimiento sobre los obstáculos y toda la selva del valle (copas y varas cerca del camino y recuperación del color vivo en las laderas lejanas), cerrando con la reflexión del **ODS 15**.

En las expansiones proyectadas (**Niveles 2 al 5**), el mismo esquema ético enlaza los **ODS 8 y 12** (trabajo decente y minería responsable en *Túpac* y *Mama Churi*), **ODS 6** (agua limpia en *Apo Rumi*) y **ODS 16** (paz e instituciones justas junto al General Sayri en el *Intihuatana*).

---

## 🎙️ 4. GUION NARRATIVO, QUECHUA Y VOCES SINTETIZADAS (`voces_guion.txt`)

Desde la versión `v0.15.0`–`v0.18.1`, todos los subtítulos mostrados por `AyniScreenFX.Caption` cuentan con doblaje automatizado en **96 clips `.ogg`** generados mediante **Piper TTS** a partir de [`Herramientas/Audio/voces_guion.txt`](Herramientas/Audio/voces_guion.txt) e invocados por hash FNV-1a en [`AyniVoice.cs`](Assets/Scripts/Core/AyniVoice.cs) (con atenuación automática del ambiente e independencia de teclas `[V]` / `[LT]`):

| Personaje / Momento | Frase en Quechua / Diálogo Implementado en Juego | Contexto y Efecto Narrativo |
| :--- | :--- | :--- |
| **Prólogo — General Sayri** | *"¡Tukukunkiñam, Yari! ¡Intiqa ñuqapmi!"* · Narradora: *"Sayri quebró su guardia con la Champi de bronce y lo arrojó al abismo."* | Enfrentamiento en el puente colgante sobre la garganta sagrada (`AyniPrologue`). |
| **Despertar — Illa Sagrada** | *"Hatariy, Intip Wawan... Aynita kutichiy."* · Narradora: *"No morirá mientras su corazón anhele volver a casa... pero cada vez que caiga, la Illa cobrará años de su vida."* | Pacto visual del talismán Illa latiendo antes de despertar al inicio del Qhapaq Ñan. |
| **Acecho en K1–K3 — Amaru y Yari** | Amaru: *"Corre, guardián. A mis presas siempre les dejo correr un poco."* · Yari: *"No huyo de ti, Amaru. Voy hacia ti."* | Réplicas interactivas tras despejar las kanchas; cambian si Yari perdonó o ejecutó al Capitán (`AyniHunterStalker`). |
| **Tambo y Apacheta — Capitán** | *"Bebe la chicha del tambo, guardián. Y deja una piedra en la apacheta del camino: el Apu escucha a quien camina con Ayni."* | Tras perdonar al capitán (`AyniTamboCaptain`); si fue ejecutado, la apacheta rechaza la piedra por *Hucha*. |
| **Quipus de Amaru — Killa (`K4`)** | Narradora: *"El último nudo lo ató su hermana Killa: «Vuelve a casa, Amaru. Ya no quiero maíz que huele a humo.»"* · Yari: *"¡Killa te espera en el Antisuyo, Amaru!"* | Leído el cuarto quipu (`AyniAmaruQuipus`), Yari lo nombra en Fase 2 quebrando el `40%` de su postura (`AyniBossBarks.KillaMoment`). |
| **Duelo en el Puente — Amaru** | *"Sayri te arrojó al abismo una vez. Yo terminaré su trabajo."* · Yari: *"Sayri te mintió, como nos mintió a todos."* | Diálogo del puente y transición dramática antes del **Juicio Ayni** (`AyniBossIntro` / `AyniJudgment`). |
| **Desenlace — Ayni vs. Venganza** | Ayni: *"Amaru vuelve al ayllu de su infancia. Killa lo espera con las vicuñas, al borde de la selva."* · Venganza: *"Al borde de la selva, Killa seguirá esperando a un hermano que no volverá."* | Cierre condicional según si se conocía la historia de Killa y si se eligió Perdón Ayni o Venganza (`AyniLevelOutcome`). |

### 4.1. Orquestación de Réplicas, *Barks* de Amaru y Memoria Moral (`AyniBossBarks` · `AyniPathRewards`)
- **Normalización e independencia de mando ([`AyniVoice.cs`](Assets/Scripts/Core/AyniVoice.cs)):** `Normalize()` descarta etiquetas `<...>`, teclas entre corchetes `[...]` (`[V]`/`[LT]`) y prefijos de hablante en mayúsculas (`< 32` caracteres), indexando cada `.ogg` con FNV-1a (`2166136261u` / `16777619u`). Las respuestas de Yari (`Reply`) esperan `HoldFor(seconds) = Mathf.Max(seconds, LastLength + 0.35f)` mientras `AyniVoiceDucker` atenúa la música a `MusicDuck = 0.55f`.
- **Reacciones en vivo de Amaru ([`AyniBossBarks.cs`](Assets/Scripts/Story/AyniBossBarks.cs)):** intercala `5` provocaciones dentro de `8 m` cada `16–26 s` (`tauntMin = 16`, `tauntMax = 26`), responde inmediatamente tras el conteo de edad de `AyniDeathAging`, ordena `CallHunters()` `1.2 s` después de iniciar su Fase 2 para reforzar la espalda de Yari, confiesa la mentira de Sayri al bajar del `55%` de salud en fase final (`AyniVoice.Reply` con réplica de Yari) y ejecuta **`KillaMoment()`** (si `AyniAmaruQuipus.KnowsStory` y salud `< 80%`), quebrando un `40%` (`MaxStructure * 0.4f`) de su postura tras un destello áureo.
- **Memoria ética del recorrido ([`AyniPathRewards.cs`](Assets/Scripts/World/AyniPathRewards.cs)):** mantiene los `8` estados de reciprocidad o falta (`Quipu`, `AmaruWarned`, `Chumpi`, `WeaversLost`, `CaptainSpared`, `CaptainSlain`, `ApuBlessing`, `ApuRejected`, además del multiplicador `ChampiDamageBonus = 1.2f`), propagando cambios en vivo hacia el HUD (`OnChanged`) y reiniciándose automáticamente en cada carga de escena (`SubsystemRegistration`).

---
*Documento de Fundamentación Cultural y Narrativa — Proyecto Ayni: El Retorno del Guardián (`v0.18.1`).*
