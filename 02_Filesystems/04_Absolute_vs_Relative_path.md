## ➡️ Resumen del Tema: Rutas Absolutas vs. Relativas

Las rutas de archivo (filepaths) se utilizan para describir la ubicación de un archivo o directorio. Existen dos tipos principales, que dependen del punto de referencia.

---

### 1. Rutas Relativas

* **Definición:** Son rutas que se definen **tomando en cuenta el directorio actual** donde te encuentras.
* **Características:**
    * Son más **fáciles de leer y escribir** cuando estás seguro de tu ubicación.
    * Varían según el directorio de trabajo (PWD).
* **Ejemplo (Estructura: `vehicles/cars/fords/mustang.txt`):**
    * Si estás en `/vehicles`, la ruta relativa es: `cars/fords/mustang.txt`.
    * Si estás en `/vehicles/cars`, la ruta relativa es: `fords/mustang.txt`.

---

### 2. Rutas Absolutas

* **Definición:** Son rutas que comienzan siempre en la **raíz del sistema de archivos**.
* **Características:**
    * Son **más explícitas** y siempre apuntan a la misma ubicación, independientemente de tu directorio actual.
    * Son útiles cuando no estás seguro de tu ubicación o al dar instrucciones generales.
* **Sintaxis (Sistemas Unix/Linux):** Comienzan con una barra diagonal **`/`** (que representa el directorio raíz).
* **Ejemplo:** Si el directorio `vehicles` está en la raíz, la ruta absoluta es: `/vehicles/cars/fords/mustang.txt`.

---

### ❓ Pregunta de Evaluación

**¿Cuál es una ruta relativa?**
* `/usr/bin/ls` (Absoluta: empieza con `/`)
* `/home/ryan` (Absoluta: empieza con `/`)
* `/bin/ls` (Absoluta: empieza con `/`)
* **`home/ryan` (Relativa: no empieza con `/`)**

**Respuesta Correcta:** `home/ryan`

### ❓ Pregunta de Evaluación

**¿Cuál de las siguientes rutas siempre apunta al mismo archivo, sin importar el directorio de trabajo actual?**

* `ryan/passwords/secret.txt` (Relativa)
* `ryan` (Relativa)
* `bin/ls` (Relativa)
* **`/usr/bin/ls` (Absoluta)**

**Respuesta Correcta:** **`/usr/bin/ls`**

**Explicación:** Una ruta **absoluta** comienza con el símbolo de la raíz (`/`). Esto significa que la ruta completa está definida desde el punto más alto del sistema de archivos, asegurando que siempre se resuelva a la misma ubicación, independientemente de dónde se ejecute el comando. Las rutas que no comienzan con `/` son relativas y cambian según el directorio actual.

**Explicación:** Una ruta **absoluta** siempre comienza con el indicador de la raíz (`/` en sistemas Unix-like), mientras que una ruta **relativa** comienza con el nombre de un subdirectorio o archivo, lo que significa que la ruta se resuelve a partir del directorio actual.