## 🔐 Resumen del Tema: Comando `chmod` (Cambio de Permisos)

El comando **`chmod`** ("change mode") se utiliza para **modificar los permisos** de archivos y directorios en sistemas Unix-like.

---

### Ver Permisos (`ls -l`)

Para ver los permisos actuales de los archivos en formato largo (`drwxrwxrwx`), usa la opción **`-l`** con el comando `ls`.

```bash
ls -l worldbanc/private

# Sintaxis del Cambio de Permisos

`chmod` permite establecer permisos usando la notación simbólica:

| Símbolo | Grupo                     | Permisos | Función                                    |
|---------|---------------------------|----------|-------------------------------------------|
| u       | User (Dueño)              | rwx      | Lectura, Escritura, Ejecución            |
| g       | Group                     | =        | Establecer permisos a nada               |
| o       | Others (Otros)            | =        | Establecer permisos a nada               |
| -R      | Recursivo                 |          | Aplicar el cambio a subdirectorios y archivos |


# Comando de Tarea (Ejemplo)

```bash
chmod -R u=rwx,g=,o= private


(Establece acceso total al dueño y niega el acceso a todos los demás, recursivamente).

🕵️ Tarea: Restringir Acceso al Directorio `private`  
La tarea busca asegurar el directorio `private` y su contenido, limitando el acceso total solo al dueño.

### Verificación Inicial
Usa `ls -l` para ver el estado actual del directorio.

### Cambiar Permisos
Ejecuta el comando para restringir el acceso:

```bash
chmod -R u=rwx,g=,o= private

### Verificación Final y Entrega
Vuelve a ejecutar `ls -l` y pega solo la cadena de permisos de 10 caracteres del directorio `private` actualizado.

**Cadena de Permisos Esperada:** `drwx------`
