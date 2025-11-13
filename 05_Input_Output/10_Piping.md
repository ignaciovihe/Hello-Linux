# Piping

**Piping** es una característica fundamental de la shell que permite **tomar la salida de un programa (stdout) y enviarla como entrada (stdin) a otro programa**. Esto permite construir flujos de procesamiento muy potentes y automatizados.

## 🔁 Concepto

El operador de pipe es `|` (barra vertical).  
Toma la **salida estándar del comando de la izquierda** y la pasa como **entrada estándar al comando de la derecha**.

Ejemplo:

```bash
echo "Have you heard the tragedy of Darth Plagueis the Wise?" | wc -w
# 10
```

- `echo` envía el texto a stdout.  
- El operador `|` redirige esa salida como entrada a `wc`.  
- `wc -w` cuenta las palabras en la entrada que recibe.  

Esto funciona porque `wc` (como muchos comandos de shell) puede leer desde stdin si no se le pasa un archivo.

---

## 🧩 Ejemplo práctico

Queremos contar cuántas transacciones involucran a "Bob":

```bash
grep -R "Bob" worldbanc/private/transactions --exclude-dir="backups" | wc -l
```

- `grep -R "Bob"` busca recursivamente la palabra "Bob" en todos los archivos.  
- `--exclude-dir="backups"` evita que busque en el directorio de backups.  
- `| wc -l` cuenta el número de líneas que contienen la palabra "Bob".

📂 **Nota:**  
El operador `|` permite encadenar múltiples comandos, haciendo que la salida de uno se convierta en la entrada del siguiente sin crear archivos intermedios.
