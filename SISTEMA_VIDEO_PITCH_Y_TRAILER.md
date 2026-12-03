# 🎬 SISTEMA DE TRÁILER, VIDEO PITCH Y MODELO DE NEGOCIO
# 🌄 AYNI: EL RETORNO DEL GUARDIÁN (`v0.18.1`)

> **Documento de Ingeniería Audiovisual, Automatización de Captura y Propuesta de Sostenibilidad**  
> **Fuentes Verificadas en `main` (`e99538d`):** [`Assets/Editor/AyniTrailerRunner.cs`](Assets/Editor/AyniTrailerRunner.cs) · [`Trailer/montaje/`](Trailer/montaje/edit.py) · [`placas_pitch.py`](Herramientas/Video/placas_pitch.py) · [`montar_pitch.py`](Herramientas/Video/montar_pitch.py)

---

## 📌 1. ALCANCE Y ESTADO EN EL REPOSITORIO

El proyecto **AYNI: El Retorno del Guardián** integra en la rama `main` dos líneas complementarias de producción audiovisual automatizada desarrolladas para exhibición técnica y presentación en la **Feria de Proyectos 2026**:

1. **Sistema de Tráiler de Ingeniería:** Implementado en [`Assets/Editor/AyniTrailerRunner.cs`](Assets/Editor/AyniTrailerRunner.cs) y [`Trailer/montaje/`](Trailer/montaje/edit.py), genera tomas deterministas in-engine a `30 fps` en `1920×1080` y las ensambla mediante Python (`numpy`, `scipy`, `Pillow`, `opencv-python`, `pygments`, `ffmpeg`) en [`Trailer/Ayni_Trailer_Nivel1.mp4`](Trailer/Ayni_Trailer_Nivel1.mp4) con banda sonora andina sintetizada por código.
2. **Sistema de Video Pitch con Audio In-Engine (integrado en `main` vía `e99538d`):** Evolución construida en los commits `6828933` y `65bd9e4` (originalmente en `feat/video-pitch` y fusionada en `main` el `1 de diciembre de 2026`) que añade captura directa de audio desde Unity mediante `AudioRenderer`, seis tomas coreografiadas específicas para feria y el ensamblador automático [`placas_pitch.py`](Herramientas/Video/placas_pitch.py) + [`montar_pitch.py`](Herramientas/Video/montar_pitch.py) (`MP4 1080p` con placas temáticas, modelo de negocio y código QR hacia Unity Play).

---

## 🎥 2. CAPTURA DETERMINISTA IN-ENGINE (`AyniTrailerRunner.cs`)

