## ⬆️ Resumen del Tema: Parent Directories (Directorios Padre)

El comando `cd` (change directory) te permite moverte *dentro* de un directorio. Para **salir** del directorio actual y subir un nivel en el árbol del sistema de archivos, se utiliza un alias especial.

---

### Moverse al Directorio Padre

* **Alias Especial:** Los dos puntos, **`..`**, es un alias que siempre se refiere al **directorio padre** (el contenedor del directorio actual).
* **Comando para Salir:**
    ```bash
    cd ..
    ```
    Este comando te mueve un nivel *arriba* en la jerarquía del sistema de archivos.

### 💻 Tarea

1.  **Moverse hacia Arriba:** Asegúrate de estar dentro del directorio `worldbanc` y ejecuta el comando para salir:
    ```bash
    cd ..
    ```

2.  **Listar Contenido de un Argumento:** Ejecuta el comando `ls` (list) y, en lugar de listar el directorio actual, pásale el nombre del directorio `worldbanc` como **argumento** para listar su contenido desde tu nueva ubicación (el directorio padre):
    ```bash
    ls worldbanc
    ```

* **Entrega:** Pega la salida completa del comando `ls worldbanc` en el campo de texto.