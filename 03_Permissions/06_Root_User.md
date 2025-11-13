## 👑 Resumen del Tema: Root User (Superusuario)

El usuario **"root"** es el **superusuario** en sistemas tipo Unix (Linux/macOS). Tiene acceso sin restricciones a todo el sistema y puede realizar cualquier acción.

---

### El Comando `sudo`

* El comando **`sudo`** ("superuser do") permite ejecutar un comando **como el usuario root** (o con permisos elevados), lo que resulta conveniente para tareas administrativas rápidas.
* **Peligro:** El uso de `sudo` es peligroso si no se entiende la función del comando. Ejecutar comandos destructivos, como `rm -rf /` (eliminar recursiva y forzadamente todos los archivos del sistema desde la raíz), puede causar un daño irreparable al sistema.

### ¿Debo Usar `sudo`?

Sí, pero **con extrema precaución**. Solo debe usarse cuando comprendas exactamente lo que hará el comando, ya que otorga un poder total y potencialmente destructivo.

---

### ❓ Pregunta de Evaluación

**¿Cuál es un superusuario?**
* **root**
* chucknorris
* administrator
* admin

**Respuesta Correcta:** **root**

**Explicación:** El término técnico y universal en sistemas Unix-like para el usuario que tiene el control y los permisos máximos sobre todo el sistema operativo es **root**.