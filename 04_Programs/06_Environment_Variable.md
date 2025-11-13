# Environment Variables

En el shell puedes crear **variables locales** que solo existen en la sesión actual:

name="Lane"  
echo $name  
->Lane

Además, existen las **variables de entorno** (*environment variables*), que están disponibles para **todos los programas y scripts** que ejecutes desde el shell.

Para ver todas las variables de entorno activas:

env

Para crear una nueva variable de entorno(dura hasta que se cierra la terminal):

export NAME="Lane"

Luego puedes usarla igual que una variable local:

echo $NAME  
->Lane

La diferencia es que los **programas y scripts** también pueden acceder a estas variables.  
Por ejemplo, si creas un script llamado `introduce.sh`:

#!/bin/sh  
echo "Hi I'm $NAME"

Lo haces ejecutable y lo ejecutas:

chmod +x ./introduce.sh  
./introduce.sh  
# Hi I'm Lane

También puedes establecer una variable **solo para un comando** (sin exportarla permanentemente):

NAME="Lane" ./introduce.sh
