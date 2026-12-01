# 🔍 AUDITORÍA DE CONTRIBUCIONES, HISTORIAL GIT Y TRAZABILIDAD DE HITOS
# 🌄 AYNI: EL RETORNO DEL GUARDIÁN (`v0.3.0` ➔ `v0.18.1` + `feat/video-pitch`)

> **Documento de Trazabilidad de Ingeniería y Control de Versiones**  
> **Línea Base Auditada:** Commit `4c88a31` en `main` (`288` commits históricos) + Rama paralela `origin/feat/video-pitch` (`65bd9e4`, `2` commits)

---

## 📌 1. OBJETIVO DE LA AUDITORÍA

El presente informe consolida la trazabilidad histórica del repositorio **AYNI: El Retorno del Guardián**, verificando commit por commit el aporte real de cada integrante del equipo entre las versiones `v0.3.0` y `v0.18.1`, las ramas remotas activas e integradas, los Pull Requests cerrados y los elementos técnicos pendientes de publicación o fusión en la rama principal.

---

## 👥 2. DISTRIBUCIÓN VERIFICADA POR COLABORADOR (`4c88a31`)

Hasta el cierre de sincronización documental `4c88a31`, la rama `main` acumula **`288` commits** (complementados por **`2` commits adicionales** en la rama `origin/feat/video-pitch`). El desglose global y el correspondiente específicamente al tramo más reciente de expansión del Nivel 1 (`c9a949c..1fe766c`, **`170` commits de código y contenido**) muestran la distribución siguiente:

| Colaborador (`git author`) | Total en `main` (`4c88a31`) | Tramo Reciente (`c9a949c..1fe766c`) | Ramas Adicionales | Rol Técnico Dominante Observado |
| :--- | :---: | :---: | :--- | :--- |
| **`Brayan09r`** | **120** | **98** | `feat/feria-integracion` *(fusionada)* | Arquitectura del entorno andino, Yari Maduro 3D (`Yari_Aged_Rigged.fbx`), misiones Ayni (`K1`–`K4`), fauna 3D riggeada, `96` voces Piper, cámara bajo techo, selva quemada, `8` obstáculos, tráiler y WebGL. |
| **`RagnarLoth21` / `BennJulius`** | **67** *(60 + 7)* | **29** *(28 + 1)* | `origin/feat/video-pitch` (**+2** commits `6828933`, `65bd9e4`) | Combate estilo *Sifu*, prólogo, mando Xbox (`AyniRumble`), `AyniInkaUI`, `v0.10.0` (turnos grupales, segundo aliento, patrullas, pumas guardianes, límites del nivel, música Suno), sondas de editor y sistema de Video Pitch con `AudioRenderer`. |
| **`JuniorEspiritu`** | **40** | **17** | `main` | Escena `Assets/MianMenu/MainMenu.unity`, paneles funcionales (`MainMenuPanels`, `MenuButtonFeedback`: audio por canal, resolución, pantalla completa y créditos animados), modelo optimizado `Puma_Tripo.fbx` y ajuste de escena/rocas. |
| **`Jhosue2330`** | **31** | **26** | `feat/iluminacion-andina`, `feat/fauna-andina` *(ambas fusionadas)* | Iluminación ceremonial (`AyniDynamicLighting`, `AyniFireLight`, shader `AyniRayosSol.shader`), módulo de atmósfera reactiva (`Assets/Scripts/World/Atmosfera/`) y fauna andina procedural (`39` animales, `FAUNA_ANDINA.md`). |
| **`Antonnyy`** | **30** | *(+`10` commits `ce8b68c..4c88a31` sobre `1fe766c`)* | `docs/documentacion-ingenieria` | Ingeniería de documentación integral (`9` documentos principales sincronizados a `v0.18.1`), matrices QA (`TC-01`–`TC-28`), catálogo/licencias (`Issue #9`), glosario Quechua/ODS y eliminación de diagramas. |

---

## 🗓️ 3. LÍNEA TEMPORAL DE HITOS, TAGS GIT Y PULL REQUESTS

