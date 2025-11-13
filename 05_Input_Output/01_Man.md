# Man

El comando `man` (abreviatura de manual) muestra la documentación oficial de programas y comandos del sistema.  
Es útil para consultar el uso, opciones y banderas de cualquier comando Unix/Linux. Aunque los manuales pueden parecer intimidantes, con el tiempo se vuelven una referencia imprescindible.

Para abrir el manual de un comando:

man <comando>

Por ejemplo, para ver el manual de `man`:

man man

Dentro del manual puedes buscar texto usando `/texto` y presionando Enter.  
Para ir al siguiente resultado, presiona `n`.  
Para ir al resultado anterior, presiona `N`.  
Para avanzar una página, presiona `Espacio`.
Para retoceder una página, presiona `b`.  
Para salir, presiona `q`.

Ejemplo: para buscar la bandera `-r` del comando `ls`:

man ls
/ -r
n o N según quieras navegar entre resultados

Ejemplo práctico: abrir el manual de `grep`:

man grep

- Usa Espacio para pasar de página.  
- Lee las primeras secciones para entender su función principal.  
- Sal con `q`.

Resumen de comandos útiles:

- `man <cmd>` : Muestra el manual del comando  
- `/texto` : Busca texto dentro del manual  
- `n / N` : Navegar entre resultados  
- `q` : Salir del manual  
- `Espacio` : Avanzar en el manual
