## I. Esquema del funcionamiento

En general, para explicar los pasos que se seguirán para cumplir con el objetivo planteado con anterioridad, se debe dividir el proyecto en las siguientes etapas (figura 1): 

![Diagrama del Proyecto](https://github.com/danirivas7/EC3882-G4-EM2019/blob/Filtro-FIR-y-Guitar-Hero/diagramas/Esquema%20del%20Proyecto.png)

**Figura 1:** Diagrama del Proyecto


  #### A.	Etapa 1
Mediante el uso de un micrófono se adquieren señales provenientes de una guitarra eléctrica, las cuales pasan a ser acondicionadas, para luego entrar al DEMOQE128.

  #### B.       Etapa 2 
El DEMOQE128 filtra (con un filtro digital FIR) a través de un filtro pasabajo cuya frecuencia de corte es de 500Hz (dado que permite el paso de todas las frecuencias que pueden producir las cuerdas de la guitarra), con un muestreo de 2000 muestras por segundo. 

  #### C.       Etapa 3
Se entrama la salida del filtro a través de un método que se explicará con más detalle en la próxima sección, y a partir de esta se determina la frecuencia detectada a través del número de picos contados.

  #### D.       Etapa 4
En processing se hará una interfaz que tendrá grabados sonidos correspondientes al Riff de una canción, y se asignan distintos trastes a esta secuencia de sonidos, en la medida que se toquen las cuerdas según lo indica la pantalla se reproducen los sonidos dando la impresión de que el usuario está tocando la canción, habrá además un sonido en especial para cuando se falle la cuerda esperada para indicar el fallo.

## II.	Acondicionamiento de la Señal
  
  Caracteristicas del sensor: Micrófono Electrect (Electrect Condenser Microphone, ECM); de  alimentación 1.5 V a 10V y ancho de banda: 50 Hz – 16 KHz. Salida analógica unipolar de 2.6 Vdc +/- 50 mVpac. Señal con fc = 100 Hz y el espectro cae a ms = 3. Se consta con un OpAmp Single Supply LM324 (Unity Gain Bandwith: 1 MHz, SR: 2V/µs), VCC=5V y VDD=3V.

 El esquema de la protección del circuito es la siguiente: 

![Esquemático - Circuito Protección](https://github.com/danirivas7/EC3882-G4-EM2019/blob/Filtro-FIR-y-Guitar-Hero/diagramas/Simulacion.png)

**Figura 2:** Esquemático del Circuito Protección
  
   En la imagen *"Esquemático - Circuito Protección.png"* que se encuentra anexa, se presenta el circuito que se montó con el objetivo de acondicionar la señal, y la gráfica resultante de la simulación.
      
## II.	Filtro FIR 
  
### A.  Buffer Circular:
  
   Un buffer circular es una estructura de datos que utiliza un buffer único o array ordinario y que adopta su nombre por la forma en que se ponen o sacan sus elementos. Estos buffers son de tamaño fijo, e internamente es como si estuviera conectado de extremo a extremo. Estos trabajan básicamente con dos índices para acceder a los elementos del buffer, y ambos se incrementan de uno en uno y luego de apuntar al último elemento del buffer vuelven a apuntar al primero.

   Estos buffers tienen un comportamiento FIFO ("First In - First Out", "Primero en entrar - primero en salir"). Para saber si en el buffer hay espacio para meter más datos o si hay al menos un dato para sacar, se debe usar la diferencia entre las posiciones de los punteros. Otra posible opción es utilizar una variable adicional que se incremente con cada dato ingresado y se decremente con cada dato extraído.

   La implementación en este caso se explicara con un ejemplo. Suponiendo que "n" y "k" son las posiciones de sus vectores respectivos, y que el color de la casilla (y el valor de n) denota la posición donde el valor más reciente se ha guardado, tendremos:

![](https://github.com/danirivas7/EC3882-G4-EM2019/blob/Filtro-FIR-y-Guitar-Hero/diagramas/Ejemplo%20buffer.PNG)

**Figura 3:** Ejemplo de la escritura de las entradas.

Entonces la forma en que se deben realizar la convolución es la siguiente:

![](https://github.com/danirivas7/EC3882-G4-EM2019/blob/Filtro-FIR-y-Guitar-Hero/diagramas/Ejemplo%20buffer2.PNG)

**Figura 4:** Ejemplo de la convolución.

Para poder realizar esta operación, se determinó que la variable que recorre el vector de entradas se debe establecer de la siguiente manera:

`if(m>=k){ i=m-k;}`

`else{ i=ord+1+m-k;}`

`resultado = resultado + (coef[k] * block1[i]);` 

  ### B.  Entramado de la Señal: 
  
   Si lo que enviaremos serán 16 bits de información, arreglamos los bytes de la siguiente manera:
 
   De la entrada de 16 bits, los 6 bits más significativos entran en el primer byte fout[0], que además comienza por 0 para indicar que es el primer byte de la sucesión, y un el 2do bit más significativo indicando que el filtro está activo.

   Los siguientes 5 bits más significativos se colocan en el segundo byte f[1], que además comienza por 1 para diferenciarlo del primero, y de ser necesario se le agrega el canal digital.

   El tercer byte contiene los 5 bits menos significativos, además de una indicación de que no es el primer byte. Si por ejemplo, obtenemos en la salida resultado = 1001011100110010, entonces:
 
`fout[0] = ((resultado>>10)&63) | 0b01000000; //fout[0]= 01100101`

`fout[1] = ((resultado & 0b0000001111100000)>>5) | 128; //fout[1]= 10011001`

`fout[2] = (resultado & 0b0000000000011111) | 128; //fout[2]= 10010010`

## II.	Processing: Guitar Hero 
  
### A.  Diagrama general de su funcionamiento:   

![](https://github.com/danirivas7/EC3882-G4-EM2019/blob/Filtro-FIR-y-Guitar-Hero/diagramas/Diagrama%20general%20GHUSB%20(1).jpeg)

**Figura 5:** Diagrama general del funcionamiento del Guitar Hero.

### B.  Lectura del Puerto:

![](https://github.com/danirivas7/EC3882-G4-EM2019/blob/Filtro-FIR-y-Guitar-Hero/diagramas/Lectura%20de%20puerto.jpeg)   

Si el puerto está disponible se recibe un byte y si el bit más significativo es 0 quiere decir que es el inicio de la trama, se leen los próximos 2 bytes y se desenmascara usando el siguiente código:

![](https://github.com/danirivas7/EC3882-G4-EM2019/blob/Filtro-FIR-y-Guitar-Hero/diagramas/Desentramado%20guitar%20hero.png)

**Figura 6:** Diagrama de la lectura del puerto del Guitar Hero.

### C.  Acierto de Nota:

Se cuentan los flancos de subida, y se incrementa la variable picos solo cuando está en un flanco de subida. La cantidad se guarda en la variable picos y se compara con la cantidad de picos esperados una vez se ha recorrido el vector de muestras (guitarra[]). La cantidad de picos esperados entra como argumento de la función.

![](https://github.com/danirivas7/EC3882-G4-EM2019/blob/Filtro-FIR-y-Guitar-Hero/diagramas/Acierto%20de%20nota.jpg)

**Figura 7:** Diagrama del acierto de nota del Guitar Hero.

### D.  Función para Reproducir Sonidos:

![](https://github.com/danirivas7/EC3882-G4-EM2019/blob/Filtro-FIR-y-Guitar-Hero/diagramas/Funci%C3%B3n%20para%20reproducir%20sonidos.jpg)

**Figura 8:** Diagrama de la función para reproducir sonidos del Guitar Hero.
