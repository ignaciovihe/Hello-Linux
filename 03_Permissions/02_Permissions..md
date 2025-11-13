## 🔒 Resumen del Tema: Permisos (Permissions)

En sistemas tipo Unix, los permisos controlan qué usuarios pueden interactuar con archivos y directorios y de qué manera. Los permisos se representan visualmente como una cadena de **10 caracteres**.

---

### Estructura de la Cadena de Permisos (`drwxrwxrwx`)

La cadena se divide en cuatro partes:

| Posición | Carácter(es) | Significado | Ejemplos |
| :---: | :---: | :--- | :--- |
| **1** | `-` o `d` | **Tipo de Archivo:** `-` (archivo regular) o `d` (directorio). | `d`rwxrwxrwx |
| **2-10** | `rwx` | **Permisos:** Divididos en 3 grupos de 3 caracteres. | -r**wxrwxrwx** |

### Desglose de Permisos (`rwx`)

Cada conjunto de tres caracteres indica los permisos para **Leer (r)**, **Escribir (w)** y **Ejecutar (x)**:

* **`r`** (Read): Permite ver el contenido del archivo o listar los contenidos del directorio (`ls`).
* **`w`** (Write): Permite modificar o eliminar el archivo, o crear/eliminar archivos dentro del directorio.
* **`x`** (Execute): Permite ejecutar un archivo (si es un programa) o entrar en un directorio (`cd`).
* **`-`:** Indica que el permiso está denegado.

| Conjunto | Entidad | Descripción |
| :---: | :---: | :--- |
| **2-4** | **Owner (Dueño)** | El usuario que creó el archivo (generalmente tú). |
| **5-7** | **Group (Grupo)** | Los usuarios que pertenecen al grupo propietario del archivo. |
| **8-10** | **Others (Otros)** | Cualquier usuario que no sea el Dueño ni pertenezca al Grupo. |

### Ejemplos Comunes

| Permiso | Descripción |
| :--- | :--- |
| `-rwxrwxrwx` | Archivo donde **todos** pueden leer, escribir y ejecutar. |
| `-rwxr-xr-x` | Todos pueden leer y ejecutar, pero **solo el Dueño puede escribir**. |
| `drwxr-xr-x` | Directorio donde todos pueden leer (`ls`) y ejecutar (`cd`), pero solo el Dueño puede crear/modificar contenido. |
| `drwx------` | Directorio donde **solo el Dueño** tiene permisos completos. |