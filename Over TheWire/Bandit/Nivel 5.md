# NIVEL CINCO (Bandit 5 → 6)

## Objetivo:
Encontrar la contraseña almacenada en un archivo dentro de `inhere` (o sus subdirectorios) que sea legible por humanos, pese 1033 bytes y no sea ejecutable.

## Comando de conexión:
`ssh bandit5@bandit.labs.overthewire.org -p 2220`

## Pasos realizados:
- me conecté usando el usuario `bandit5` y la contraseña obtenida en el nivel anterior
- listé el directorio *home*, entré a `inhere/` y vi 20 subdirectorios (`maybehere00` a `maybehere19`)
- probé `file` y `du` sobre `maybehere*` y con `du -ah` / `find .` comprobé que había archivos ocultos, con guiones y con espacios en cada carpeta
- filtré por tamaño exacto con `find -size 1033c` y `find . -size 1033c`, obteniendo `./maybehere07/.file2`
- entré a `maybehere07/` y revisé por error `./-file2` (que tenía 2488 bytes y no era el objetivo), además de fallar al intentar `cat file2`
- verifiqué con `ls -la` que `.file2` cumplía las condiciones (1033 bytes y sin permiso de ejecución `x`, con `-rw-r-----`)
- mostré el contenido con `cat .file2` para obtener la contraseña de `bandit6`
- cerré la sesión SSH con `exit`

## Resultado:
Encontré la contraseña en `./maybehere07/.file2`, el único archivo que cumplía con las tres propiedades solicitadas, lo cual permite acceder al usuario `bandit6`.

## Contraseña:
pXa26xhMWaC2SvDotA4r9EgZkulOeSBW
