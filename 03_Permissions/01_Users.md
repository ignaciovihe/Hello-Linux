## 🧑‍💻 Resumen del Tema: Usuarios y Comando `sudo`

Los sistemas tipo Unix (como Linux/macOS) están diseñados para soportar **múltiples usuarios**, cada uno con su propio directorio *Home*, archivos y permisos.

---

### El Comando `sudo`

El comando **`sudo`** (abreviatura de "**superuser do**") permite ejecutar un comando como el **"superusuario"** (o usuario *root*).

* **Propósito:** Es necesario para realizar tareas administrativas o modificar archivos y directorios fuera del directorio personal, que requieren permisos elevados.
* **Requisito:** Al usar `sudo`, el sistema te pedirá la **contraseña** del usuario que tiene privilegios de superusuario (generalmente tu propia contraseña en una máquina personal o en WSL/Ubuntu).
* **Peligro:** `sudo` otorga acceso sin restricciones. Se debe usar con precaución, ya que comandos incorrectos pueden dañar el sistema operativo.

### ❓ Determinar Usuario (`whoami`)

El comando **`whoami`** se utiliza para imprimir el nombre del usuario bajo el que se está ejecutando el shell actual.

---

### 💻 Tarea: Comparar Usuarios

La tarea consiste en usar `whoami` para verificar primero tu usuario normal y luego tu identidad como superusuario.

1.  **Verificar Usuario Normal:**
    ```bash
    whoami
    ```

2.  **Verificar Superusuario:**
    * Ejecuta `whoami` usando `sudo` para correrlo con permisos de *root*.
    * Introduce tu contraseña de usuario Linux cuando se te solicite.
    ```bash
    sudo whoami
    ```

* **Entrega:** Copia y pega la **salida** de la ejecución del comando `sudo whoami` en el campo de texto.