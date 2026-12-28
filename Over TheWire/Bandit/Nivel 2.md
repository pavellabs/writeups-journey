# NIVEL DOS (Bandit 2 → 3)

## Objetivo:
Encontrar la contraseña almacenada en un archivo llamado `--spaces in this filename--` ubicado en el directorio *home* y acceder al siguiente nivel

## Comando de conexión:
`ssh bandit2@bandit.labs.overthewire.org -p 2220`

## Pasos realizados:
- me conecté usando el usuario `bandit2` y la contraseña obtenida en el nivel anterior
- listé el contenido del directorio con `ls -la` y encontré el archivo `--spaces in this filename--`.
- como el nombre contiene **espacios** y empieza con **guiones (`--`)**, aprendí que:
  - las comillas (`"..."`) encierran todo el nombre para que Linux no separe las palabras como argumentos distintos
  - anteponer `./` evita que el sistema interprete los guiones iniciales como una opción o parámetro
- mostré el contenido del archivo con `cat "./--spaces in this filename--"` (también funciona `cat -- "--spaces in this filename--"`)
- cerré la sesión SSH con `exit`

## Resultado:
Encontré la contraseña dentro del archivo `--spaces in this filename--`, la cual permite acceder al usuario `bandit3`

## Contraseña:
7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME
