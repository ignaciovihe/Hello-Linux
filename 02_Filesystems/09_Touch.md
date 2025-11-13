## ✍️ Resumen del Tema: Comando `touch`

El comando **`touch`** se utiliza principalmente para dos propósitos:

1.  **Actualizar Marcas de Tiempo:** Modifica las marcas de tiempo de acceso y modificación de un archivo existente a la hora actual.
2.  **Crear Archivos Vacíos:** Si el archivo especificado **no existe**, `touch` lo **creará** como un archivo vacío. Este es su uso más común.

### Sintaxis

* **Crear un solo archivo:**
    ```bash
    touch nombre_archivo.txt
    ```
* **Crear múltiples archivos a la vez:**
    ```bash
    touch archivo1.txt archivo2.txt
    ```

### 💻 Tarea: Crear un Archivo de Evidencia

Como desarrollador forense, debes crear un archivo faltante para que el banco empiece a rastrear la información de tarjetas de crédito.

1.  **Navegación:**
    * Cambia al directorio requerido:
        ```bash
        cd worldbanc/public/products/credit_cards
        ```

2.  **Crear Archivo:**
    * Usa `touch` para crear el archivo faltante:
        ```bash
        touch credithistory.txt
        ```

3.  **Verificación y Entrega:**
    * Usa `ls` para confirmar que el nuevo archivo ha sido creado.
    * Pega la **salida completa** del comando `ls` (mostrando todos los archivos en el directorio `credit_cards`) en el campo de texto.