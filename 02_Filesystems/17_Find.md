## 🔎 Resumen del Tema: Comando `find`

El comando **`find`** es una herramienta esencial para localizar archivos y directorios por su **nombre** o **patrón de nombre**, en lugar de su contenido (como lo hace `grep`).

---

### Sintaxis y Uso

El comando requiere especificar el **directorio de inicio** para la búsqueda y el **criterio** a buscar.

* **Buscar un Archivo por Nombre Exacto:**
    ```bash
    find directorio_inicio -name nombre_exacto.txt
    ```

* **Búsqueda por Patrón (`-name` con `*`):** Se utiliza el carácter **`*`** (comodín o wildcard) que coincide con cualquier secuencia de caracteres.
    * **Ejemplo (Buscar todos los `.txt`):**
        ```bash
        find directorio_inicio -name "*.txt"
        ```
    * **Ejemplo (Buscar archivos que *contengan* una palabra):**
        ```bash
        find directorio_inicio -name "*palabra*"
        ```

---

### 🕵️ Tarea: Localizar Archivos "Joint"

La tarea consiste en buscar archivos que contengan la palabra "joint" en su nombre dentro de un directorio específico para investigar actividad fraudulenta.

1.  **Navegación:**
    * Asegúrate de estar en el directorio `worldbanc`:
        ```bash
        cd worldbanc
        ```

2.  **Comando de Búsqueda:**
    * Usa el comando `find` para buscar archivos que contengan la palabra "joint" dentro del directorio `public/products`.

    ```bash
    find public/products -name "*joint*"
    ```

3.  **Entrega:**
    * Pega la **salida completa** de tu comando `find` (la lista de archivos coincidentes) en el campo de texto.