# PATH

El **PATH** es una de las variables de entorno más importantes en tu shell.  
Define **una lista de directorios** donde el shell buscará los ejecutables cuando escribas un comando.

Sin el PATH, tendrías que escribir la ruta completa de cada programa que quisieras ejecutar. Por ejemplo, en vez de `ls` tendrías que escribir `/bin/ls`.

---

Para ver tu PATH actual:

echo $PATH

Verás una lista de directorios separados por `:`.  
Por ejemplo:

/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin

Esto significa que cuando escribes un comando, el shell buscará en cada uno de estos directorios hasta encontrar el ejecutable.

---

**Ejemplo:**

Si ejecutas `ls`, el shell buscará `ls` en:

/usr/local/bin  
/usr/bin  
/bin  
/usr/sbin  
/sbin

y ejecutará el primero que encuentre.

---

**Ejercicio práctico:**

Como ejercicio de seguridad, puedes **vaciar temporalmente tu PATH** para forzar que solo se ejecuten programas usando su ruta completa:

export PATH=""

Esto **solo afecta a la sesión actual**. Al abrir una nueva terminal, tu PATH volverá a su valor normal.

Luego, prueba ejecutar comandos como:

ls  
pwd  
echo

Algunos ya no funcionarán, porque dependen de PATH para encontrar el ejecutable.
