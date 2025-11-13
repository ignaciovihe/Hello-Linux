# Standard Input

**Standard Input (stdin)** es el flujo de datos por defecto desde el cual los programas leen su entrada. Todos los programas reciben información desde stdin a menos que se indique lo contrario.

## 📘 Concepto

En **Python**, se puede leer desde stdin usando la función `input`:

```python
# La ejecución se detiene hasta que el usuario escriba algo y presione Enter
name = input("What is your name? ")

print("Hello,", name)
# Hello, Lane!
```

En la **shell**, muchos programas leen de stdin de forma similar, esperando la entrada del usuario o de otro comando.

## 🧩 Ejemplo práctico

Al ejecutar el script `worldbanc/private/bin/worldbanc.sh`, notarás que usa **stdin** para pedir tu nombre y correo electrónico.

El ejercicio consiste en abrir el archivo `worldbanc.sh` y encontrar **qué comando se usa para leer desde stdin**. (El comando `read`) 
Copia solo el **nombre del comando** en el campo de respuesta.

📂 **Nota:** stdin es un flujo de entrada que puede redirigirse desde archivos o pipes si se desea.
