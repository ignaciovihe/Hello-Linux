# Help

Por convención, la mayoría de las herramientas CLI incluyen una opción de **ayuda** que muestra información sobre cómo usar la herramienta.  

Formas comunes de acceder al help:

- `--help` → flag de ayuda  
- `-h` → flag de ayuda corta  
- `help` → primer argumento posicional

El output de help suele ser **más fácil de leer** que un manual completo (`man`) y sirve como guía rápida.

---

### Ejemplo práctico

Para ver el menú de ayuda de `curl`:

```bash
curl --help
```

- Esto mostrará todas las opciones y flags disponibles para usar `curl` desde la línea de comandos.
```
