Otras pruebas de esfuerzo:

Además de la prueba comentada, se han realizado pruebas algo más exhaustivas, donde hubiese concurrencia y se probase  la robustez del sistema.

En primera instancia, se prueba la capacidad del sistema servidor de soportar múltiples hilos. Estos simularían clientes, aunque no existe una conexión WebSocket real. Con esta prueba se busca saber cuantos hilos de Java pueden ejecutarse en el servidor; cuyo resultado es algo mñas de 200.000.

![Cálculo de _threads_ máximos](https://github.com/Danny2411/TMDAD_2019/blob/master/measures/max_threads_2.png)

Ya sabiendo esto, se busca saber qué efecto tendría ese número de hilos en el tiempo de procesado de mensajes (recordar que esto incluye el servidor, _parser_, base de datos...; pero no la conexión con el navegador). También se calcula los efectos que tiene el número de salas, que NO es tan relevante como el de usuarios (Ver [Hoja de resultados](https://github.com/Danny2411/TMDAD_2019/blob/master/measures/elapsed_times_automatization.xlsx))

A continuación se presenta una gráfica tiempo - usuarios, para observar el efecto en el sistema.

![Cálculo de _threads_ máximos](https://github.com/Danny2411/TMDAD_2019/blob/master/measures/users_time_threads.png)

Tras estas pruebas, se ha realizado una prueba con conexiones reales de los clientes. Para ello, primero se automatiza un _script_ (_batch_, en Windows) que lanza un número de usuarios con el nombre "UserX". De esta forma, luego el servidor simulará el intercambio de mensajes (permitiendo recibir mensajes sin tener que escribir uno a uno en el navegador).

### SCRIPT AUTOMATIZADO
	for /l %%x in (1, 1, 500) do (
             start chrome "http://localhost:4567/?u=d" -incognito
        )

El resultado es correcto. No hay retardos, y la recepción respeta el orden en todos nodos. Las pruebas con 100 y 200 sesiones concurrentes es correcta. No obstante, el límite que el navegador es capaz de soportar es de 264 usuarios.

![Usuarios concurrentes reales](https://github.com/Danny2411/TMDAD_2019/blob/master/measures/100_users_1.png)

![Usuarios concurrentes reales](https://github.com/Danny2411/TMDAD_2019/blob/master/measures/100_users_2.png)

Cabe destacar que, uniendo estas pruebas locales con las pruebas distribuidas, se puede llegar a tener muchos más clientes, ya que el límite lo marca el navegador, que dispone de menos capacidad.

