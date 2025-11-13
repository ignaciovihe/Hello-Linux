## 📜 Resumen del Tema: History (Historial)

Cuando se trabaja en un entorno REPL (Shell), es muy útil poder ver los comandos escritos anteriormente. Esto facilita su reutilización (re-ejecución) o su copia para incluirlos en un script.

* **Comando:** Para imprimir el historial de comandos tecleados en el shell, se utiliza el comando `history`.
    ```bash
    history
    ```

---

### 💻 Tarea: Variables y Historial

Para esta tarea, se te pide registrar y luego mostrar las últimas interacciones con el shell:

1.  **Establecer 2 variables:**
    ```bash
    department="engineering"
    team="ops"
    ```

2.  **Usar `echo`** para imprimir el siguiente mensaje, utilizando las variables `$department` y `$team`:
    ```
    I work in engineering on ops
    ```

3.  **Ejecutar el comando `history`** y pegar su **salida completa** en el campo de texto, incluyendo los comandos de asignación de variables y el comando `echo`.

> **⚠️ Consejo de Seguridad:** Antes de ejecutar los comandos, asegúrate de que tu historial no contenga datos sensibles (como contraseñas o claves API). Considera usar una nueva sesión de shell para proteger tu privacidad.