| Hito / Versión | Tag Git / PR | Fecha | Autor / Integrador | Resumen Verificado de Cambios |
| :--- | :--- | :--- | :--- | :--- |
| **`v0.3.0`** | Tag `v0.3.0` (`362aeb2`) | 29 sep 2026 | Equipo / Sync GDD | UI Canvas uGUI en URP, estabilidad de locomoción, combate base y documentación inicial. |
| **`v0.4.0`** | Tag `v0.4.0` (`930bc3e`) | 04 oct 2026 | Integración `feat/combat-animations` | Combate *Rumi Maki* con `29` clips iniciales, Jefe Amaru 3D (`Amaru_Rigged.fbx`) y `AndeanCombatStanceModifier`. |
| **`v0.5.0`** | Tag `v0.5.0` (`b53ab0a`) · PR `#1` | 06 oct 2026 | `RagnarLoth21` / `Brayan09r` | Prólogo en el puente, mando Xbox, esquivas *Sifu*, Juicio Ayni, aldea inca de `4` kanchas y `4` tipos de rivales. |
| **`v0.6.0`** | Tag `v0.6.0` (`fe8caf5`) · PR `#2` | 06 oct 2026 | `RagnarLoth21` | `42` SFX procedurales en Python, patada hacia atrás y selección direccional de rival. |
| **`v0.7.0`** | Tag `v0.7.0` (`2b699fa`) · PR `#3` | 25 oct 2026 | `RagnarLoth21` | Sistema multifase para jefes, menú de pausa con volumen y balanceo lateral (*Sway*). |
| **`v0.8.0`** | Tag `v0.8.0` (`9a4dfef`) · PR `#6` | 25 oct 2026 | `RagnarLoth21` / `Jhosue2330` | Parkour contextual (`YariTraversal`), iluminación andina (`v0.8.0`), trazado anti-patinaje e integración `feat/iluminacion-andina`. |
| **`v0.9.0`** | Tag `v0.9.0` (`bc509db`) · PR `#8`, PR `#10` | 01–02 nov 2026 | `RagnarLoth21` / `Brayan09r` / `JuniorEspiritu` | Prólogo nocturno real, modelo 3D `GeneralSayri_Rigged.fbx`, Menú Principal + Opciones/Créditos, `AyniInkaUI`, `AyniDeathAging` y `AyniBossIntro`. |
| **`v0.10.0`** | Tag `v0.10.0` (`267f80d`) · PR `#11` | 11–17 nov 2026 | `RagnarLoth21` / `Jhosue2330` / `JuniorEspiritu` | Versión de Feria ISI 2026: rivales ambientales, turnos (`2` atacantes), segundo aliento (*FURIOSO*), oleadas, patrullas, pumas en manada, `AyniLevelBounds`, auto-salto corriendo, música Suno, `Puma_Tripo.fbx`, `39` animales procedurales y `Atmosfera/` reactiva. |
| **`Yari Maduro` + `v0.11.0`** | Sin tag aún (`311efa7`..`a8a2a35`) | 18–21 nov 2026 | `Brayan09r` | Cambio físico a `Yari_Aged_Rigged.fbx` (>35 años), panel `AyniLevelObjectives` y 4 apariciones acechantes de Amaru (`AyniHunterStalker`). |
| **`v0.12.0` – `v0.13.1`** | Sin tag aún (`e87892d`..`b13d2bf`) | 21 nov 2026 | `Brayan09r` | Jaulas de fauna (`K4`) y aliados (`AyniFreedAllies`), quipu fugitivo (`K1`), trampas de lazo, tejedoras (`K2`, *Chumpi*), anillo `AyniDartReadCue`, fauna 3D riggeada (`AyniFauna3DSetup`) y corrección de patinaje de pezuñas. |
| **`v0.14.0` – `v0.14.2`** | Sin tag aún (`b9278e7`..`e4e47c2`) | 21 nov 2026 | `Brayan09r` | Mini Juicio del Capitán del Tambo (`K3`), bendición/rechazo de la **Apacheta** (`ProtectedFalls`), galope desfasado sin estirones y sonda `AyniFaunaProbe`. |
| **`v0.15.0` – `v0.16.0`** | Sin tag aún (`fe9ce59`, `556d52a`) | 21–22 nov 2026 | `Brayan09r` | `78` ➔ `88` voces sintéticas Piper (`AyniVoice` por hash FNV-1a), respuestas de Yari, *ducking* musical al `55%` y `4` quipus secretos sobre **Killa**. |
| **`v0.17.0` – `v0.18.1`** | Sin tag aún (`31641f2`..`1fe766c`) | 22–28 nov 2026 | `Brayan09r` | Cámara bajo techo (`ThirdPersonSifuCamera`), turnos escalonados (`0.70–1.15 s`, `+0.42 s`), `11` clips de ataque, ráfagas de `4` dardos, `8` obstáculos variados, *Selva Quemada* (`450`+`75` troncos), corral de llamas (`K1`), `6` ofrendas (`96` voces) y rendición de rivales. |
| **`feat/video-pitch`** | Rama remota `origin/feat/video-pitch` (`6828933`, `65bd9e4`) | 24 nov 2026 | `RagnarLoth21` | Grabación con `AudioRenderer` en `AyniTrailerRunner`, `6` tomas de feria y ensamblador Python `placas_pitch.py` / `montar_pitch.py` con modelo de negocio **ODS 15**. |
