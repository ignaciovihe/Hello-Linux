# Flags

Algunos comandos aceptan **flags**, que son opciones que cambian el comportamiento del comando.

### Ejemplos con `ls`:

- Mostrar listado "largo":

```bash
ls -l
```

- Mostrar todos los archivos, incluyendo ocultos:

```bash
ls -a
```

- Combinar flags:

```bash
ls -al
```

### Convenciones de flags:

- **Flags de un solo carácter**: prefijo con un solo guion (`-a`)  
- **Flags de múltiples caracteres**: prefijo con dos guiones (`--help`)  
- A veces un flag puede usarse con uno o dos guiones (`-h` o `--help`)

### Ejemplo práctico:

Para contar el número de bytes de un archivo con `wc`, primero consulta el manual:

```bash
man wc
```

Luego utiliza la flag adecuada, por ejemplo:

```bash
wc -c worldbanc/public/pr_ideas.txt
```

Esto devuelve el número de bytes contenidos en el archivo.
