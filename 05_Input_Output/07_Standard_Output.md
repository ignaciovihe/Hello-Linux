# 🧠 Lección: Standard Output (Salida Estándar)

## 📘 Concepto
Has estado utilizando la **salida estándar (stdout)** desde el principio del curso.  
Es el **destino por defecto donde los programas envían su salida**, normalmente la **pantalla de tu terminal**.  
Puedes imaginarlo como un flujo de texto que un comando o programa “imprime”.

En **Python**:
print("Hello world")
# Hello world

En la **shell**:
echo "Hello world"
# Hello world

Cada vez que ejecutas un comando como `ls`, `cat` o `echo`, estás usando **stdout**:  
la terminal simplemente muestra lo que esos programas envían a la salida estándar.

---

## ⚙️ Ejercicio
Tu tarea:
1. Usa el comando `grep` para imprimir todas las líneas del archivo  
   `worldbanc/private/transactions/2020.csv` que contengan la palabra **Marshal**.  
2. Asegúrate de que tu salida **muestre solo las líneas coincidentes**, **sin números de línea**.

Ejemplo:
grep "Marshal" worldbanc/private/transactions/2020.csv

⚠️ **Consejo:**  
- No uses la opción `-n`, ya que agrega números de línea.  
- La salida debe coincidir exactamente con las líneas del archivo que contienen “Marshal”.

---

## 🧩 Lo que aprendiste
- `stdout` es el **flujo de salida por defecto** de los comandos.  
- La terminal muestra todo lo que se envía a `stdout`.  
- Comandos como `echo`, `cat` y `grep` escriben su salida en este flujo.  
- Más adelante aprenderás cómo **redirigir** esta salida hacia archivos u otros comandos.

