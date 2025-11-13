# Change Your PATH

A veces instalas un programa en tu máquina y, al intentar ejecutarlo desde el terminal, recibes un error como:

$ my-new-program  
-bash: my-new-program: command not found

La causa más común es que el programa se instaló en un directorio que **no está en tu PATH**.  
Cuando instales programas desde la terminal, presta atención a los mensajes que indican dónde se ha instalado el ejecutable.

---

**Agregar un nuevo directorio a tu PATH**

1. Ve al directorio que quieres añadir, por ejemplo:

cd worldbanc/private/bin

2. Obtén la ruta absoluta:

pwd  
# o  
realpath .

3. Para añadir ese directorio a tu PATH **sin eliminar los existentes**:

export PATH="$PATH:/ruta/absoluta/a/worldbanc/private/bin"

- `$PATH` referencia los directorios ya existentes en el PATH.  
- `:` separa los directorios antiguos del nuevo.

4. Para comprobarlo, muévete fuera del directorio:

cd ~

5. Ahora puedes ejecutar cualquier script dentro de `worldbanc/private/bin` desde cualquier ubicación:

worldbanc.sh

- Sigue las indicaciones del script; debería funcionar porque la ruta ahora está en tu PATH.
