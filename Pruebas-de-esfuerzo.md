Otras pruebas de esfuerzo:

Además de la prueba comentada, se han realizado pruebas algo más exhaustivas, donde hubiese concurrencia y se probase  la robustez del sistema.

En primera instancia, se prueba la capacidad del sistema servidor de soportar múltiples hilos. Estos simularían clientes, aunque no existe una conexión WebSocket real. Con esta prueba se busca saber cuantos hilos de Java pueden ejecutarse en el servidor; cuyo resultado es algo mñas de 200.000.

![Cálculo de _threads_ máximos](https://github.com/Danny2411/TMDAD_2019/blob/master/measures/max_threads_2.png)

Ya sabiendo esto, se busca saber qué efecto tendría ese número de hilos en el tiempo de procesado de mensajes (recordar que esto incluye el servidor, _parser_, base de datos...; pero no la conexión con el navegador). También se calcula los efectos que tiene el número de salas, que NO es tan relevante como el de usuarios (Ver [Hoja de resultados](https://github.com/Danny2411/TMDAD_2019/blob/master/measures/elapsed_times_automatization.xlsx)




