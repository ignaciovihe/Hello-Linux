## 📂 Resumen del Tema: Directorios y Comando `mkdir`

Un **directorio** (o "carpeta" en otros sistemas) es simplemente una ubicación en un sistema de archivos que sirve como contenedor para **archivos** y **otros directorios**.

---

### El Comando `mkdir`

El comando **`mkdir`** (make directory) se utiliza para **crear un nuevo directorio** dentro del directorio de trabajo actual.

* **Sintaxis:**
    ```bash
    mkdir nombre_del_directorio
    ```

### 🕵️ Tarea: Organizar el Sistema de Archivos

Como parte de la investigación forense, debes crear un nuevo directorio para reubicar un archivo que está fuera de lugar.

1.  **Navegación Inicial:**
    * Asegúrate de estar en el directorio `worldbanc/public/products/credit_cards`.
    * Confirma la existencia del archivo `tbills.txt` con `ls`.

2.  **Moverse al Directorio Padre:**
    * Vuelve al directorio `products` (el directorio padre de `credit_cards`):
        ```bash
        cd ..
        ```

3.  **Crear Directorio:**
    * Usa `mkdir` para crear el nuevo directorio `investments`:
        ```bash
        mkdir investments
        ```

4.  **Verificación y Entrega:**
    * Usa `ls` para listar el contenido del directorio `products` y confirmar que `investments` fue creado.
    * Pega la **salida completa** del comando `ls` (mostrando los directorios `credit_cards` e `investments`) en el campo de texto.