# NIVEL OCHO (Bandit 8 → 9)

## Objetivo:
Encontrar la contraseña almacenada dentro de `data.txt`, sabiendo que es la única línea que aparece una sola vez en todo el archivo.

## Comando de conexión:
`ssh bandit8@bandit.labs.overthewire.org -p 2220`

## Pasos realizados:
- me conecté como `bandit8` y listé el directorio con `ls` para ubicar `data.txt`
- recordé la sintaxis base de comandos (comando, opciones/parámetros y archivo objetivo) y el uso de tuberías (`|`) para encadenar la salida de un comando hacia la entrada del siguiente
- probé `sort data.txt` para agrupar líneas iguales, pero al no bastar para aislar la única repetida encadené `uniq -c` para contar frecuencias
- filtré el conteo exacto con `sort data.txt | uniq -c | grep -w "1"`, donde `-w` evita coincidencias dentro de otras cadenas y revela la contraseña de `bandit9`
- comprobé también la variante más directa con `sort data.txt | uniq -u` para mostrar únicamente líneas sin duplicados
- cerré la sesión SSH con `exit`

## Resultado:
Encontré la única línea sin duplicados dentro de `data.txt`, lo cual permite acceder al usuario `bandit9`.

## Contraseña:
EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl
