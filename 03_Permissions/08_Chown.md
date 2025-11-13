## 🧑‍💼 Resumen del Tema: Comando `chown` (Change Owner)

El comando **`chown`** ("change owner") se utiliza para **cambiar el propietario (dueño)** de un archivo o directorio.

---

### Requisito `sudo`

* **`chown` requiere privilegios de root** (superusuario) para ejecutarse, ya que solo el dueño actual o el root pueden cambiar la propiedad de un archivo.
* Por lo tanto, casi siempre se antepone la palabra clave **`sudo`** al usar `chown`.

### Sintaxis y Opciones

El formato básico para cambiar la propiedad es:

```bash
sudo chown [opciones] nuevo_dueño archivo_o_directorio

### Opciones y Conceptos Clave

- **-R (Recursive):** Se utiliza para aplicar el cambio de propiedad o permisos al directorio especificado y a todo su contenido (archivos y subdirectorios).

- **root:** Es el usuario superusuario del sistema, con todos los privilegios sobre archivos y configuraciones.

### 🕵️ Tarea: Cambiar el Dueño a root

La tarea busca restringir el acceso a la información sensible cambiando la propiedad del directorio `contacts` al usuario `root`.

1. **Navegación:** Cambia al directorio `worldbanc/private`:
```bash
cd worldbanc/private

2. **Cambiar Propiedad** Ejecuta el comando para cambiar el dueño del directorio `contacts` y de todo su contenido al usuario `root`:

```bash
sudo chown -R root:root contacts

### Verificación y Entrega
Ejecuta `ls -l` para ver la lista de archivos en formato largo.  
Pega solo la línea de salida que representa el directorio `contacts`. La columna del dueño (owner) debe mostrar `root`.
