## 🛡️ Resumen del Tema: Uso del Comando `sudo`

El comando **`sudo`** ("superuser do") es necesario para ejecutar comandos que requieren **privilegios de root** (superusuario), especialmente cuando se trabaja con archivos o directorios que no te pertenecen o que están protegidos.

---

### Requisito Clave

Si un archivo o directorio es propiedad del usuario **`root`** (como se vio con `chown`) y sus permisos están restringidos (como `drwx------`), **un usuario normal no puede modificarlo ni eliminarlo**.

* **Intento Fallido:** Si un usuario normal intenta eliminar un directorio propiedad de `root`, recibirá un error de **"permission denied"** (permiso denegado).
    ```bash
    rm -r directorio_de_root  # Fallará
    ```

* **Solución:** Para realizar la acción (como la eliminación), se debe invocar el comando con `sudo`.

### 🕵️ Tarea: Eliminar Directorio con `sudo`

La tarea demuestra la necesidad de `sudo` para eliminar archivos propiedad de `root`. Se asume que el directorio `contacts` tiene permisos `drwx------` y es propiedad de `root`.

1.  **Navegación:** Asegúrate de estar en el directorio `worldbanc/private`.
2.  **Intento Fallido:** Intenta eliminar el directorio sin `sudo` (debe fallar):
    ```bash
    rm -r contacts
    ```
3.  **Ejecución con `sudo`:** Usa `sudo` para obtener los privilegios necesarios y eliminar el directorio **recursivamente** (`-r`):
    ```bash
    sudo rm -r contacts
    ```
4.  **Verificación y Entrega:**
    * Ejecuta `ls` para confirmar que el directorio `contacts` ha sido eliminado del directorio `private`.
    * Pega la **salida del comando `ls`** (el contenido restante del directorio `private`) en el campo de texto.