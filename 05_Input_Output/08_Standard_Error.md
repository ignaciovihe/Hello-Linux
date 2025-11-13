# Standard Error

**Standard Error (stderr)** es un flujo de datos similar a **Standard Output (stdout)**, pero se utiliza para mostrar mensajes de error. Ambos se imprimen en la terminal por defecto, aunque pueden redirigirse a distintos destinos.

## 🔁 Redirección de flujos

En la terminal se pueden redirigir los flujos usando los operadores `>` y `2>`:

- `>` redirige **stdout**  
- `2>` redirige **stderr**

### 📘 Redirigir stdout a un archivo

```bash
echo "Hello world" > hello.txt
cat hello.txt
# Hello world
```

### 📕 Redirigir stderr a un archivo

```bash
cat doesnotexist.txt 2> error.txt
cat error.txt
# cat: doesnotexist.txt: No such file or directory
```

En este caso, el mensaje de error se guarda en `error.txt` porque el archivo `doesnotexist.txt` no existe.

## 🧩 Ejemplo práctico

El script `process_transactions.sh` (ubicado en `worldbanc/private/bin`) acepta una ruta a un archivo CSV como argumento y:

- Envía las transacciones modernas (año ≥ 2000) a **stdout**  
- Envía las transacciones antiguas (año < 2000) a **stderr**

```bash
./worldbanc/private/bin/process_transactions.sh worldbanc/private/transactions/2020.csv 2> /tmp/worldbanc.log
```

Para ver las transacciones antiguas redirigidas:

```bash
cat /tmp/worldbanc.log
```

📂 **Nota:** El directorio `/tmp` existe por defecto en todos los sistemas tipo Unix y se usa para guardar archivos temporales que el sistema elimina automáticamente.
