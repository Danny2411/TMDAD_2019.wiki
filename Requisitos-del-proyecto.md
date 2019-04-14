De cara a tener un control estricto sobre qué requisitos se están cubriendo, se incluye a continuación una página que engloba qué historias de usuario se espera que cumpla el sistema, un acercamiento a la implementación y pruebas realizadas para garantizarlas, y cualquier elemento que lo pruebe, si así se considera necesario.

De igual manera, se incluye cualquier comentario que se crea relevante para ello.

# (1) _Como_ usuario _quiero_ poder enviar mensajes a otros usuarios _para_ tener conversaciones puntuales.

## Cada mensaje es texto plano y puede tener hasta 500 caracteres.

- [x] Cubierto   
- [ ] En proceso      
- [ ] Pendiente 

Para implementar esta sección, se ha hecho uso de un sistema simple de intercambio de mensajes por WebSocket. Los mensajes principales aceptados son cadenas de caracteres que se envían desde el WebSocket hasta el servidor, en formato de cadena.  

El servidor garantiza que las cadenas no superen los 500 caracteres (si alguna los supera, se corta automáticamente). Análogamente, la base de datos que almacena los mensajes únicamente permite cadenas de tipo VARCHAR de longitud 500.

## Mensajes “punto a punto” simplemente sabiendo el nombre de los usuarios a los que van dirigidos.

- [x] Cubierto   
- [ ] En proceso      
- [ ] Pendiente 

Para garantizar los mensajes punto a punto, se ha hecho uso del concepto _salas privadas_. Son un tipo de salas que no son visibles a los usuarios conectados, puesto que sólo permiten comunicar a dos puntos: el creador de la conversación privada, y el invitado.

En el requisito se indica que basta con saber el nombre del usuario. Por ello, el identificador con el que una persona puede unirse al sistema es único, y si algún usuario intenta tomar un nombre ya utilizado, el sistema le adjudicará un nombre por defecto distinto que no esté en uso.

Para su funcionalidad, el sistema implementa dos tipos de mensajes:

- !SEND \<user\> \<msg\> enviará un mensaje privado al usuario, creando una sala privada con él si esta no existiese ya.
- !CHATW \<user\> creará la sala privada (o unirá al usuario a ella si ya existiese) para la comunicación entre usuarios.

Estas salas no son visibles en el listado de las salas.

