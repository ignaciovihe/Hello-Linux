# Interrupt

A veces un programa puede quedarse colgado o no responder como esperas. Algunas razones comunes son:

- Error tipográfico en el comando.  
- El programa intenta conectarse a internet y no hay conexión.  
- Está procesando demasiados datos y no quieres esperar.  
- Hay un bug que provoca que el programa se quede colgado.  

En estos casos, puedes **detener el programa presionando `Ctrl + C`**.  
Esto envía una señal **SIGINT** al programa, indicándole que se detenga inmediatamente.

## 🧩 Ejemplo práctico

En el directorio `worldbanc/private/bin/` hay un programa llamado `malicious.sh`.

- Ejecuta el programa:

```bash
./worldbanc/private/bin/malicious.sh
```

- El programa seguirá ejecutándose indefinidamente si no lo detienes.  
- Usa `Ctrl + C` para enviar la señal SIGINT y detenerlo.  
- Observa la última línea de salida del programa y cópiala como respuesta al ejercicio.
