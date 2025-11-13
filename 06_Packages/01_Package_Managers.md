# 📦 Gestores de Paquetes (Package Managers)

Un **gestor de paquetes** es una herramienta que permite **instalar, actualizar y eliminar software** en tu sistema de manera sencilla.  
Como desarrollador, los usarás con frecuencia para obtener las herramientas necesarias para tu trabajo.

---

## ⚙️ ¿Qué hace un gestor de paquetes?

Un gestor de paquetes se encarga de:
- 📥 Descargar software desde fuentes oficiales  
- 🧩 Instalar y configurar programas  
- 🔄 Actualizar versiones existentes  
- 🧹 Eliminar software cuando ya no se necesita  
- 🔗 Gestionar dependencias automáticamente  

Gracias a esto, no necesitas descargar ni compilar manualmente el código fuente de cada programa.

---

## 🐧 APT (Ubuntu)

**APT (Advanced Package Tool)** es el gestor de paquetes por defecto en **Ubuntu** y **Debian**.

📌 Para comprobar si está instalado:
```bash
apt --version
```

Antes de instalar cualquier programa, es recomendable **actualizar los índices de paquetes**:
```bash
sudo apt update
```

Luego puedes instalar cualquier paquete, por ejemplo **Neovim**:
```bash
sudo apt install neovim
```

---

## 🍎 Homebrew (macOS)

macOS no tiene un gestor de paquetes oficial, pero **Homebrew** es el más popular y ampliamente utilizado.

📦 Para instalar Homebrew:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Una vez instalado, puedes usarlo para instalar programas como Neovim:
```bash
brew install neovim
```

---

## 🧠 Otros métodos

Si APT o Homebrew no funcionan en tu sistema, existen otros métodos alternativos de instalación (por ejemplo, mediante descargas directas o gestores específicos del lenguaje como `pip`, `npm`, o `cargo`).

---

## 🧪 Verificar la instalación

Después de instalar Neovim, verifica que esté correctamente instalado ejecutando:
```bash
nvim --version
```

Esto mostrará información como:
```
NVIM v0.9.5
Build type: Release
LuaJIT 2.1.0-beta3
...
```

Copia **toda la salida completa** y pégala como respuesta para confirmar que la instalación se realizó correctamente.

---

💡 **Resumen**
| Sistema Operativo | Gestor de Paquetes | Comando de instalación |
|--------------------|-------------------|-------------------------|
| Ubuntu / WSL       | APT               | `sudo apt install neovim` |
| macOS              | Homebrew          | `brew install neovim` |

Con esto ya sabes cómo usar los gestores de paquetes más comunes para instalar herramientas en tu entorno Unix.
