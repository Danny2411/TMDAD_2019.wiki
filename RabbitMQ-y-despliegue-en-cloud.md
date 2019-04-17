Uno de los requisitos del sistema es tener desplegado en la nube al menos uno de los nodos del mismo. En este proyecto, se ha decidido usar RabbitMQ (cloudAMQP) para facilitar ciertas funcionalidades de intercambio de mensajes, abstrayéndose también de la configuración del _broker_ (que te ofrece el propio RabbitMQ).

[CloudAMQP](https://www.cloudamqp.com/)

[RabbitMQ](https://raven.rmq.cloudamqp.com/#/)

Aunque el plan gratuito del servicio es limitado, es más que suficiente para hacer pruebas y comprobar que funciona y responde a las necesidades que se espera que cubra.

A continuación, se expone un ejemplo del uso de RabbitMQ.

### RabbitMQ para conversaciones privadas.

El primer uso que se ha decidido hacer del servicio en _cloud_ de AMQP ha sido en las salas privadas, y cara al envío de mensajes a usuarios no conectados a priori. Por ejemplo, supóngase que un usuario desea enviar mensajes a otro que no está conectado. Para recuperar los mensajes, se puede optar a dos vías: Recuperarlos del sistema de persistencia (base de datos) o del broker de mensajería intermedio, el cual es más eficiente y está preparado para este tipo de sistemas.



