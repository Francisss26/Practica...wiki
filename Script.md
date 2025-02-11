`#!/bin/bash`

 `Verifica si el script se ejecuta con privilegios de superusuario`

`if [[ $EUID -ne 0 ]]; then`
    `echo "Este script debe ejecutarse como root." >&2`
    `exit 1`
`fi`

 `Crear un archivo script.sh y otorgarle permisos de ejecución`

`touch script.sh`
`chmod +x script.sh`

` Función para agregar un usuario`

`agregar_usuario() {`
    `read -p "Ingrese el nombre del nuevo usuario: " usuario`
   ` if id "$usuario" &>/dev/null; then`
        `echo "El usuario '$usuario' ya existe." >&2`
       ` exit 1`
    `fi`
    `read -p "Ingrese el grupo para el usuario: " grupo`
   ` read -p "Ingrese la terminal asignada (ej. /bin/bash): " terminal`
    `groupadd "$grupo" 2>/dev/null`
    `useradd -m -g "$grupo" -s "$terminal" "$usuario"`
    `passwd "$usuario"`
   ` echo "Usuario '$usuario' creado con éxito."`
`}`

` Función para eliminar un usuario`

`remover_usuario() {`
    `read -p "Ingrese el nombre del usuario a eliminar: " usuario`
    `if ! id "$usuario" &>/dev/null; then`
        `echo "El usuario '$usuario' no existe." >&2`
        `exit 1`
   ` fi`
   ` userdel -r "$usuario"`
   ` echo "Usuario '$usuario' eliminado con éxito."`
`}`

` Función para modificar un usuario`

`modificar_usuario() {`
    `read -p "Ingrese el nombre del usuario a modificar: " usuario`
   ` if ! id "$usuario" &>/dev/null; then`
        `echo "El usuario '$usuario' no existe." >&2`
        `exit 1`
   ` fi`
    `read -p "Nuevo grupo: " grupo`
    `read -p "Nueva terminal: " terminal`
    `usermod -g "$grupo" -s "$terminal" "$usuario"`
   ` echo "Usuario '$usuario' modificado con éxito."`
`}`

 `Menú de opciones`

`echo "Seleccione una opción:"`
`echo "1) Agregar usuario"`
`echo "2) Remover usuario"`
`echo "3) Modificar usuario"`
`read -p "Opción: " opcion`

`case $opcion in`
   ` 1) agregar_usuario ;;`
    `2) remover_usuario ;;`
   ` 3) modificar_usuario ;;`
    `*) echo "Opción no válida." ;;`
`esac`