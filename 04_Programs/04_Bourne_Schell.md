# Lección: Bourne Shell

## Concepto
Existen varios shells que puedes encontrar en Linux o macOS:

- **sh**: El Bourne shell. Es el shell original de Unix y cumple con POSIX. Muy básico, sin muchas funcionalidades adicionales.
- **bash**: El Bourne Again shell. El shell más popular en Linux. Se basa en `sh` pero añade muchas características adicionales.
- **zsh**: El Z shell. Popular en macOS. Similar a `bash`, es compatible con `sh` y añade muchas funcionalidades extras.

Tanto `bash` como `zsh` son compatibles con scripts `.sh` y ofrecen características adicionales que hacen la experiencia de usuario más cómoda.  
Para los propósitos de este curso, las diferencias entre `bash` y `zsh` no son significativas: todo funcionará en ambos shells.

## Ejemplos

```bash
# Ejecutar un script .sh en cualquier shell compatible
./script.sh

# Comprobar qué shell estás usando
echo $SHELL
