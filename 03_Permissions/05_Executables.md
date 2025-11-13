## ⚙️ Resumen del Tema: Archivos Ejecutables

Los **archivos ejecutables** son archivos cuyo contenido es un programa que puedes ejecutar. Los scripts de shell (`.sh`) son un tipo común de ejecutable.

---

### Rutas de Ejecución

* Para ejecutar un archivo en el directorio actual, siempre se debe usar el prefijo **`./`** (que representa la ruta relativa al directorio actual):
    ```bash
    ./programa.sh
    ```
    Este prefijo es crucial para que el shell sepa que se trata de un archivo y no de un comando instalado del sistema (`ls`, `mkdir`, etc.).

### Permisos de Ejecución (`chmod`)

El comando `chmod` te permite controlar el permiso de ejecución (`x`) de un archivo:

* **Quitar Permiso (`-x`):** Remueve el permiso de ejecución (ej. `chmod -x script.sh`). Esto provoca el error `permission denied` si intentas ejecutarlo.
* **Agregar Permiso (`u+x` o `+x`):**
    * `chmod u+x archivo.sh`: Agrega el permiso de ejecución **solo para el dueño** (`u`).
    * `chmod +x archivo.sh`: Agrega el permiso de ejecución para dueño, grupo y otros (uso común).

---

### 🕵️ Tarea: Ejecutar el Script `genids.sh`

1.  **Navegación:** Entra en el directorio `worldbanc/private/bin`.
2.  **Quitar y Probar:**
    ```bash
    chmod -x genids.sh  # Quitar ejecución
    ./genids.sh        # Generará "permission denied"
    ```
3.  **Restablecer y Ejecutar:**
    ```bash
    chmod u+x genids.sh # Restablecer ejecución para el dueño
    ./genids.sh         # Ejecutar el script
    ```
4.  **Entrega:** Pega la **salida del script** en el campo de texto.