## I. Esquema del funcionamiento

![Diagrama del Proyecto](https://github.com/danirivas7/EC3882-G4-EM2019/blob/master/Diagrama%20Proyecto%201%20-%20EC3882.JPG?raw=true)

**Figura 1:** Diagrama del Proyecto


## II.	Funcionamiento general del Proyecto
  
  #### A.	Acondicionamiento: 
 
![Esquemático - Circuito Protección](https://github.com/danirivas7/EC3882-G4-EM2019/blob/master/Esquem%C3%A1tico%20-%20Circuito%20Protecci%C3%B3n.png)

**Figura 2:** Esquemático del Circuito Protección
  
   En la imagen *"Esquemático - Circuito Protección.png"* que se encuentra anexa, se presenta el circuito que se montó con el objetivo de acondicionar la señal. Este se utiliza para proteger la tarjeta *DEMOQE128* ante una posible entrada de voltaje mayor a la que este soporta, consiste en:
   
   1. Un integrado de 4 amplificadores operacionales alimentados con 5V para que, si en la entrada de este hay un voltaje mayor a 5V, este se queme para proteger la tarjeta. De igual manera, a la salida de este se encuentra una resistencia de protección y un diodo zener que limita la salida a máximo 3V.
      
   2. Un integrado que consiste en un inversor lógico que a su salida tiene un divisor de voltaje seguido de una resistencia de protección y un diodo zener que limita la salida a máximo 3V.
      

  #### B.  CodeWarrior: 

   En este programa, se realizó el código para programar el *DEMOQE128*. Para este, se tomo en cuenta la manera en que se reciben los datos para ajustarlas al siguiente protocolo: 
   
   Si son 4 Bytes, por ejemplo: 
   
   1. U1 = 01110010
   
   2. U2 = 10110110
   
   3. H1 = 11011001
   
   4. H2 = 10100011 

   Entonces en cada uno de estos, el bit más significativo es una *"flag"*, que al comenzar con 0 implica que es el primer Byte de la cadena que se enviará (U1), por lo que los demás bytes comienzan con 1 (U2, H1, H2). El segundo bit más significativo en U1 y U2 es un canal digital, mientras que en H1 y H2 no significan nada. Los 6 bits restantes de cada byte es una mitad de la información que va en cada canal analógico, de manera que U1 y U2 forman el CH1, y H1 y H2 forman el CH2. Resultando con los valores del ejemplo anterior:
   
   1. CH1 = 110010110110
   
   2. CH2 = 011001100011
   
   La forma en que se ajustaron los datos recibidos a este protocolo se explica con mayor detalle en el código correspondiente. 
   
   En esta etapa, también es importante definir el número de muestras que se tomarán. En este caso, se toman 2000 muestras por segundo. Esto implica que para una señal de 10Hz, se grafican 200 muestras por periodo; para 100Hz, serían 20 muestras por periodo. A 1kHz, graficaríamos 2 muestras y a 10kHz, observariamos una señal con buena forma, pero a distinta frecuencia (ya que es cíclico).
   
   > Nota: Para poder probar en el osciloscopio la frecuencia de muestreo (que se encuentra a 2kHz), el pin PTD4_KBI2P4 (n° 30) niega su valor cada vez que ocurre una interrupción, resultando una onda cuadrada de 1kHz.
   
  #### C.  Processing: 
  
   En este programa, se desentramaron los 4 bytes recibidos para formar los 12 bits de los canales analógicos, el bit de cada canal digital y determinar el valor de cada uno. Luego de esto, se diseñó una interfaz gráfica amigable para el usuario, utilizando como base la siguiente imagen: 
   
![Osciloscopio Modelo](https://publicdomainvectors.org/photos/mothinator-Oscilloscope.png)

**Figura 3:** Osciloscopio Modelo

  Un ejemplo de como se realizó el desentramado es el siguiente. Si se recibieron los bits del ejemplo anterior, se realizan las siguientes operaciones: 
  
  1. Realizo un AND de U1 con 00111111:
  
  U1a = 00000000000000000000000000110011

  2. Shifteo U1a 6 veces a la derecha:
  
  U1b = 00000000000000000000110011000000

  3. Realizo un AND de U2 con 00111111:
  
  U2a = 00000000000000000000000000110110

  4. OR entre U1b y U2a:
  
  CH1 = 00000000000000000000110011100110
  
  El procedimiento se mantuvo para el CH2, y para los canales digitales se realizó un procedimiento similar.
  
  Los detalles de cómo se realizó la interfaz gráfica se encuentran descritas en el código correspondiente.  
   

## III.	Modificaciones Introducidas y Justificación
  
  #### A.	Desentramado del protocolo en Processing: 
   
   Inicialmente, el desentramado se realizaba haciendo shift a la izquierda 26 veces en U1 (o H1), luego shift a la derecha 20 veces del mismo; despues de esto, para U2 (o H2) se hacia shift a la izquierda 26 veces y luego 26 veces a la derecha, pra finalmente hacer un OR entre ambos para asi obtener un canal analogico. Para los canales digitales, luego de shiftear U1 y U2 25 veces a la izquierda, se shifteaban 31 veces a la derecha, y se realizaba un AND con 1. Por ejemplo:
        
  U1 = 00000000000000000000000001110011

  U2 = 0000000000000000000000011100110

  1. Shifteo a la izquierda de U1:
  
  U1a = 11001100000000000000000000000000

  2. Shifteo a la derecha de U1:
  
  U1b = 00000000000000000000110011000000

  3. Shifteo a la izquierda de U2:
  
  U2a = 10011000000000000000000000000000

  4. Shifteo a la derecha de U2:
  
  U2b = 00000000000000000000000000100110

  5. OR entre U1b y U2b:
  
  CH1 = 00000000000000000000110011100110

   La razón por la que se decidió cambiar es que muchas veces al shiftear a la izquierda 26 veces, ocurría un *"overflow"* (se solicitaba un dato mayor del que podía guardar un int), y el programa retornaba un int de la máxima capacidad (32 "1"s seguidos). El desentramado implementado que se explicó anteriormente no cuenta con dicho problema. 
   
## IV. Componentes 

Los componentes empleados en el proceso de acondicionar la señal son los siguientes:

1. LM2940MT: Regulador de voltaje, fija a su salida 5V.
2. LM234N: 4 Op-Amps.
3. SN74ALS04BN: Inversor Lógico.
4. 4 x resistencias de 15kΩ
5. 4 x resistencias de 22kΩ
6. 4 x resistencias de 200Ω
7. 1 x resistencia de 330Ω
8. 6 x diodos
9. 1 x diodo LED
10. 3 x capacitores de 10uF
11. 1 x capacitor de 0,1uF



