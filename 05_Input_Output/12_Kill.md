# Kill

A veces un programa no responde a **SIGINT** (Ctrl + C), especialmente si está en un estado problemático o es malicioso. En esos casos, la mejor opción es usar otra sesión de terminal para **matar el proceso manualmente**.

## 🔧 Sintaxis

```bash
kill <PID>
```

- **PID**: Process ID, un identificador único de cada proceso en ejecución.  
- Para ver los procesos y sus PIDs:(ps = Process status)

```bash
ps aux
```

- `aux` muestra todos los procesos, incluidos los de otros usuarios, con información detallada.

---

## 🧩 Ejemplo práctico

1. Ejecuta el programa malicioso en modo "force":

```bash
./malicious.sh force
```

2. Intenta detenerlo con **Ctrl + C**. No debería funcionar.  
   - Copia la línea que imprime el programa al intentar matarlo con Ctrl + C.

3. Abre una **segunda terminal** y busca el PID del programa:

```bash
ps aux | grep malicious.sh
```

- Obtendrás probablemente dos resultados:  
  - Uno del programa malicioso  
  - Uno del comando `grep`  
- Asegúrate de usar el PID correcto (primer número de la línea).

4. Mata el proceso:

```bash
kill <PID>
```

- Tras esto, la terminal original volverá al prompt, indicando que el programa fue detenido.

📌 **Tip:**  
Para ver solo la cabecera de la tabla de `ps aux`:

```bash
ps aux | head -n 1
```
(head muestra las primers 10 lineas de un fichero. El flag -n le indica cuantas lineas quieres)