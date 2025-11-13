# 🧩 Comando `top`

El comando **`top`** es una herramienta muy útil para **monitorear los procesos activos** de tu sistema en tiempo real.  
Permite ver qué programas están consumiendo más **CPU**, **memoria (RAM)** u otros recursos.

Es el equivalente en la terminal a herramientas gráficas como **Administrador de tareas (Windows)** o **Monitor de actividad (macOS)**.

---

## ⚙️ Uso básico

Para ejecutarlo:
```bash
top
```

El comando se ejecutará en un **bucle continuo**, actualizando la información cada pocos segundos.

Por defecto, `top` ordena los procesos por **uso de CPU**, mostrando los más exigentes primero.

---

## 🧠 Atajos útiles

Mientras `top` está en ejecución, puedes interactuar con él usando las siguientes teclas:

- **`M` (mayúscula)** → Ordena los procesos por **uso de memoria (RAM)**  
  *(en macOS puede usarse `o mem <Enter>` para lograr el mismo resultado)*  
- **`q`** → Salir del programa  
- **`P`** → Volver a ordenar por **uso de CPU**  
- **`k`** → Permite terminar un proceso introduciendo su PID  

---

## 🪶 Ejemplo de salida (cabecera)

La primera fila de la salida de `top` muestra las **columnas** o **encabezados** de información del sistema, por ejemplo:

```
PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND
```

Estas columnas indican:
- **PID** → ID del proceso  
- **USER** → Usuario que ejecuta el proceso  
- **PR / NI** → Prioridad y “nice value” del proceso  
- **VIRT / RES / SHR** → Memoria virtual, residente y compartida  
- **S** → Estado del proceso (ej: `R` = corriendo, `S` = durmiendo)  
- **%CPU / %MEM** → Porcentaje de uso de CPU y memoria  
- **TIME+** → Tiempo total de CPU usado  
- **COMMAND** → Nombre del comando o programa  

---

## 🧩 Ejercicio práctico

1. Ejecuta el comando:
   ```bash
   top
   ```
2. Observa los procesos y presiona **M** para ordenarlos por uso de memoria.
3. Copia la **fila de encabezados** (la que contiene los nombres de las columnas).
4. Presiona **q** para salir de `top`.
5. Pega los nombres de las columnas como respuesta.

---

💡 **Consejo:**  
Si no ves todas las columnas, agranda la ventana del terminal o reduce el tamaño de fuente.  
En caso de que tu sistema use un idioma distinto del inglés, puedes forzar la salida en inglés con:

```bash
LANG=C top
```
