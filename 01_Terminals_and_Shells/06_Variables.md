## 💲 Resumen del Tema: Variables

Este tema introduce las variables en shells como **Bash** (común en WSL/Ubuntu) y **Zsh** (común en macOS). A pesar de sus diferencias, para los propósitos del curso, funcionan de manera similar.

* **Shells como Lenguajes de Programación:** Bash y Zsh son shells y, a la vez, potentes lenguajes de programación que admiten variables, funciones y bucles. Sin embargo, están optimizados para **ejecutar otros programas** y **escribir scripts pequeños**.

---

### Crear y Usar una Variable

#### 1. Creación (Asignación)

* **Sintaxis:** El valor se asigna **sin espacios** alrededor del operador `=`.
* **Ejemplo:**
    ```bash
    name="Lane"
    ```

#### 2. Uso (Referencia)

* **Sintaxis:** Para utilizar el valor de una variable, se debe prefijar el nombre con el símbolo **`$`**.
* **Ejemplo (Comando real: `echo $name`):**
    ```bash
    $ echo $name
    Lane
    ```
* **Nota:** Si se usa la variable sin el `$`, el shell simplemente imprimiría el nombre (`name`) en lugar de su valor (`Lane`).

#### 3. Interpolación en una Cadena

* Las variables se pueden incrustar (interpolar) fácilmente dentro de comandos `echo`.
* **Ejemplo:**
    ```bash
    $ echo Hello $name
    Hello Lane
    ```

---

### 🕵️ Tarea: Asignación Forense de Variables

Asumes el rol de un desarrollador forense contratado por la ficticia "WorldBanc" para investigar una brecha de seguridad.

1. **Establecer las siguientes variables:**
    ```bash
    bankname="WorldBanc"
    founded="1969"
    ceo="Jeff Gates"
    ```

2. **Escribir y ejecutar un comando `echo`** que utilice estas variables para imprimir exactamente el siguiente texto:
    ```
    WorldBanc was founded in 1969 by Jeff Gates
    ```

* **Entrega:** Pegar **todo el comando** que generó la salida correcta.