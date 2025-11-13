# Using Neovim

No es un curso de Neovim completo, pero aprenderás lo básico para **abrir un archivo, editar y salir**.

Abre el archivo `worldbanc/public/company_info.md` con Neovim pasando la ruta como argumento:

nvim worldbanc/public/company_info.md

Al abrir verás que inicialmente estás en **modo normal** (no puedes teclear texto directamente).

Pasos para editar y salir:

1. Muévete con las flechas hasta la **última línea** (o hasta la línea que contiene la contraseña).
2. Entra en **modo inserción** pulsando la tecla `i` (verás `-- INSERT --` en la parte inferior).
3. Borra **solo la contraseña** y sustitúyela por `REDACTED` (todo en mayúsculas, sin comillas).
4. Vuelve a **modo normal** con `Esc`.
5. Guarda los cambios con `:w` y Enter.
6. Sal de Neovim con `:q` y Enter.

Comandos alternativos útiles:
- `:wq` → guardar y salir en un solo paso.
- `:q!` → salir sin guardar (forzar).

Verifica el contenido modificado con:

cat worldbanc/public/company_info.md

Copia el contenido mostrado por `cat` y envíalo como respuesta.
