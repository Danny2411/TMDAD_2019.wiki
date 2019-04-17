El principal requisito es el funcionamiento del sistema en un entorno distribuido, donde las máquinas dependen de una conexión de red con latencias o posibles fallos. Ante esta problemática, se exige el funcionamiento del sistema en al menos tres máquinas virtuales de las cuales una debe estar, como mínimo, en la nube.

En primera instancia, se pensó en el uso de _docker_ para máquinas virtuales, pero es incompatible con la versión del SO de la máquina en la que se ha desarrollado el trabajo. Por ello, se ha empleado una segunda máquina disponible en el entorno de trabajo. 

Se explica ahora el funcionamiento con un ejemplo sencillo, el cual se ha trabajado y complicado para asegurar el funcionamiento.

## Arquitectura del sistema:

### Cloud: 
- RabitMQ

### Máquina 1: 
- Sistema Operativo: Windows 7 Home
- IP en red privada: 192.168.1.33
- Sistemas desplegados:
          * Base de datos MySQL
          * Cliente 2
### Máquina 2:
- Sistema Operativo: Windows 10 Home
- IP en red privada: 192.168.1.36
- Sistemas desplegados:
          * Servidor Java
          * Cliente 1

## Funcionamiento del sistema distribuido:

La máquina 2 (a partir de ahora referida como W7), tiene una instancia de MySQL con el esquema del sistema implementada y arrancada. Previo a cualquier prueba, hubo que dotar de privilegios a un nuevo usuario, en este caso, 'dani'@'192.168.1.36', que es la máquina 1 (a partir de ahora referida como W10), donde se encuentra el servidor. De igual forma, el servidor debe modificar su configuración (cabe destacar que esto puede hacerse en tiempo real, ya que la información no tiene por qué estar _hard-codeada_ en el sistema).

Con la instancia ya preparada, se puede arrancar el servidor en W10 y lanzar un cliente en cada máquina, donde la IP que refiere al sistema será _localhost_ para el caso de W10 y _192.168.1.36_ para la máquina W7.

![Distribuido_1](https://github.com/Danny2411/TMDAD_2019/blob/master/images/distribuido_1.PNG)

Máquina W10 conectándose al sistema en localhost y ejemplo de cambio en la configuración MySQL.

![Distribuido_2](https://github.com/Danny2411/TMDAD_2019/blob/master/images/distribuido_2.PNG)

Máquina W7 conectándose al sistema en la IP indicada, e instancia MySQL de fondo.

![Distribuido_3](https://github.com/Danny2411/TMDAD_2019/blob/master/images/distribuido_3.PNG)

El usuario en W10 crea una sala e invita la usuaria de W7 a unirse.

![Distribuido_4](https://github.com/Danny2411/TMDAD_2019/blob/master/images/distribuido_4.PNG)

Usuaria de W7 recibiendo las peticiones correctamente.

![Distribuido_5](https://github.com/Danny2411/TMDAD_2019/blob/master/images/distribuido_5.PNG)

EL usuario de W10 envía mensajes a W7.

![Distribuido_6](https://github.com/Danny2411/TMDAD_2019/blob/master/images/distribuido_6.PNG)

W7 recibe los mensajes correctamente, en orden, y sin apenas latencias; y viceversa.

![Distribuido_7](https://github.com/Danny2411/TMDAD_2019/blob/master/images/distribuido_7.PNG)

La base de datos ha guardado información perfecta sobre la conversación.

## Otros detalles a tener en cuenta.

Se ha probado el sistema con más intensidad. 

RabbitMQ sigue funcionando correctamente tal y como se ha comentado en la página de la Wiki.

MinIO sigue funcionando correctamente, y las latencias no son representativas.

Los errores del sistema (salas inexistentes, mensajes prohibidos...) son tratados correctamente también en distribuido.
