blueproximity
=============
Versión en Bash de blueproximity

Muchos de los códigos provienen de Internet. Lo único que hice fue copiar, pegar y limpiar algunas cosas.

- Copiado de Steven en http://gentoo-wiki.com/Talk:TIP_Bluetooth_Proximity_Monitor
- Modificado por Jamie Paton 
- Modificado por Michele Marcucci http://www.michelem.org
- Modificado por Mone http://www.simonefabiano.com
- Modificado por ikko http://1kko.com https://github.com/1kko/blueproximity

Una vez que hayas ejecutado el script,
la configuración predeterminada se guarda en "<tu directorio home>/.blueproximity/blueproximity.conf"


Requisitos
----
- hcitool
- rfcomm
- l2ping


Configuración
----
Enciende tu dispositivo bluetooth y ponlo en modo de emparejamiento.

Ejecuta blueproximity en la terminal:
 ./blueproximity

Escaneará los dispositivos bluetooth cercanos y mostrará la dirección MAC.
Cuando el script lo solicite, ingresa la dirección MAC bluetooth de tu teléfono en el formato 00:12:34:56:78:9A
 Please Enter your Device's Bluetooth MAC Address: 00:12:34:56:78:9A

Se generará un archivo de configuración en <tu directorio home>/.blueproximity/blueproximity.conf

 your config is stored to <your homedir>/.blueproximity/blueproximity.conf

 Para revisar la configuración, escribe:

   cat <your homedir>/.blueproximity/blueproximity.conf


Ahora puedes ejecutarlo de nuevo para ver si funciona, o
puedes editar el archivo de configuración y el script mismo a tu gusto.


Instalación
----
Puedes hacer que el script se ejecute al iniciar sesión.
Si estás usando Ubuntu:
Ve a Configuración del Sistema > Aplicaciones al Inicio > Añadir 

Solución de Problemas
----
En Ubuntu 12.04 tuve que ejecutar rfcomm en modo root, por lo que cambié el modo de privilegios de rfcomm al ejecutarlo.

sudo chmod 6755 /usr/bin/rfcomm
