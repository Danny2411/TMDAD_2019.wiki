Uno de los requisitos del sistema es tener desplegado en la nube al menos uno de los nodos del mismo. En este proyecto, se ha decidido usar RabbitMQ (cloudAMQP) para facilitar ciertas funcionalidades de intercambio de mensajes, abstrayéndose también de la configuración del _broker_ (que te ofrece el propio RabbitMQ).

[CloudAMQP](https://www.cloudamqp.com/)

[RabbitMQ](https://raven.rmq.cloudamqp.com/#/)

Aunque el plan gratuito del servicio es limitado, es más que suficiente para hacer pruebas y comprobar que funciona y responde a las necesidades que se espera que cubra.

A continuación, se expone un ejemplo del uso de RabbitMQ.

### RabbitMQ para conversaciones privadas.

El primer uso que se ha decidido hacer del servicio en _cloud_ de AMQP ha sido en las salas privadas, y cara al envío de mensajes a usuarios no conectados a priori. Por ejemplo, supóngase que un usuario desea enviar mensajes a otro que no está conectado. Para recuperar los mensajes, se puede optar a dos vías: Recuperarlos del sistema de persistencia (base de datos) o del broker de mensajería intermedio, el cual es más eficiente y está preparado para este tipo de sistemas.

![Rabbit_1](https://github.com/Danny2411/TMDAD_2019/blob/master/images/rabbit_1.PNG)

El servicio de RabbitMQ está levantado. En el momento actual, no hay colas disponibles. 

![Rabbit_2](https://github.com/Danny2411/TMDAD_2019/blob/master/images/rabbit_2.PNG)

Se conecta un usuario, **daniel**, y le envía un mensaje privado a **irene**, que no está en la sala en ese momento.

![Rabbit_3](https://github.com/Danny2411/TMDAD_2019/blob/master/images/rabbit_3.PNG)

La cola se crea en RabbitMQ con el ID que tiene la sala en el sistema (para garantizar coherencia).

![Rabbit_4](https://github.com/Danny2411/TMDAD_2019/blob/master/images/rabbit_4.PNG)

El usuario **daniel** envía más mensajes en esa sala.

![Rabbit_5](https://github.com/Danny2411/TMDAD_2019/blob/master/images/rabbit_5.PNG)

El _broker_ los recibe y los deja encolados, a la espera de poder ser consumidos.

![Rabbit_6](https://github.com/Danny2411/TMDAD_2019/blob/master/images/rabbit_6.PNG)

La receptora de los mensajes, **irene**, decide entrar a la sala.

![Rabbit_7](https://github.com/Danny2411/TMDAD_2019/blob/master/images/rabbit_7.PNG)

Recupera los mensajes correctamente.

![Rabbit_8](https://github.com/Danny2411/TMDAD_2019/blob/master/images/rabbit_8.PNG)

Y la cola de RabbitMQ queda vacía tras liberar esos mensajes.