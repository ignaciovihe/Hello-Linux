# Shell Configuration

Bash y Zsh tienen archivos de configuración que se ejecutan automáticamente al iniciar una sesión de shell.  
Se utilizan para configurar el entorno de tu shell: **aliases**, **funciones** y **variables de entorno**.

Estos archivos se encuentran en tu **directorio home (~)** y son **ocultos** por defecto.  
Para ver todos los archivos, incluidos los ocultos, puedes usar:

ls -a ~

**Archivos típicos según el shell:**

- **Bash:** `.bashrc`  
- **Zsh:** `.zshrc` (editar o crear si no existe)

**Para editar y probar tu archivo de configuración:**

nano ~/.bashrc

Añadir al final:
echo "Hello from the shell!"

**Guardar cambios:** Ctrl+O, Enter  
**Salir del editor:** Ctrl+X  

Luego, abre una nueva terminal para comprobar que funciona el mensaje.  
Recuerda eliminar la línea después de probar para no ver el mensaje cada vez que abras el shell.

