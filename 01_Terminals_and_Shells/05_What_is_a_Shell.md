## 🐚 Resumen del Tema: ¿Qué es un Shell?

Si el terminal es el programa que permite emitir comandos basados en texto y muestra su salida, el **Shell** es el programa que **ejecuta** esos comandos.

---

### Función Principal de un Shell

La función principal de un shell es **interpretar los comandos** que el usuario escribe y luego **ejecutarlos**.

### El Shell como un REPL

Los shells se conocen a menudo como **"REPL"**, que significa:

| Letra | Significado | Explicación |
| :--- | :--- | :--- |
| **R** | **Read** (Leer) | Lee los comandos que el usuario escribe. |
| **E** | **Eval** (Evaluar) | Evalúa esos comandos, generalmente ejecutando otros programas en la computadora. |
| **P** | **Print** (Imprimir) | Imprime la salida o el resultado de esos comandos. |
| **L** | **Loop** (Bucle) | Da un nuevo prompt para escribir otro comando y repite el proceso. |

---

### 💻 Tarea Inicial

* Si estás en Windows, utiliza el **shell WSL Ubuntu** para esta y futuras lecciones.S
* Ejecuta el siguiente comando en tu shell:
    ```bash
    expr 123456 + 7890
    ```
* Pega el resultado de ese comando en el cuadro de texto.

#### 💡 Tip: Prompt vs. Output (Salida)

* El **Prompt** es el texto que aparece antes de que escribas el comando (ej: `wagslane@MacBook-Pro ~ %`).
* El **Comando** es lo que escribes (ej: `echo hello`).
* La **Salida (Output)** es el resultado que el shell imprime después de ejecutar el comando (ej: `hello`).