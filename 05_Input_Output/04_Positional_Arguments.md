# Positional Arguments

En programación, las funciones pueden recibir **argumentos**. Por ejemplo, en Python:

```python
def print_player(xp, level):
    print("Player has", xp, "xp and is level", level)

print_player(100, 2)
# Player has 100 xp and is level 2
```

De manera similar, en el **shell**, los comandos pueden recibir argumentos:

- `cd <directorio>` → cambia al directorio especificado:

```bash
cd /home/wagslane
```

- `mv <origen> <destino>` → mueve un archivo de un lugar a otro:

```bash
mv file.txt dest/file.txt
```

Los argumentos son **posicionales**, es decir, el orden importa:  
- Primer argumento: origen  
- Segundo argumento: destino

---

### Ejemplo práctico

1. Ver el contenido del archivo sospechoso:

```bash
cat worldbanc/public/key.txt
```

2. Moverlo a la carpeta privada **manteniendo el mismo nombre**:

```bash
mv worldbanc/public/key.txt worldbanc/private/
```

3. Listar el contenido del directorio privado:

```bash
ls worldbanc/private
```

- Ahora el archivo `key.txt` está seguro en la carpeta privada.
