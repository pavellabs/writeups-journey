# NIVEL SIETE (Bandit 7 → 8)

## Objetivo:
Encontrar la contraseña almacenada dentro de `data.txt` junto a la palabra `millionth` y acceder al siguiente nivel.

## Comando de conexión:
`ssh bandit7@bandit.labs.overthewire.org -p 2220`

## Pasos realizados:
- me conecté como `bandit7` y listé el directorio con `ls` para ubicar `data.txt`
- intenté revisar el archivo inicialmente con `cat`, pero al tener demasiado texto opté por filtrar coincidencias con `grep`
- comprobé que `grep "millionth" data.txt` devuelve la línea completa donde aparece la palabra, revelando la contraseña de `bandit8`
- cerré la sesión SSH con `exit`

## Resultado:
Encontré la contraseña junto a `millionth` dentro de `data.txt`, lo cual permite acceder al usuario `bandit8`.

## Contraseña:
VR1ljMayciFxbnUokuQmJFw6QC9VKtubc
