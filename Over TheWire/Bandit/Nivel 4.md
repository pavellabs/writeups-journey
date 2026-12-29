# NIVEL CUATRO (Bandit 4 → 5)

## Objetivo:
Encontrar la contraseña almacenada en el único archivo legible por humanos dentro del directorio `inhere` y acceder al siguiente nivel.

## Comando de conexión:
`ssh bandit4@bandit.labs.overthewire.org -p 2220`

## Pasos realizados:
- me conecté usando el usuario `bandit4` y la contraseña obtenida en el nivel anterior
- listé el contenido del directorio *home* con `ls` y entré a `inhere/` con `cd inhere/`
- revisé los archivos con `ls` y `ls -la`, encontrando `-file00` hasta `-file09`
- probé leer archivos individuales usando `./` para evitar que el guion inicial se tratara como parámetro
- intenté automatizar la lectura con `cat ./*`, `./.*` y `cat $(ls -v ./-[f]*)`, pero los caracteres binarios mezclaron la salida y `./.*` devolvió error por no haber coincidencias
- usé `head -n 100 ./*` para inspeccionar todos los archivos en bloque y ubicar el texto limpio
- confirmé el contenido con `cat ./-file07`, donde estaba la contraseña de `bandit5`
- también comprobé dos alternativas más limpias para futuros casos similares: `grep "" ./*` (marca los binarios como coincidencias y muestra el texto de `./-file07`) y `file ./-file*` (identifica cuál es `ASCII text` sin imprimir basura en pantalla)
- cerré la sesión SSH con `exit`

## Resultado:
Encontré la contraseña en el archivo `-file07`, el único con texto legible por humanos, lo cual permite acceder al usuario `bandit5`.

## Contraseña:
6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG
