# Webi

Hay un administrador de paquetes más (en realidad más bien un "anti-administrador de paquetes") que quiero presentarte: **Webi**.

Webi permite instalar herramientas de línea de comandos directamente desde la web, sin necesidad de un administrador de paquetes local como **apt** o **brew**. No necesitas instalar Webi; simplemente ejecutas un comando que descarga y ejecuta el script oficial del instalador de la herramienta.

## Ejercicio: Instalar lsd
Vamos a instalar **lsd**, una versión más moderna del comando `ls` con varias características extra.

- Si usas **WSL (Windows Subsystem for Linux)**, sigue las instrucciones para Linux.
- Ve a **Webi** y busca la entrada de **lsd (LSDeluxe)**.  
- Copia y ejecuta el comando de instalación adecuado para tu sistema (Linux/WSL o macOS) en tu terminal.

### Comprobación
- Verifica que `lsd` funciona listando todos los archivos en el directorio `worldbanc/private/transactions`.
- Ejecuta `lsd` con el flag `--tree` en el directorio `worldbanc/private`. Esto mostrará los archivos en una estructura tipo árbol.
- Ejecuta de nuevo con `--tree` y `--classic` en `worldbanc/private/transactions`.  
  La salida esperada completa dentro del bloque debería verse así:

├── file.csv
├── another-file.csv
└── a-folder
└── last-file.csv


### Opcional: Íconos
Para que `lsd` muestre íconos, debes instalar una **nerd font** y actualizar la fuente en la configuración de tu terminal.  
En **WSL**, instala la fuente en Windows, no en WSL, y sigue las instrucciones específicas para configurar Windows Terminal.

## Nota de seguridad
No es recomendable ejecutar scripts directamente desde Internet, ya que podrían ser maliciosos. Sin embargo, si usas **HTTPS** y confías en la fuente (en este caso **webinstall.dev**), el riesgo es mínimo. Para más información, puedes escuchar la sección correspondiente del podcast **Backend Banter** donde el creador explica esto en detalle.
