## 📄 Resumen del Tema: Files (Archivos) y el Comando `cat`

Los **archivos** son, en esencia, **bloques de datos binarios** (`1s` y `0s`). Estos bytes pueden representar cualquier tipo de información, como texto, imágenes, o videos.

---

### El Comando `cat`

El comando `cat` (abreviatura de "**concatenate**" o concatenar) se utiliza para ver el contenido de los archivos y/o unir el contenido de múltiples archivos y mostrarlo en el terminal.

* **Ver un solo archivo:** Imprime el contenido del archivo en el terminal.
    ```bash
    cat nombre_archivo.txt
    ```
* **Concatenar (Ver Múltiples Archivos):** Une y muestra el contenido de varios archivos en un solo *stream*.
    ```bash
    cat archivo1.txt archivo2.txt
    ```

---

### 💻 Tarea: Usar `cat` para Revisar Evidencia

La tarea consiste en navegar hasta el archivo de evidencia y usar `cat` para ver su contenido.

1.  **Navegación:**
    * Asegúrate de estar en el directorio `worldbanc`:
        ```bash
        cd worldbanc
        ```
    * Confirma que el subdirectorio `public` está visible (`ls`).
    * Entra al subdirectorio:
        ```bash
        cd public
        ```

2.  **Ver Contenido:**
    * Utiliza el comando `cat` para ver el contenido del archivo `pr_ideas.txt`:
        ```bash
        cat pr_ideas.txt
        ```

* **Entrega:** Pega el **contenido completo** del archivo `pr_ideas.txt` obtenido del terminal en el campo de texto.