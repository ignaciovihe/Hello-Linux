# Exit Codes

Los **exit codes** (también llamados "return codes" o "status codes") indican si un programa se ejecutó correctamente o no.

- `0` → éxito  
- Cualquier otro número → error (habitualmente `1` como código de error genérico)

Los programas que llaman a otros programas usan estos códigos para saber si la ejecución fue exitosa. Por ejemplo, un servidor puede reiniciar automáticamente un proceso si este retorna un código de error distinto de 0.

---

### Cómo ver el exit code en la shell

Después de ejecutar un comando, puedes ver su código de salida usando `$?`:

```bash
ls ~
echo $?
# 0
```

```bash
ls /does/not/exist
echo $?
# distinto de 0 (depende del sistema)
```

---

### Ejemplo práctico con warn.sh

Si ejecutas `private/bin/warn.sh` sin configurar las variables de entorno requeridas:

```bash
./private/bin/warn.sh
echo $?
```

- Esto mostrará un **código de error no cero**.

---

### Tips

- Para eliminar una variable de entorno:

```bash
unset ENV_VAR_NAME
```

- O establecerla como vacía:

```bash
export ENV_VAR_NAME=""
```
