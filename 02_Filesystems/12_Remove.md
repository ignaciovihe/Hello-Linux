## 🗑️ Resumen del Tema: Comando `rm` (Remove/Eliminar)

El comando **`rm`** se utiliza para eliminar archivos y directorios. Debe usarse con precaución, ya que los archivos eliminados no suelen ir a la papelera de reciclaje y su recuperación puede ser difícil.

---

### Funciones de `rm`

1.  **Eliminar un Archivo:**
    ```bash
    rm nombre_archivo.txt
    ```

2.  **Eliminar un Directorio (Vacío):** `rm` puede eliminar directorios siempre y cuando estén vacíos.

3.  **Eliminar un Directorio (Recursivamente):** Para eliminar un directorio y **todo** su contenido (archivos y subdirectorios), se utiliza la bandera `-r` (recursivo).
    ```bash
    rm -r nombre_directorio
    ```
    > **Advertencia:** El uso de `rm -r` es un comando destructivo y debe ser ejecutado con mucha cautela.

---

### 🕵️ Tarea: Remediar una Brecha de Seguridad

Has descubierto un grave riesgo de seguridad (contraseñas almacenadas en texto plano) y debes eliminar la carpeta infractora.

1.  **Navegación:**
    * Cambia al directorio `worldbanc/private`:
        ```bash
        cd worldbanc/private
        ```
    * Opcional: Verifica el problema de seguridad:
        ```bash
        cat passwords/passwords.txt
        ```

2.  **Eliminar el Directorio Problemático:**
    * Elimina el directorio `passwords` y **todo su contenido** (incluyendo `passwords.txt`) usando la opción recursiva (`-r`):
        ```bash
        rm -r passwords
        ```

3.  **Verificación y Entrega:**
    * Usa `ls` para listar el contenido del directorio `private` y verificar que la carpeta `passwords` ya no existe.
    * Pega la **salida completa** del comando `ls` en el campo de texto.