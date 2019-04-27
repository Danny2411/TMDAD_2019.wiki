# Protocolo de mensajes:

[Protocolo de mensajes](https://github.com/Danny2411/TMDAD_2019/wiki/Message-Protocol)

# Requisitos del sistema:

[Requisitos del sistema](https://github.com/Danny2411/TMDAD_2019/wiki/Requisitos-del-proyecto)

# RabbitMQ - Cloud:

[RabbitMQ y despliegue _cloud_](https://github.com/Danny2411/TMDAD_2019/wiki/RabbitMQ---Cloud)

# Sistema distribuido:

[Sistema distribuido](https://github.com/Danny2411/TMDAD_2019/wiki/Sistema-Distribuido)

# Otras pruebas de esfuerzo:

[Pruebas de esfuerzo](https://github.com/Danny2411/TMDAD_2019/wiki/Pruebas-de-esfuerzo)

# Arquitectura del sistema:

![Arquitectura del sistema](https://github.com/Danny2411/TMDAD_2019/blob/master/components.png)

# Some relevant information:

## ChatRoom

Una sala de Chat, o "ChatRoom", es un concepto que permite intercambiar mensajes entre usuarios
en un contexto acotado, de forma que sólo aquellos miembros que formen parte de ella tienen
acceso a esa información. El creador de una sala es el único que puede invitar a otros usuarios,
expulsarlos o eliminar la sala en cuestión. 

Las salas pueden ser públicas. Una sala creada mediante los métodos por defecto son públicas,
mientras que las conversaciones puntuales son salas privadas que nadie puede ver ni unirse a
excepción de los dos puntos de la conversación.

## Mensaje

Se considera mensaje cualquier información intercambiada entre usuarios en cualquiera de las
modalidades comentadas. Por defecto, los usuarios intercambian mensajes de texto entre ellos.
No obstante, se permite compartir ficheros, a través de un sistema MinIO. Los ficheros 
tienen un tamaño limitado.