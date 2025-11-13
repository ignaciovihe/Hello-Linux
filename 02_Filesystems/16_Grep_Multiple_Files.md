## 🔍 Resumen del Tema: `grep` en Múltiples Archivos

El comando `grep` puede buscar una cadena de texto en varios archivos a la vez, e incluso buscar recursivamente en directorios completos.

---

### Búsqueda en Múltiples Archivos

Simplemente se listan todos los archivos de destino después de la cadena de búsqueda.

* **Sintaxis:**
    ```bash
    grep "cadena" archivo1.txt archivo2.txt
    ```

### Búsqueda Recursiva (`-r`)

Para buscar en un directorio completo, incluyendo todos los subdirectorios, se utiliza la bandera **`-r`** (recursive).

* **Sintaxis:** Se usa la bandera `-r` y se especifica el directorio.
    ```bash
    grep -r "cadena" .
    ```
* **Alias `.`:** El punto (`.`) es un alias que se refiere al **directorio actual**.

---

### 🕵️ Tarea: Búsqueda Recursiva en Logs

La tarea consiste en buscar la cadena "CRITICAL" en todos los archivos de registro dentro del directorio `logs` de forma recursiva.

1.  **Comando de Búsqueda:**
    * Ejecuta el comando `grep` con la opción `-r` sobre el directorio de logs.

    *(Asumiendo que estás en el directorio `worldbanc` o en un nivel superior)*
    ```bash
    grep -r "CRITICAL" private/logs
    ```

2.  **Entrega:**
    * Pega la **salida completa** de tu comando `grep -r` (todas las líneas que contienen "CRITICAL" junto con los nombres de archivo) en el campo de texto.