# NIVEL SEIS (Bandit 6 → 7)

## Objetivo:
Encontrar la contraseña almacenada en algún lugar del servidor que pertenezca al usuario `bandit7`, al grupo `bandit6` y pese exactamente 33 bytes.

## Comando de conexión:
`ssh bandit6@bandit.labs.overthewire.org -p 2220`

## Pasos realizados:
- me conecté como `bandit6` y revisé mi ubicación con `pwd` para confirmar que estaba en el *home*
- como el reto pedía buscar en todo el servidor, me moví a la raíz con `cd /`
- probé primero `find -size 33c`, pero devolvía demasiados archivos sin relación
- agregué los filtros de dueño y grupo (`find -size 33c -user bandit7 -group bandit6`), aunque seguía habiendo ruido en pantalla por rutas sin permisos
- investigué las redirecciones (`0` entrada, `1` salida estándar y `2` errores) y entendí que `2>/dev/null` limpia los `Permission denied` al buscar desde `/`
- ubiqué el archivo en `/var/lib/dpkg/info/bandit7.password` y entré a esa carpeta con `cd /var/lib/dpkg/info/`
- volví a correr `find -size 33c -user bandit7 -group bandit6` ya dentro del directorio (sin necesitar `2>/dev/null`) para confirmar `./bandit7.password`
- revisé el tipo de archivo con `file bandit7.password` (ASCII text), leí la clave con `cat bandit7.password` y salí con `exit`

## Resultado:
Encontré la contraseña dentro de `/var/lib/dpkg/info/bandit7.password` cumpliendo las tres condiciones solicitadas, lo cual permite acceder al usuario `bandit7`.

## Contraseña:
Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3
