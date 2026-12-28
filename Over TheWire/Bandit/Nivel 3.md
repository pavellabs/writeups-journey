# NIVEL TRES (Bandit 3 → 4)

## Objetivo:
Encontrar la contraseña almacenada en un archivo oculto dentro del directorio `inhere` y acceder al siguiente nivel.

## Comando de conexión:
`ssh bandit3@bandit.labs.overthewire.org -p 2220`

## Pasos realizados:
- me conecté usando el usuario `bandit3` y la contraseña obtenida en el nivel anterior
- listé el contenido del directorio *home* con `ls` y encontré el directorio `inhere`
- entré al directorio con `cd inhere/`
- al ejecutar `ls` no apareció nada porque el archivo está oculto
- usé `ls -la` (y `ls -a`) para mostrar archivos ocultos, encontrando `...Hiding-From-You`
- intenté leerlo inicialmente como `Hiding-From-You`, pero falló porque los tres puntos (`...`) forman parte literal del nombre del archivo (a diferencia de `.` y `..`, que sí son referencias a la carpeta actual y a la carpeta padre)
- mostré el contenido del archivo correctamente con `cat ...Hiding-From-You`
- cerré la sesión SSH con `exit`

## Resultado:
Encontré la contraseña dentro del archivo oculto `...Hiding-From-You`, la cual permite acceder al usuario `bandit4`.

## Contraseña:
xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq
