# Isla Control — archivos de actualización · update files

**Versión más reciente · newest version: 8.76.0** (175 MB)

- Un bosque nuevo: el Barranco del Cardonal
- Cuando llueve, el agua baja por el barranco
- El juego se ve siempre en horizontal

## Español

Aquí se guarda la versión más reciente del juego Isla Control para Android, cortada en 11 trozos.
**No hace falta descargar nada de aquí a mano.** Cuando el juego se abre con internet mira el archivo
`version.json`; si hay una versión más nueva pregunta «¿Actualizar?», baja los trozos mientras se sigue
jugando, comprueba que el archivo está entero y se lo pasa a Android para instalarlo.

- Se actualizan solas las versiones 8.68.0 y posteriores. Una tablet con una versión anterior necesita
  una instalación a mano, una sola vez.
- La primera vez, Android pide permiso para «instalar aplicaciones desconocidas» desde Isla Control.
- El progreso del juego no se pierde al actualizar.

## English

This repository holds the newest version of the Android game Isla Control, cut into 11 pieces.
**Nothing here needs to be downloaded by hand.** When the game opens with internet it reads
`version.json`; if there is a newer version it asks «¿Actualizar?», downloads the pieces while play goes
on, checks that the file is whole and hands it to Android to install.

- Versions 8.68.0 and later update themselves. A tablet with an older version needs one install by hand.
- The first time, Android asks for permission to «install unknown apps» from Isla Control.
- The game's progress is kept when it updates.

## El archivo entero · the whole file

Los trozos están en la rama `v8.76.0` · the pieces are on the branch `v8.76.0`. Unidos en orden dan el
instalador · joined in order they make the installer:

```
cat IslaControl-v8.76.0.apk.p* > IslaControl-v8.76.0.apk
sha256sum IslaControl-v8.76.0.apk
```

sha256: `9c55c303e39bdec6cd4b81f3a393223604f8326beec457293863389e20e2ad5a`
