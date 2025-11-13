## 📖 Resumen del Tema: Comandos `more` y `less`

Los comandos `more` y `less` se utilizan para ver el contenido de un archivo **página por página** (o línea por línea), lo cual es ideal para archivos grandes.

---

### La Regla `less` is `more`

* **`less`:** Es la herramienta **preferida**. Hace todo lo que hace `more` pero con **más funcionalidades** (de ahí el dicho "less is more" — *menos es más*).
* **`more`:** Se utiliza solo si `less` no está instalado en el sistema.

### Modo Interactivo de `less`

Cuando ejecutas `less`, este toma el control de tu ventana de terminal y te pone en un **modo interactivo** (pierdes el prompt del shell).

| Tecla/Comando | Función |
| :--- | :--- |
| **`Enter`** | Desplazarse hacia abajo línea por línea. |
| **`Espacio`** | Desplazarse hacia abajo página por página. |
| **`b`** | Desplazarse hacia arriba (back) una página. |
| **`q`** | **Salir** del programa y volver al prompt del shell. |

* **Opción `-N`:** Muestra el contenido del archivo con **números de línea**.
    ```bash
    less -N archivo.csv
    ```

---

### 🕵️ Tarea: Navegar con `less`

1.  **Ejecutar `less` (básico):** Ejecuta `less 2023.csv` (asumiendo que estás en el directorio de transacciones). Practica desplazarte con `Enter` y sal con `q`.
    ```bash
    less 2023.csv
    ```
2.  **Ejecutar `less` con Líneas:** Re-ejecuta el comando, esta vez con la opción `-N` para ver los números de línea:
    ```bash
    less -N 2023.csv
    ```
3.  **Localizar Evidencia:** Utiliza el desplazamiento (`Espacio`, `b`, etc.) para encontrar la **línea 153**.

* **Entrega:** Copia y pega el **contenido de la línea 153** en el campo de texto.