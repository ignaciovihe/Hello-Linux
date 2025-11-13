## 💻 Resumen del Tema: Instalación de Windows Subsystem for Linux (WSL 2)

Este paso es **solo para usuarios de Windows**. Los usuarios de macOS o Linux pueden omitirlo, ya que sus sistemas son lo suficientemente parecidos a Unix para el curso.

---

### ¿Por qué WSL 2?

El `Command Prompt` integrado de Windows se considera inadecuado para el desarrollo. WSL 2 (Windows Subsystem for Linux) permite a los usuarios de Windows mantener su escritorio habitual **mientras acceden a una línea de comandos, sistema operativo y sistema de archivos de Linux** para el trabajo de programación.

* **Gran Avance:** WSL 2 ofrece un sistema operativo Linux completo sin necesidad de un arranque dual.
* **Producto Oficial:** Es un producto de Microsoft que no dañará la instalación base de Windows.
* **Versión:** Usaremos la versión más reciente, **WSL 2**.
* **Separación de Archivos:** El sistema de archivos de WSL 2 está **completamente separado** del de Windows. Se recomienda usar el sistema de archivos de Linux para todo el código.

---

### 🛠️ Tarea: Instalar WSL 2 y Ubuntu

Asegúrate de estar en **Windows 10 o 11**.

#### 1. Ejecutar Windows Update
* Abrir la configuración de "Windows Update Settings".
* Hacer clic en **"Buscar actualizaciones"** e instalarlas. Reiniciar si es necesario.

#### 2. Instalar WSL (usando Command Prompt)
* Abrir el **"Command Prompt"** como **Administrador** (clic derecho -> Ejecutar como administrador).
* Escribir el comando:
    ```bash
    wsl --install
    ```
* **Reiniciar** la computadora.
* **Confirmar** la instalación (opcional):
    ```bash
    wsl -l -v
    ```

#### 3. Configurar la Distribución Ubuntu
* Ejecutar en el Command Prompt:
    ```bash
    wsl --install Ubuntu
    ```
* Una vez que se inicie la ventana de Ubuntu, el sistema pedirá un **nombre de usuario** y una **contraseña** (que no se verá al escribirla). Es fundamental recordar estas credenciales de usuario de Linux.
* **Verificar** la instalación escribiendo en el *shell de Ubuntu*:
    ```bash
    echo "Hello world"
    ```

---

### 🚨 Solución de Problemas (Troubleshooting)

* **Error: A required feature is not installed?**
    * Habilitar **Hyper-V (Virtualization)**. Asegúrate de que tanto las "Hyper-V Management Tools" como la "Hyper-V Platform" estén activadas en las características de Windows.
    * Podría ser necesario habilitar la virtualización en la **BIOS** del sistema.
* **Recursos:** Se proporciona un enlace a la guía oficial de instalación de WSL.