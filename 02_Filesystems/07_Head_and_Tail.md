## 📏 Resumen del Tema: Comandos `head` y `tail`

Cuando se trabaja con archivos grandes, no siempre es necesario o deseable mostrar el contenido completo. Los comandos `head` y `tail` permiten ver solo el inicio o el final de un archivo.

---

### El Comando `head`

El comando **`head`** imprime las **primeras $n$ líneas** de un archivo.

* **Sintaxis:** Se usa la opción `-n` seguida del número de líneas deseado.
    ```bash
    head -n 10 archivo.txt
    ```
* **Comportamiento por defecto:** Si no se especifica el número (`-n`), imprime las primeras **10 líneas**.

### El Comando `tail`

El comando **`tail`** imprime las **últimas $n$ líneas** de un archivo.

* **Sintaxis:** Se usa la opción `-n` seguida del número de líneas deseado.
    ```bash
    tail -n 10 archivo.txt
    ```
* **Comportamiento por defecto:** Si no se especifica el número (`-n`), imprime las últimas **10 líneas**.

---

### 🕵️ Tarea: Inspeccionar Transacciones

La tarea requiere navegar a un directorio específico y usar `head` y `tail` para examinar el archivo de transacciones sin cargarlo completamente.

1.  **Navegación:**
    * Navega al directorio de transacciones:
        ```bash
        cd worldbanc/private/transactions/
        ```
    * *(Recuerda que puedes usar la notación de directorio padre `..` para moverte hacia atrás: `cd ../..`)*

2.  **Obtener las Primeras Líneas:**
    * Utiliza `head` para imprimir las **primeras 6 líneas** del archivo (`header` + 5 transacciones):
        ```bash
        head -n 6 2023.csv
        ```
3.  **Obtener las Últimas Líneas:**
    * Utiliza `tail` para imprimir las **últimas 5 líneas** del archivo:
        ```bash
        tail -n 5 2023.csv
        ```

* **Entrega:** Envía la **combinación** de las 6 primeras líneas y las 5 últimas líneas (un total de **11 líneas**) en el campo de texto.