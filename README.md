# SPE01_Mendoza-Grace
1. ¿En qué momento exacto del reto su proceso pasó del estado Running a Asleep?
   Al ejecutarse pause(), porque el proceso quedo dormido, espera a que llegue una señal 
2. ¿Qué ocurre si elimina la línea alarm(1) de dentro de la función manejadora? ¿Por
qué sucede esto?
solo se muestra el primer mensaje y el programa se queda esperando indefinidamente, porque no se esta generando otra alarma 
3. ¿Por qué cree que es necesario declarar la variable global como volatile?
   Porque el valor se puede cambiar y el programa debe leer su valor cada que este se actualice 
4. ¿Qué diferencia fundamental existe entre usar sleep() y usar alarm() + pause()?
   sleep().- sus`pende un proceso por un tiempo determinado 
    alarm() y pause() .-esperan una señal y ejecuta una accion cuando esta llega 
