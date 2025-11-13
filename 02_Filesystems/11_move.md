## ➡️ Resumen del Tema: Comando `mv` (Move/Mover)

El comando **`mv`** se utiliza para trasladar un archivo o directorio de una ubicación a otra. Tiene un doble uso: **mover** un archivo o **renombrarlo**.

---

### Funciones de `mv`

1.  **Renombrar un Archivo:** Si el destino tiene un nombre diferente al origen, el archivo se renombra.
    ```bash
    mv nombre_antiguo.txt nuevo_nombre.txt
    ```

2.  **Mover a Otra Ubicación:** Si el destino es un directorio existente, el archivo se mueve dentro de ese directorio.

    * **Mover y Renombrar:**
        ```bash
        mv archivo.txt directorio_destino/nuevo_nombre.txt
        ```
    * **Mover Manteniendo el Nombre:** Se puede omitir el nombre del archivo en el destino si solo se proporciona la ruta del directorio.
        ```bash
        mv archivo.txt directorio_destino/
        ```
    * **Mover al Directorio Padre:** Usa el alias `..`.
        ```bash
        mv archivo.txt ../
        ```

> **Nota Importante:** Ni la ruta de origen ni la de destino pueden ser el directorio de trabajo actual. Se deben usar rutas (relativas o absolutas) válidas desde la ubicación actual.

---

### 🕵️ Tarea: Reubicar Evidencia

El objetivo es mover el archivo `tbills.txt` (que estaba fuera de lugar) al directorio `investments` recién creado.

1.  **Determinar la Ubicación (PWD):** Usa `pwd` para saber dónde te encuentras y así construir las rutas de origen y destino. *(Asumiendo que estás en `worldbanc/public/products`)*.

2.  **Mover el Archivo:** Mueve `tbills.txt` desde el subdirectorio `credit_cards` al subdirectorio `investments`:
    ```bash
    mv credit_cards/tbills.txt investments/
    ```

3.  **Verificación y Entrega:**
    * Usa `ls` para verificar que el archivo ya no está en `credit_cards` y que está presente en `investments`.
    * **Lista el contenido del destino** (`investments`) y pega la salida en el campo de texto:
        ```bash
        ls investments
        ```