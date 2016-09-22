En esta sección se comenta brevemente una solución preliminar para la arquitectura de la aplicación general. También se desglosarán los posibles módulos y se propondrán alternativas.

Se ha optado por una arquitectura Cliente/Servidor para la aplicación general. El cliente se comunicará con ella a través del protocolo HTTP desde un navegador web. El servidor será de propósito específico para la aplicación. Se realizará un Framework específico para el rol. Este módulo recibirá las peticiones y se comunicará con módulos más específicos, dependientes del sistema de juego. También se influirá un módulo que realice las conexiones a la base de datos.

TODO: subir diagrama y desglosar cada módulo.