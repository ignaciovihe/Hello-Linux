## 📝 Resumen del Tema: Comando `cp` (Copy/Copiar)

El comando **`cp`** se utiliza para copiar archivos o directorios de una ubicación de origen a una ubicación de destino.

---

### Funciones de `cp`

1.  **Copiar un Archivo:** Se copia el archivo de origen (`source`) al destino (`destination`).
    ```bash
    cp archivo_origen.txt directorio_destino/
    ```

2.  **Copiar y Renombrar:** Se puede renombrar el archivo en el proceso de copia especificando un nuevo nombre en el destino.
    ```bash
    cp archivo_origen.txt directorio_destino/nuevo_nombre.txt
    ```

3.  **Copiar Directorios (Recursivamente):** Para copiar un directorio y **todo** su contenido (archivos y subdirectorios), se utiliza la bandera **`-R`** (recursivo).
    ```bash
    cp -R directorio_origen/ directorio_destino/
    ```

---

### 🕵️ Tarea: Realizar un Respaldo (Backup)

La tarea consiste en encontrar un archivo de transacciones faltante y copiarlo al directorio de respaldo para asegurar que todas las transacciones tengan una copia de seguridad.

1.  **Navegación:**
    * Asegúrate de estar en el directorio `worldbanc/private/transactions/`.

2.  **Identificar Faltante:**
    * Usa `ls` para ver los archivos de transacciones.
    * Usa `ls backups` para ver qué archivos hay en el respaldo y notar cuál falta. *(El archivo faltante es `2024.csv`)*.

3.  **Copiar el Archivo Faltante:**
    * Copia el archivo `2024.csv` del directorio actual (`transactions`) al subdirectorio `backups`.
    ```bash
    cp 2024.csv backups/
    ```

4.  **Verificación y Entrega:**
    * Lista el contenido del directorio `backups` para confirmar que el archivo fue copiado:
        ```bash
        ls backups
        ```
* **Entrega:** Pega la **salida completa** de `ls backups` (la lista de archivos en el respaldo) en el campo de texto, **sin incluir el comando `ls backups`**.