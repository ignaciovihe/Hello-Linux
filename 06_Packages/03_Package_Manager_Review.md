# Package Manager Review

**Apt** y **Brew** no son los únicos administradores de paquetes que existen. Hay muchos más, aunque ambos son de los más populares, especialmente en **Linux** y **macOS**.

## ¿Cómo funciona un administrador de paquetes?
Cuando escribes un comando como:

`apt install neovim`

el administrador de paquetes realiza los siguientes pasos:
1. Comprueba si el paquete ya está instalado.  
2. Si no está instalado, descarga el paquete desde un **repositorio**.  
3. Instala el paquete en tu computadora.  
4. Instala cualquier **dependencia** que el paquete necesite para funcionar.  
5. (Con suerte) agrega el paquete a tu **PATH** si es necesario.  

Los buenos administradores de paquetes llevan un control de los paquetes que tienes instalados y sus versiones, manteniendo tu sistema limpio y organizado. De esta forma, evitan que instales múltiples instancias del mismo paquete o aplicación.

## Ejercicio
Para ver dónde tu administrador de paquetes instaló **Neovim**, usa el comando:

`which nvim`

Esto mostrará la ruta completa donde se encuentra el ejecutable de Neovim en tu sistema.
