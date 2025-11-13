# PATH Config

En la lección anterior, cambiaste tu variable PATH **solo para la sesión actual**.  
Al reiniciar el shell, volverá a su valor por defecto y no podrás usar `worldbanc.sh` desde cualquier ubicación.

Para que el cambio sea **permanente**, debes agregar el mismo comando `export` al **archivo de configuración de tu shell** (`.bashrc` o `.zshrc`).

---

**Pasos para configurar PATH permanentemente:**

1. Edita tu archivo de configuración:

```bash
nano ~/.bashrc
# o
nano ~/.zshrc
```

2. Al final del archivo, añade la línea:

```bash
export PATH="$PATH:/ruta/absoluta/a/worldbanc/private/bin"
```

3. Guarda los cambios: `Ctrl+O`, Enter  
4. Sal del editor: `Ctrl+X`  

5. Reinicia tu terminal o recarga la configuración:

```bash
source ~/.bashrc
# o
source ~/.zshrc
```

6. Ahora puedes ejecutar `worldbanc.sh` desde cualquier ubicación, por ejemplo desde tu home:

```bash
cd ~
worldbanc.sh
```

- Si funciona, tu PATH se ha configurado permanentemente.
