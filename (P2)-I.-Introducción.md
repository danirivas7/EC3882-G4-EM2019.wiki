## I.   Objetivo

   El objetivo es la realización de un juego llamado “Guitar Heroes USB”, que consistirá en que se le solicita al jugador que toque alguna cuerda de una guitarra eléctrica, y si lo hace correctamente, se detectará a través de un micrófono por medio de las frecuencias de las cuerdas. La interfaz se realizará a través del programa Processing, y se tomarán las muestras a través de una tarjeta de desarrollo de bajo costo y de alto rendimiento (DEMOQE128). Las muestras tomadas serán filtradas a través de un filtro tipo FIR de orden 16. 


## II.	Resumen: 

   Una vez acondicionada la señal, esta se recibe por el *DEMOQE128*, el cual filtra la señal digitalmente, y envía la señal a través del puerto serial. Finalmente, a través de Processing se toman los bytes enviados, se arreglan para obtener los 16 bits resultantes del filtro, y se procesan de manera que se determine si se realizó correctamente la acción solicitada por el juego.


## III.	Requerimientos del Proyecto:
  
   1.	2 x Sensor digital.
      
   2.	1 x Sensor analógico. 
      
   3.	Filtro digital para las señales.
      
  