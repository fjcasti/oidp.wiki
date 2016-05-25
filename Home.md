¡Bienvenido al wiki del OIDP!

OIDP, Otro indicador de proxy, es un indicador para configurar la conexión a internet a través de un proxy.

Requiere de Python instalado, ya que está desarrollado con él.

Está probado en Ubuntu 14.04.

Lee y guarda la información de conexión del proxy en 'dconf'. La activación de la conexión a través del proxy se hace de 3 formas diferentes:

en la propia configuración de dconf
escribiendo las variables de ambiente en .bashrc
y opcionalmente, escribiendo la configuración en /etc/apt/apt.conf , para lo cual requiere permisos elevados, así que solicitará la contraseña de usuario para usar 'sudo'

Al desactivar la conexión por el proxy, verifica si necesita modificar /etc/apt/apt.conf si es necesario solicitará contraseña, en caso contrario modificará la conexión transparentemente.


