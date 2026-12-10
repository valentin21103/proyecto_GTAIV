# Analisis de memoria de texturas y modelos (10/12/2026)

GTA IV es de 32 bits (con LAA llega a 4 GB): los mods de texturas en alta llenan la memoria de streaming
y aparecen tirones y texturas que desaparecen. No se puede pasar el juego a 64 bits.

Cuanto agrega cada mod activo sobre el juego original (memoria fisica de los recursos que reemplaza o agrega;
no todo esta cargado a la vez):

| Mod | Recursos | Extra vs original | Que es |
|---|---|---|---|
| 9 Project Glass | 375 | +204 MB | vidrios y ventanas de edificios |
| Warcaco Graphics Mod (Vortex) | gtxd + Brooklyn + vehicles | +170 MB (gtxd +99 MB fijo: calles) | asfalto y Brooklyn en alta |
| 6 Characters Fixes | 299 | +152 MB | personajes |
| 4 Higher Resolution Misc Pack | 534 | +144 MB | objetos chicos |
| 5a Vehicle Mods | 143 | +95 MB | texturas de autos |
| Various Fixes | 2241 | +81 MB | arreglos generales |
| 8 Better Vegetation | 54 | +49 MB | arboles |
| GTAIV.EFLC.FusionFix / 9Y.GTAIV.EFLC.FusionFix | 430 / 300 | +29 / +29 MB | 9Y re-aplica FusionFix despues de TACE (9X): no es un duplicado para sacar |

HD Vanilla Weapons ya estaba apartado en `_disabled/vortex_update` (era +116 MB en 18 armas: la glock
pasaba de 0,1 a 12 MB).

Decision: primero diagnostico con `DisplayMemoryStats = 1` y el contador de FPS de FusionFix.
