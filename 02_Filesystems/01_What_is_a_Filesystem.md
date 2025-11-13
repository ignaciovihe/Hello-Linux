## 📁 Resumen del Tema: ¿Qué es un Filesystem (Sistema de Archivos)?

Todos los datos almacenados en una computadora están organizados en una estructura tipo árbol conocida como **Filesystem (Sistema de Archivos)**, compuesta por archivos y directorios.

---

### Componentes del Filesystem

* **Directorios (o carpetas):** Simplemente son contenedores que almacenan archivos y otros directorios.
* **Archivos:** Son un volcado de datos binarios (1s y 0s). Los bytes pueden representar cualquier cosa: texto, imágenes, videos, etc.

### Estructura del Filesystem

El árbol del sistema de archivos comienza con un único directorio llamado el **directorio raíz**. Este contiene todos los demás archivos y directorios de forma jerárquica.

### Directorio de Trabajo

Cuando abres tu terminal, te encuentras en un **directorio de trabajo** (o directorio actual). Comúnmente, este suele ser tu **directorio "home"** (o directorio personal).

---

### 🕵️ Tarea: Determinar la Ubicación

Has iniciado sesión de forma remota en la máquina de un empleado en WorldBanc. Tu primer paso es determinar tu ubicación actual en el sistema de archivos.

* **Comando:** Ejecuta el comando "print working directory" (imprimir directorio de trabajo):
    ```bash
    pwd
    ```
* **Entrega:** Pega la **salida completa** del comando en el campo de texto y envíala.

> **Importante:** Asegúrate de ejecutar este comando en tu shell Linux (como WSL/Ubuntu), ya que la salida de Windows no será válida para el curso.