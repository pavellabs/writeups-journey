# NIVEL UNO (Bandit 1 → 2)

## Objetivo:
Encontrar la contraseña almacenada en un archivo llamado `-` (guion) ubicado en el directorio *home* y acceder al siguiente nivel

## Comando de conexión:
`ssh bandit1@bandit.labs.overthewire.org -p 2220`

## Pasos realizados:
- me conecté usando el usuario `bandit1` y la contraseña obtenida en el nivel anterior
- listé el contenido del directorio con `ls -la` y encontré un archivo llamado `-`.
- vomo Linux interpreta el guion `-` como entrada estándar o parámetro, especifiqué su ruta exacta usando `cat ./-` para poder leer su contenido
- cerré la sesión SSH con `exit`

## Resultado:
Encontré la contraseña dentro del archivo `-`, la cual permite acceder al usuario `bandit2`

## Contraseña:
PK8fYLZg2hnHSz83plBL1iEPKdD3QToB
