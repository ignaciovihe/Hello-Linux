# 🧠 Unix Philosophy

La **Filosofía Unix** es un conjunto de principios simples que han guiado el desarrollo de los sistemas tipo Unix durante décadas. Puede resumirse en tres ideas fundamentales:

---

## ⚙️ 1. Escribe programas que hagan una sola cosa y la hagan bien

Cada programa debe tener un propósito claro y definido.  
Ejemplos clásicos:

- `ls` → lista archivos y directorios  
- `grep` → busca texto  
- `less` → muestra texto de forma paginada  

Estos comandos son pequeños, eficientes y se centran en una única tarea.

---

## 🔗 2. Escribe programas que trabajen juntos

La verdadera potencia de Unix proviene de la **composición**.  
Cada programa puede conectarse con otro usando **pipes (|)** para crear flujos de trabajo más complejos.

Ejemplo:

```bash
grep "hello" some_file.txt | less
```

Aquí, `grep` busca una palabra dentro de un archivo y su salida se envía a `less` para visualizarla de forma interactiva.

---

## 🧾 3. Escribe programas que manejen flujos de texto

El **texto** es la interfaz universal entre programas.  
Un “flujo de texto” es simplemente una secuencia de caracteres que puede leerse o escribirse secuencialmente.

Por eso, las herramientas Unix funcionan tan bien juntas:  
todas leen y escriben texto, lo que las hace **compatibles, extensibles y poderosas**.

---

💡 **Conclusión:**  
La línea de comandos es una interfaz textual, y su poder radica precisamente en eso.  
Los desarrolladores Unix comprendieron que **el texto es el lenguaje universal de los programas**, y esa idea ha permitido crear sistemas que, aunque minimalistas, son increíblemente versátiles y duraderos.
