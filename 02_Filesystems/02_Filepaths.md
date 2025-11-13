## 🗺️ Resumen del Tema: Filepaths (Rutas de Archivo)

La salida del comando `pwd` es una **filepath** (ruta de archivo), una cadena que especifica la ubicación de un archivo o directorio en la computadora.

---

### 🌳 Estructura de una Filepath

Una ruta de archivo (ej. `/Users/wagslane`) describe una ubicación jerárquica en el sistema de archivos:

* **El primer slash (`/`):** Representa el **directorio raíz**. Es el nivel superior del árbol del sistema de archivos.
* **Partes Subsiguientes:** Son los nombres de directorios anidados.
    * La ruta `/Users/wagslane` significa: el directorio `wagslane` dentro de `Users`, que está dentro del directorio **raíz** (`/`).

---

### 🕵️ Tarea: Descargar y Navegar el Repositorio `worldbanc`

El objetivo es descargar los archivos de trabajo y aprender a moverse a través de los directorios. Asegúrate de estar en el **shell de Ubuntu (WSL)**.

#### 1. Comandos de Descarga y Configuración

Ejecuta esta secuencia de comandos para descargar y preparar el directorio `worldbanc` de GitHub:

```bash
curl -L [https://github.com/bootdotdev/worldbanc/archive/refs/heads/main.zip](https://github.com/bootdotdev/worldbanc/archive/refs/heads/main.zip) -o worldbanc.zip
unzip worldbanc.zip
rm worldbanc.zip
mv worldbanc-main worldbanc
sudo chown -R $(whoami) worldbanc
sudo chmod -R 755 worldbanc

## 💾 Tarea: Navegación y Verificación del Directorio `worldbanc`

El objetivo es confirmar la descarga del repositorio `worldbanc` y navegar dentro de él usando comandos básicos del shell.

---

### 1. Comandos de Navegación

* **Verificar la Descarga (`ls`):**
    Ejecuta el comando **`ls`** para **listar** el contenido del directorio de trabajo actual. Deberías ver el directorio `worldbanc` listado.
    ```bash
    ls
    ```
* **Moverse al Directorio (`cd`):**
    Utiliza el comando **`cd`** (Change Directory) para entrar al directorio descargado.
    ```bash
    cd worldbanc
    ```
* **Ver el Contenido Interno (`ls`):**
    Una vez dentro de `worldbanc`, ejecuta **`ls`** de nuevo para ver su contenido interno.
    ```bash
    ls
    ```

### 2. Entrega

* Pega la **salida completa** del **último comando `ls`** (el que muestra el contenido *dentro* de `worldbanc`) en el campo de texto.

---

### ⚠️ Notas Importantes

* Si accidentalmente dañas el repositorio `worldbanc`, puedes volver a esta lección y ejecutar los comandos de descarga/configuración nuevamente.
* **Solución de Problemas (Herramientas faltantes):** Si tienes problemas porque `curl` o `unzip` no están instalados en Ubuntu/WSL, puedes instalarlos con:
    ```bash
    sudo apt install unzip
    sudo apt install curl
    ```