### 2.1. API de Control y Flujo de Grabación
La clase estática [`AyniTrailer`](Assets/Editor/AyniTrailerRunner.cs#L32) y su controlador `AyniTrailerRunner` operan directamente sobre la vista de juego (*Game View*) incluyendo el HUD y los efectos de pantalla (`AyniScreenFX`), escribiendo archivos MP4 en la carpeta `Trailer/tomas/` (excluida de `Assets/`):

| Comando / Método | Fase de Uso | Función Técnica |
| :--- | :--- | :--- |
| `Ayni.Editor.AyniTrailer.GameViewHD` | Antes de Play | Redimensiona la vista de juego a `1920×1080` preservando la resolución previa en `EditorPrefs`. |
| `Ayni.Editor.AyniTrailer.Arm <toma>` | Antes de Play | Registra la toma en `EditorPrefs` para iniciar la captura automáticamente al entrar en Play Mode (usado en el prólogo). |
| `Ayni.Editor.AyniTrailer.Shot <toma>` | En Play | Ejecuta la corrutina de dirección autónoma (posicionamiento de Yari, cámara y simulación mediante `AyniInput`). |
| `Ayni.Editor.AyniTrailer.GameViewRestore` | Al finalizar | Restaura las dimensiones previas de la vista de juego. |

Para eliminar caídas de fotogramas durante combates complejos, `AyniTrailerRunner` fija `Time.captureFramerate = 30`, lee el framebuffer con `ScreenCapture.CaptureScreenshotIntoRenderTexture`, ajusta coordenadas de píxel en plataformas con origen invertido y codifica mediante `UnityEditor.Media.MediaEncoder` en H.264 con tasa de bits alta. El conmutador `RunShot` soporta `14` tomas base (`prueba`, `prologo`, `salto`, `salto_lado`, `aldea`, `casa`, `casa_dentro`, `combate1`–`combate4`, `jefe`, `renacer`, `renacer_pie`) más las `6` tomas de feria añadidas en `6828933`.

### 2.2. Captura de Audio con `AudioRenderer` y Tomas de Feria (`6828933` / `e99538d`)
La ampliación integrada en [`AyniTrailerRunner.cs`](Assets/Editor/AyniTrailerRunner.cs) (`+331` líneas respecto a la versión inicial) permite grabar simultáneamente la música de [`AyniLevelMusic.cs`](Assets/Scripts/Story/AyniLevelMusic.cs) y los efectos de [`AyniAudio.cs`](Assets/Scripts/Core/AyniAudio.cs) sincronizados cuadro a cuadro:

1. **Inicialización de pista de audio:** Crea `AudioTrackAttributes` con la frecuencia de `AudioSettings.outputSampleRate` y `1` o `2` canales según `AudioSettings.speakerMode`. Guarda y desactiva temporalmente `EditorUtility.audioMasterMute = false` (necesario porque el puente de pruebas silencia el editor, lo que produciría muestras en cero) y ejecuta `AudioRenderer.Stop()` antes de `AudioRenderer.Start()` para recuperarse limpiamente si una toma previa se interrumpió por recompilación.
2. **Sincronización por fotograma:** En cada paso de `30 fps`, solicita `AudioRenderer.GetSampleCountForCaptureFrame()`, extrae los flotantes intercalados en un `NativeArray<float>` temporal con `AudioRenderer.Render(samples)` y los entrega a `encoder.AddSamples(samples)` antes de liberar el buffer nativo.
3. **Preparación automática del Video Pitch (`PreparePitch`, `GodLoop` y `FightFast`):** Cancela la espera inicial de `AyniTutorial`, cierra el tutorial si bloquea `timeScale = 0`, mantiene a Yari invulnerable mediante `God(true)` y dirige combates acelerados mediante `FightFast` dejando al HUD inca mostrar la acción limpia.
4. **Seis nuevas tomas especializadas para exposición (`v0.10.0`–`v0.18.1`):**
   - `pitch_camino`: parkour automático sobre obstáculos bajos y entorno vivo con llamas.
   - `pitch_kancha`: presentación de rivales en rutina ambiental, combate por turnos de dos atacantes y llegada de oleada de refuerzos con enemigo furioso (*Segundo Aliento*).
   - `pitch_patrulla`: emboscada de patrullas itinerantes entre kanchas (`AyniRoadPatrols`).
   - `pitch_pumas`: reacción de la manada territorial protectora sin muerte letal del puma (**ODS 15**).
   - `pitch_illa`: derrota controlada y cuenta ceremonial de años por la Illa.
   - `pitch_jefe`: secuencia íntegra en el puente con espera/rugido de Amaru, presentación, transición de segunda fase con llamada de cazadores, **Juicio Ayni**, perdón y renacimiento del bosque.

---

## 🧩 3. PIPELINE OFFLINE DE MONTAJE DEL TRÁILER (`Trailer/montaje/`)

Para el montaje de [`Trailer/Ayni_Trailer_Nivel1.mp4`](Trailer/Ayni_Trailer_Nivel1.mp4), los cuatro módulos Python presentes en `Trailer/montaje/` operan fotograma a fotograma sin edición manual:

| Script | Responsabilidad Técnica | Especificación Verificada |
| :--- | :--- | :--- |
| [`edit.py`](Trailer/montaje/edit.py) | Secuenciación del guion (`SHOTS`) y paneles de código | Compone transiciones (`dissolve`, `dip`), barras cinematográficas, *lower thirds* y 6 tarjetas `CodePanel` con código real de `YariCombatController`, `AyniVillageBuilder`, `AyniEncounterSite`, `StructureSystem`, `AyniPurificationManager` y `AyniReforestationRevival`. |
| [`gfx.py`](Trailer/montaje/gfx.py) | Motor de capas gráficas RGBA (`1920×1080`) | Dibuja la *chakana* escalonada, sombreados gaussianos, tipografías `Lora` / `Inter` / `DejaVuSansMono` y coloreado sintáctico C# mediante `Pygments`. |
| [`synth.py`](Trailer/montaje/synth.py) | Sintetizador físico-espectral andino (`44100 Hz`) | Genera por código ondas de **quena** (vibrato retrasado y ruido de soplo filtrado), **zampoña / siku** (armónicos impares aireados), **charango y guitarra** (algoritmo de cuerda pulsada *Karplus-Strong*), **bombo**, **aro**, **chajchas** y envolventes ADSR. |
| [`music.py`](Trailer/montaje/music.py) | Composición rítmica y armónica (`67.8 s` a `100 BPM`) | Estructura progresiva sobre la secuencia armónica `Am – C – G – F – Em` alineada con los cortes de `edit.py` (introducción nocturna de quena, groove de charango/bombo en kanchas y clímax de zampoña en el duelo y reforestación). |

### 3.1. Parámetros Físico-Espectrales y Masterización Offline ([`synth.py`](Trailer/montaje/synth.py) · [`music.py`](Trailer/montaje/music.py))
- **Modelado físico y síntesis (`SR = 44100 Hz`, semilla `default_rng(7)`):** utiliza filtrado paso-bajo en cascada de doble polo (`scipy.signal.lfilter`), **Karplus-Strong** para cuerdas pulsadas (anillo excitado filtrado entre `2500 Hz` y `9500 Hz` según `bright`, realimentación con amortiguamiento `damp = 0.996 - 0.0015 * (1 - bright)`), **quena** (`5` armónicos, deslizamiento `bend = 0.03`, vibrato `5.2 Hz` tras `0.18 s` y aire `1400–5200 Hz`), **zampoña** (`1°/3°/5°` armónicos y soplo `900–4200 Hz`), **bombo** (`95 → 44 Hz` grave y `150 → 70 Hz` agudo), **aro** (`820 + 1730 Hz`), **chajcha** (`> 3500 Hz`) y viento con doble LFO (`180–700 Hz`).
- **Espacialización y cadena de mezcla (`music.py`):** ubica cada pista en estéreo por potencia constante (`Mix.add`), aplica filtro paso-alto Butterworth de 4.º orden a `38 Hz`, reverberación por convolución (`fftconvolve`, `2.4 s`, mezcla `0.22`, respuesta paso-bajo a `4500 Hz`), compresión suave mediante `tanh(x * 1.15) / tanh(1.15)`, fundidos (`0.4 s` entrada / `2.2 s` salida) con ganancia `0.66` en PCM 16-bit a lo largo de sus tramos cronometrados (`0.0–8.4` prólogo, `8.4–12.0` título, `12.0–14.4` despertar, `14.4–21.6` camino, `21.6–31.2` aldea, `31.2–46.2` combate, `46.2–48.6` juicio, `48.6–53.4` perdón, `53.4–63.0` bosque renace y `63.0–67.8 s` acorde final).

---

## 🖥️ 4. ENSAMBLADO DEL VIDEO PITCH DE FERIA (`Herramientas/Video/`)

Integrados en `main` mediante `e99538d` (procedentes de `65bd9e4`), los scripts [`placas_pitch.py`](Herramientas/Video/placas_pitch.py) y [`montar_pitch.py`](Herramientas/Video/montar_pitch.py) automatizan el montaje completo del video expositivo de feria en `1080p` (`h264`, `crf 18`, `30 fps`, audio `AAC 192 kbps` a `48 kHz`):

1. **Diseño visual unificado con `AyniInkaUI` ([`placas_pitch.py`](Herramientas/Video/placas_pitch.py)):** Emplea exactamente la paleta pétrea y áurea del juego en escena (`STONE = (21, 17, 14)`, `STONE2 = (34, 27, 22)`, `GOLD = (219, 168, 77)`, `BONE = (236, 226, 205)`, `JADE = (110, 190, 150)`, `GRANA = (190, 52, 40)`), franjas superiores e inferiores de *tocapu* geométrico y una *chakana* calada en el tercio derecho.
2. **Subtítulos transparentes (*Lower Thirds*):** Genera `11` bandas RGBA sobrepuestas mediante filtro `overlay` y fundidos alfa de `0.35 s` con filete dorado izquierdo, destacando las mecánicas durante los clips de gameplay sin pausar el ritmo de exposición.
3. **Orquestación en `ffmpeg` ([`montar_pitch.py`](Herramientas/Video/montar_pitch.py)):** Procesa cada placa en un segmento independiente (`fade in/out` de `0.4 s` y cursor continuo sobre la pista musical `musica.mp3` a volumen `0.55`), intercala los recortes de captura de Unity con sus pistas originales o pista silenciosa `anullsrc` cuando corresponde, y concatena todo con marcador `+faststart` optimizado para reproducción web y proyector.

---

## 📈 5. PROPUESTA DE VALOR, IMPACTO ODS Y MODELO DE NEGOCIO (FERIA 2026)

Las placas institucionales definidas en [`placas_pitch.py`](Herramientas/Video/placas_pitch.py) sintetizan el planteamiento académico, ambiental y comercial de **AYNI: El Retorno del Guardián**:

| Eje Estratégico | Placa Base | Contenido Estructurado del Proyecto |
| :--- | :--- | :--- |
| **Problemática** | `10_problema` | Baja presencia o representación superficial de la cultura andina en videojuegos populares, escasez de producciones peruanas con acabado táctico competitivo y enfoque sermoneador (poco experiencial) de la educación ecológica. |
| **Solución Tecnológica** | `20_solucion` | Acción marcial táctica en 3ª persona estilo *Sifu* y *Rumi Maki* a lo largo del Qhapaq Ñan, donde cada caída cobra años mediante la Illa y el desenlace (**Juicio Ayni**) contrasta la devastación frente a la restauración viva del valle. |
| **Ingeniería de Software** | `70_tecnologia` | Prototipo funcional estudiantil desarrollado en Unity 6 (URP) y C# con IA por turnos y oleadas, jefe multifase dialogado, modelado Tripo3D + Blender + Mixamo, síntesis sonora en Python y música Suno *(la placa original registra la fotografía de `v0.10.0`, superada tras el cierre `v0.18.1` + `e99538d` con `301` commits en `main`)*. |
| **Impacto ODS** | `80_ods` | **ODS 15** — **Meta 15.7** (combate a la caza furtiva mediante protección en manada de los pumas) y **Meta 15.2** (reforestación en tiempo real de los bosques de queñuales); respaldado por **ODS 4** y **ODS 11** mediante patrimonio arquitectónico inca (*kanchas*, *Qhapaq Ñan*) y vocabulario quechua. |
| **Modelo de Negocio y Sostenibilidad** | `85_negocio` | 1. **Distribución Digital B2C:** Lanzamiento en **Steam** e **itch.io** a precio accesible (`USD 7.99` / aprox. `S/ 30`), manteniendo gratuita la demo web del Nivel 1 en **Unity Play** como embudo de adquisición.<br>2. **Licencia Educativa B2B/B2G:** Paquete para colegios e institutos acompañado de guía docente sobre reciprocidad (*Ayni*) y metas del **ODS 15**.<br>3. **Estructura de Costos Ligera:** Desarrollo apalancado en software libre/educativo y publicación con tarifa única de `USD 100` en Steam Direct. |
| **Cierre y Llamado a la Acción** | `90_cierre` | Proyección hacia los Niveles 2 al 5 (*Canteras*, *Acueductos*, *Palacio Alquímico* y *General Sayri*), pruebas de juego con usuarios y código **QR** directo hacia la versión jugable en navegador. |

---

## 🎞️ 6. ESCALETA DEL VIDEO PITCH Y BANDAS *LOWER THIRD* (`montar_pitch.py`)

El script [`montar_pitch.py`](Herramientas/Video/montar_pitch.py) ensambla `12` bloques secuenciales de ~`3.5 minutos` combinando tarjetas fijas y clips de juego con `11` rótulos transparentes (`lower_third`):

| Orden | Bloque (`segments`) | Fuente / Tomas y Placas | Rótulos (*Lower Thirds*) Superpuestos |
| :---: | :--- | :--- | :--- |
| `01` | `s00_titulo` | Placa `00_titulo.png` (`6 s`) | Chakana dorada, título, equipo ISI 2026 y versión base. |
| `02` | `s01_prologo` | Clip `prologo.mp4` (`1.0 s` hasta `40 s`) | Emboscada nocturna en el puente y pacto con el talismán Illa. |
| `03` | `s02_problema` | Placas `10_problema.png` + `20_solucion.png` (`8 s` c/u) | Exposición del vacío cultural y la propuesta lúdica andina. |
| `04` | `s03_camino` | Clip `pitch_camino.mp4` (`5.7 s`) | `lt_parkour`: *"Parkour fluido — Corriendo, Yari salta solo troncos y muros bajos"*. |
| `05` | `s04_llamas` | Clip `pitch_llamas.mp4` | `lt_fauna`: *"Fauna andina viva — Llamas, alpacas, vicuñas, vizcachas y cóndores junto al camino"*. |
| `06` | `s05_kancha` | Clip `pitch_kancha.mp4` (`hasta 50 s`) | `lt_rivales` (*Rivales vivos*), `lt_turnos` (*Peleas tácticas: 2 a la vez*) y `lt_oleada` (*Oleadas y FURIOSO*). |
| `07` | `s06_patrulla` | Clip `pitch_patrulla.mp4` (`7.2 s`) | `lt_patrulla`: *"El camino no está vacío — Parejas de guardias patrullan entre kancha y kancha"*. |
| `08` | `s07_pumas` | Clip `pitch_pumas.mp4` (`10.5 s`) | `lt_pumas`: *"Los pumas no mueren — Si atacas a uno, la manada lo defiende · ODS 15"*. |
| `09` | `s08_illa` | Clip `pitch_illa.mp4` (`4.8 s`) | `lt_illa`: *"La Illa cobra años — Cada caída envejece a Yari"*. |
| `10` | `s09_espera` | Clip `pitch_jefe_espera.mp4` | `lt_amaru`: *"Amaru el Cazador — Espera en el puente y te habla antes del duelo"*. |
| `11` | `s10_jefe` | Clip `pitch_jefe.mp4` (`hasta 61 s`) | `lt_fase2` (*Amaru llama a sus cazadores*) y `lt_juicio` (*Perdonar hace brotar el bosque · ODS 15*). |
| `12` | `s11_cierre` | Placas `70_tecnologia`, `80_ods`, `85_negocio`, `90_cierre` (`8 s` c/u) | Cierre tecnológico, impacto ODS 15, modelo de negocio y código QR web. |

---

## ⚙️ 7. PROCEDIMIENTO DE GENERACIÓN REPRODUCIBLE

1. **Preparación de capturas en Unity (`AyniAgentBridge` / `AyniTrailer`):** Ejecutar `GameViewHD` antes de entrar en Play Mode, armar `prologo` con `Arm prologo` y disparar sucesivamente `Shot pitch_camino`, `pitch_kancha`, `pitch_patrulla`, `pitch_pumas`, `pitch_illa` y `pitch_jefe` directamente desde `main` (`e99538d`), finalizando con `GameViewRestore`.
2. **Generación del Tráiler Técnico de Ingeniería:** Ejecutar `music.py` seguido de `edit.py` dentro de `Trailer/montaje/` para producir [`Trailer/Ayni_Trailer_Nivel1.mp4`](Trailer/Ayni_Trailer_Nivel1.mp4).
3. **Generación del Video Pitch de Feria:** Ejecutar `python Herramientas/Video/placas_pitch.py <carpeta_placas> <qr_play.png>` y ensamblar con `python Herramientas/Video/montar_pitch.py <carpeta_tomas> <carpeta_placas> <musica.mp3> <salida.mp4>` verificando la disponibilidad de `ffmpeg`, `ffprobe` y `Pillow` en el entorno.

---
*Documento de Tráiler, Video Pitch y Modelo de Negocio — Proyecto Ayni: El Retorno del Guardián (`v0.18.1`).*