![Priv_4](https://github.com/Danny2411/TMDAD_2019/blob/master/images/priv_4.PNG)

## Si un usuario no está online cuando se le envía un mensaje, se le notifica automáticamente cuando se conecte.

- [x] Cubierto   
- [ ] En proceso      
- [ ] Pendiente 

Existen varios puntos claves en la comprobación de mensajes pendientes.

- Un usuario se conecta al chat y tiene conversaciones pendientes.
- Un usuario deja una sala y tiene conversaciones pendientes.

Para ello, cada vez que se da alguno de estos casos, se comprueba si cualquier otro usuario le ha enviado mensajes, y se le notifica al usuario en qué salas tiene disponibles los mensajes.

### Ejemplos con ambos usuarios conectados

![Priv_1](https://github.com/Danny2411/TMDAD_2019/blob/master/images/priv_1.PNG)

Se envía un mensaje privado.

![Priv_2](https://github.com/Danny2411/TMDAD_2019/blob/master/images/priv_2.PNG)

Se crea la sala privada con mensajes.

![Priv_3](https://github.com/Danny2411/TMDAD_2019/blob/master/images/priv_3.PNG)

El usuario receptor abandona la sala en la que estaba y recibe notificación.

### Ejemplos con un usuario desconectado

![Priv_5_Desc](https://github.com/Danny2411/TMDAD_2019/blob/master/images/priv_5_desc.PNG)

El usuario manda mensajes a un usuario que no está conectado.

![Priv_6_Desc](https://github.com/Danny2411/TMDAD_2019/blob/master/images/priv_6_desc.PNG)

El otro usuario, al conectarse, recibe la notificación.

## Poder intercambiar mensajes simultáneamente con al menos 5 usuarios (tanto si están como si no están conectados al mismo tiempo).

- [x] Cubierto   
- [ ] En proceso      
- [ ] Pendiente 

Poder asegurar el comportamiento correcto y esperado es complejo, especialmente si se intenta hacer de forma manual. Por eso mismo, se ha diseñado un pequeño sistema de pruebas automáticas que simulan el comportamiento real del sistema.

Para ello, un número X de usuarios simulan Y acciones posibles, en un orden aleatorio y sin ningún tipo de restricción (es decir, sean correctas o no en el orden que salgan) y se observa que tanto la base de datos como el servicio funcionen correctamente y respondan de la forma esperada.

Cabe destacar que el uso de ficheros NO es comprobado, debido a que implica acciones manuales de los usuarios, pero se puede asegurar que si las acciones básicas se realizan correctamente, los ficheros también responden a ese comportamiento.

Para asegurar el soporte de múltiples conexiones, se lanzarán múltiples clientes a la vez, desde distintas máquinas en la misma red, aunque luego no sea posible de primeras que todos hablen y participen (para eso se ha simulado lo comentado previamente).

![Concurrentes_1](https://github.com/Danny2411/TMDAD_2019/blob/master/images/concurrentes_1.PNG)

_Logs_ del sistema tras simular 1000 acciones de usuarios y mensajes aleatorios.

![Concurrentes_2](https://github.com/Danny2411/TMDAD_2019/blob/master/images/concurrentes_2.PNG)

Aproximación simple al uso del sistema de múltiples usuarios.

![Concurrentes_3_5](https://github.com/Danny2411/TMDAD_2019/blob/master/images/concurrentes_3_5.PNG)

Aproximación del uso de elementos aleatorios.

![Concurrentes_3](https://github.com/Danny2411/TMDAD_2019/blob/master/images/concurrentes_3.PNG)

Mensajes censurados en el lanzamiento aleatorio. Nótese la variedad y saltos que dan las salas (todas creadas en el sistema).

![Concurrentes_4](https://github.com/Danny2411/TMDAD_2019/blob/master/images/concurrentes_4.PNG)

Últimos mensajes disponibles en el sistema.

![Concurrentes_5](https://github.com/Danny2411/TMDAD_2019/blob/master/images/concurrentes_5.PNG)

Últimas salas disponibles en el sistema.

## Los mensajes llegan a todos los participantes en “push” (p.ej. sin tener que refrescar la aplicación).

- [x] Cubierto   
- [ ] En proceso      
- [ ] Pendiente 

La naturaleza de los WebSockets permiten tener una sesión abierta permanentemente por cada usuario. Cuando el servidor u otro usuario envía un mensaje, éste se comunica a través de la sesión al cliente o clintes interesados. Para asegurar la actualización en “push”, la interfaz de los clientes está desarrollada en JavaScript, de forma que las diferentes secciones se actualicen sin necesidad de refrescar la aplicación.

## Ningún mensaje tarda más de 60 s en llegar a todos los destinatarios (siempre que estén online en el momento en que el mensaje se envió).

- [x] Cubierto   
- [ ] En proceso      
- [ ] Pendiente 

Este requisito es de los más complejos de probar, debido a su fuerte dependencia de la latencia de la red. Suponiendo que la red es correcta, los mensajes llegan en un tiempo más que razonable, inferior a varios segundos en la mayoría de los casos.

La única forma de garantizarlo correctamente sería probar cada despliegue en profundidad.


# (2) _Como_ usuaria _quiero_ poder compartir ficheros de mi equipo con otros usuarios _para_ complementar las conversaciones con información adicional

Los ficheros han sido tratados con un sistema de almacenamiento MinIO.

## Los ficheros intercambiados pueden ser de cualquier tipo y pesar hasta 1 MB.

- [ ] Cubierto   
- [x] En proceso      
- [ ] Pendiente 

![Files_1](https://github.com/Danny2411/TMDAD_2019/blob/master/images/files_1.PNG)

Selección de fichero en el chat

![Files_2](https://github.com/Danny2411/TMDAD_2019/blob/master/images/files_2.PNG)

Fichero preparado para el envío

![Files_3](https://github.com/Danny2411/TMDAD_2019/blob/master/images/files_3.PNG)

Mensaje de aviso de fichero subido.

![Files_4](https://github.com/Danny2411/TMDAD_2019/blob/master/images/files_4.PNG)

Usuario descargando fichero tras haberlo solicitado con el comando !GETFILE


## Por lo demás, y para todo lo que tenga sentido, los mensajes de tipo fichero enviado tienen los mismos criterios de aceptación que los mensajes básicos de texto (historia 1).

- [x] Cubierto   
- [ ] En proceso      
- [ ] Pendiente 

La naturaleza de los ficheros es idéntica a los mensajes. Esto se ha garantizado con el proceso de envío y recepción de ficheros. Tal y como se comentó en la reunión con F. J. López, y tomando como ejemplo algunos servicios de chat reales, las imágenes NO siempre deben estar descargadas, ya que pueden ser pesadas y sobrecargar la red.

Para ello, cuando un usuario envía un fichero, también se envía un mensaje textual que se guarda y trata como los demás. Esto facilita un punto de control sobre todos los ficheros que se envían. Cuando un usuario envía un fichero, se enviará un mensaje a la sala indicando el nombre del fichero y el comando que permita descargarlo a los miembros de la sala. 

Para asegurar que sólo los miembros de la sala lo descargan, en lugar de comprobar políticas de acceso a cada fichero, se comprueba qué usuarios están en la sala en la que se envió el mensaje. Esto implica que, cuando un usuario abandone una sala, dejará de tener acceso a los mensajes y a los ficheros que se enviaron en ella.

# (3) _Como_ usuario _quiero_ poder crear salas de chat permanentes _para_ tener un registro de las conversaciones pasadas.

Para garantizar la persistencia de los mensajes y conversaciones, se desea tener salas permanentes. Un usuario puede crear salas públicas. Aquel que cree la conversación tiene desde entonces la capacidad de expulsar e invitar a usuarios a ella, e incluso eliminarlas, para borrar todo registro sobre ella. Un usuario podrá unirse a una sala siempre y cuando haya sido invitado, y abandonarla cuando desee; momento en el que dejará de tener acceso a su contenido.
 
La persistencia se garantiza mediante un sistema de base de datos.

## El creador de la sala tiene permiso de administración sobre la misma: es el único que puede invitar o desinvitar a usuarios y borrar la sala cuando quiera.

- [x] Cubierto   
- [ ] En proceso      
- [ ] Pendiente 

El sistema ofrece diversos comandos de gestión de salas, tal y como se muestra en el [Protocolo de mensajes](https://github.com/Danny2411/TMDAD_2019/wiki/Message-Protocol).

Cada sala guarda en su información, el identificador del usuario que la creó, y que, por tanto, tiene los derechos y poderes de manipulación de usuarios sobre ella. Como se ha comentado, el creador es el único que puede invitar, expulsar o eliminar usuarios de una sala. 

![Rooms_1](https://github.com/Danny2411/TMDAD_2019/blob/master/images/rooms_1.PNG)

Creación de una sala de datos.

![Rooms_4](https://github.com/Danny2411/TMDAD_2019/blob/master/images/rooms_4.PNG)

Conversación en una sala.

![Rooms_5](https://github.com/Danny2411/TMDAD_2019/blob/master/images/rooms_5.PNG)

Eliminación de una sala.

## Solo los usuarios invitados por el creador de la sala pueden acceder.

- [x] Cubierto   
- [ ] En proceso      
- [ ] Pendiente 

Como se ha comentado previamente también, sólo los usuarios que hayan sido invitados por el creador podrán unirse a la sala. Si no, el comando de unión fallará.

![Rooms_2](https://github.com/Danny2411/TMDAD_2019/blob/master/images/rooms_2.PNG)

Invitación a una sala de datos.

![Rooms_3](https://github.com/Danny2411/TMDAD_2019/blob/master/images/rooms_3.PNG)

Unión a una sala tras invitación.

![Rooms_6](https://github.com/Danny2411/TMDAD_2019/blob/master/images/rooms_6.PNG)

Expulsión de una sala.

## Salas identificadas y accesibles con una URL única.

- [x] Cubierto   
- [ ] En proceso      
- [ ] Pendiente 

Cada sala tendrá un nombre (o apodo), pero empleará un identificador único que dependerá del resto de salas, en el sentido de que será un identificador de alguna forma incremental, que garantice que nunca haya dos salas con igual ID. 

En relación con ello, existen comandos que permiten listar todas las salas públicas. Por tanto, las salas pertenecientes a conversaciones privadas (Punto 1) NO son listadas, y no pueden ser foco de invitaciones para otros usuarios.

## Todos los mensajes enviados a través de la sala quedan registrados en el sistema hasta que se decida borrar esta sala.

- [x] Cubierto   
- [ ] En proceso      
- [ ] Pendiente 

Como se ha comentado, existe un sistema de almacenamiento de datos, que garantiza la persistencia. Esa sala permanecerá en la base de datos hasta que el creador de la sala elimine la misma, o todos los miembros de la sala pública la abandonen. Por tanto, cualquier nuevo miembro o usuario que entre y salga a lo largo del proceso, podrá acceder a su contenido inmutable y correcto.

![Almacen_1](https://github.com/Danny2411/TMDAD_2019/blob/master/images/almacen_1.PNG)

Conversación normal.

![Almacen_2](https://github.com/Danny2411/TMDAD_2019/blob/master/images/almacen_2.PNG)

Almacén de la conversación en la base de datos.

## En un chat permanente se pueden intercambiar los mismos tipos de mensajes que de manera puntual (p.ej. Historias 1 y 2).

- [x] Cubierto   
- [ ] En proceso      
- [ ] Pendiente 

Básicamente, la naturaleza de la solución permite que los mensajes intercambiados en las salas respondan a los requisitos de los puntos 1 y 2.

# (4) _Como_ usuaria _quiero_ que mis mensajes solo los puedan leer las personas a las que van destinados _para_ respetar la privacidad de los involucrados. 

_Este punto no se va a desarrollar en este proyecto_.

# (5) _Como_ superusuario _quiero_ poder enviar mensajes a todos los usuarios suscritos _para_ anuncios de interés y publicidad de nuevas características del sistema.

Para garantizar el funcionamiento de este requisito, se ha creado el concepto _superusuario_ o _administrador_. Un usuario tomará ese papel si introduce las credenciales pertinentes, y a partir de entonces, tendrá acceso a acciones más avanzadas.

## Solo mensajes de texto.

- [x] Cubierto   
- [ ] En proceso      
- [ ] Pendiente 

Cuando un usuario ha tomado el papel de administrador, tiene acceso a un nuevo comando:

!BROADCAST \<msg\>

Que permitirá enviar un mensaje a TODOS los usuarios conectados en el sistema, y que serán legibles independientemente de la sala o situación en la que se encuentre cada usuario, garantizando que el superusuario tendrá siempre derechos superiores al resto de usuarios.

![Root_1](https://github.com/Danny2411/TMDAD_2019/blob/master/images/root_1.PNG)

Usuario transformándose en superusuario.

![Root_2](https://github.com/Danny2411/TMDAD_2019/blob/master/images/root_2.PNG)

Notificación de acceso a privilegios concedido.

![Root_3](https://github.com/Danny2411/TMDAD_2019/blob/master/images/root_3.PNG)

Uso del comando de mensaje en difusión.

![Root_4](https://github.com/Danny2411/TMDAD_2019/blob/master/images/root_4.PNG)

Mensaje de difusión recibido por otros usuarios.

# (6) _Como_ superusuaria _quiero_ poder censurar algunos mensajes _para_ cumplir con los requisitos legales exigidos en regímenes represivos con las libertades civiles pero con mercados económicamente rentables. _Esta historia y la (4, cifrado) pueden ser mutuamente incompatibles_.

Existe un sistema de censura almacenado en bases de datos, que es accedido siempre cuando un usuario envía un mensaje y cuando un mensaje ha de llegar a otros usuarios.

## Poder establecer que ciertas palabras o frases no pueden usarse y hacer que cualquier mensaje que las contenga llegue pero con estas palabras o frases censuradas.

- [x] Cubierto   
- [ ] En proceso      
- [ ] Pendiente 

Existe un registro en la base de datos con las palabras censuradas. Cuando el mensaje de un usuario incluye alguno de estos términos, el mensaje se sustituye por una copia pero con las palabras censuradas, para que los usuarios no vean las palabras que en ese momento se prohibieron.

![Censura_1](https://github.com/Danny2411/TMDAD_2019/blob/master/images/censura_1.PNG)

Almacén de censura en base de datos.

![Censura_2](https://github.com/Danny2411/TMDAD_2019/blob/master/images/censura_2.PNG)

Intento de envío de mensaje con palabras prohibidas.

![Censura_3](https://github.com/Danny2411/TMDAD_2019/blob/master/images/censura_3.PNG)

Mensaje censurado en ambos extremos.

## Que cada infracción quede registrada para, eventualmente, poder expulsar a los infractores que repitan mucho.

- [x] Cubierto   
- [ ] En proceso      
- [ ] Pendiente 

A la par que censurar los mensajes, se guardará aparte del mensaje original, su emisor, la sala en la que se comunicó, y las palabras que fueron censuradas, para tener de esta manera una forma de controlar a los usuarios que mayor número de infracciones cometan. 

![Censura_4](https://github.com/Danny2411/TMDAD_2019/blob/master/images/censura_4.PNG)

Registro de la censura realizada.

## Estas palabras y frases deben poder modificarse en cualquier momento. Por ejemplo es posible que a mitad de una conversación una palabra que estaba permitida deje de estarlo y los mensajes sucesivos que la contengan deben llegar censurados.

- [x] Cubierto   
- [ ] En proceso      
- [ ] Pendiente 

La propia naturaleza del sistema, en base de datos, permite que se pueda modificar la censura en cualquier momento, influyendo a CUALQUIER mensaje posterior sin necesidad de reiniciar el sistema o modificar ningún elemento del cliente ni del servidor.

# (7) _Como_ superusuario _quiero_ saber en tiempo real de qué hablan los usuarios _para_ poder calcular trending topics etc. y vender esa información al mejor postor. _Esta historia y la (4, cifrado) pueden ser mutuamente incompatibles_.

_Este punto no se va a desarrollar en este proyecto_.

# (8) _Como_ superusuario _quiero_ monitorizar la carga del sistema en tiempo real _para_ poder saber si hay algún problema lo antes posible y predecir posibles problemas inmediatos.

_Este punto no se va a desarrollar en este proyecto_.