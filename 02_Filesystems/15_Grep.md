## 🔍 Resumen del Tema: Comando `grep`

El comando **`grep`** es una herramienta esencial en la línea de comandos que permite **buscar texto** dentro del contenido de uno o varios archivos. Aunque tiene una gran capacidad, su uso básico se centra en la coincidencia de cadenas.

---

### Uso Básico de `grep`

El comando busca una **cadena de texto** específica y, por defecto, imprime cada **línea completa** que contenga esa cadena.

* **Sintaxis:**
    ```bash
    grep "cadena_a_buscar" archivo.txt
    ```
* **Comportamiento por Defecto:** La búsqueda es **sensible a mayúsculas y minúsculas** (case-sensitive). Buscar "hello" no coincidirá con "Hello".

> **💡 Consejo:** Usa la tecla **Tab** para autocompletar nombres de archivos y directorios en el terminal, lo que acelera enormemente la escritura.

---

### 🕵️ Tarea: Auditoría de Logs

Como auditor de seguridad, debes examinar los archivos de registro (logs) de la aplicación para encontrar cualquier evidencia de actividad crítica.

1.  **Comando de Búsqueda:**
    * Usa el comando `grep` para buscar la cadena **"CRITICAL"** (en mayúsculas) en el archivo de logs.

    *(Asumiendo que estás en el directorio `worldbanc` o en su directorio padre)*
    ```bash
    grep "CRITICAL" private/logs/2024-01-10.log
    ```

2.  **Entrega:**
    * Pega la **salida completa** de tu comando `grep` (las líneas que contienen "CRITICAL") en el campo de texto.