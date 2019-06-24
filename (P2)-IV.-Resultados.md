## I. Filtro FIR 

### Funcionamiento General del Filtro

El funcionamiento del filtro se probó introduciéndole a este el mismo valor en todos los bloques del vector de entradas, como se muestra en la imagen a continuación:

![](https://github.com/danirivas7/EC3882-G4-EM2019/blob/Filtro-FIR-y-Guitar-Hero/diagramas/Debug%20mode%20FIR.PNG)

**Figura 1:** Entradas del filtro - funcionamiento general

Podemos observar que una vez que se recorre todo el vector, el resultado de la sumatoria es el siguiente:

![](https://github.com/danirivas7/EC3882-G4-EM2019/blob/Filtro-FIR-y-Guitar-Hero/diagramas/Debug%20mode%20FIR2.PNG)

**Figura 2:** Salida del filtro - funcionamiento general

Este valor se debe a que al obtener los coeficientes de MATLAB, estos se escalan multiplicándolos por 127, y dividiéndolos entre el mayor coeficiente. De manera que el resultado de la sumatoria de la convolución será el valor de la entrada multiplicado por 255, resultado que si se obtuvo como se puede observar en la figura 2.

### Filtro con una Señal de Entrada de 100Hz

Al introducirle al filtro una señal cuadrada de 1Vp, con un offset de 1V, y de 100Hz de frecuencia el vector de entradas resulta de la siguiente manera:

![](https://github.com/danirivas7/EC3882-G4-EM2019/blob/Filtro-FIR-y-Guitar-Hero/diagramas/Debug%20mode%20FIR%20100HZ.PNG)

**Figura 3:** Entradas del filtro - señal de entrada de 100Hz

En la salida del filtro obtenemos lo siguiente:

![](https://github.com/danirivas7/EC3882-G4-EM2019/blob/Filtro-FIR-y-Guitar-Hero/diagramas/Debug%20mode%20FIR%20100Hz%202.PNG)

**Figura 4:** Salida del filtro - señal de entrada de 100Hz

### Filtro con una Señal de Entrada de 1000Hz

Al introducirle al filtro la misma señal cuadrada de 1Vp, con un offset de 1V, pero con una frecuencia de 1000Hz, el vector de entradas resulta de la siguiente manera:

![](https://github.com/danirivas7/EC3882-G4-EM2019/blob/Filtro-FIR-y-Guitar-Hero/diagramas/Debug%20mode%20FIR%201000HZ.PNG)

**Figura 5:** Entradas del filtro - señal de entrada de 1000Hz

En la salida del filtro obtenemos lo siguiente:

![](https://github.com/danirivas7/EC3882-G4-EM2019/blob/Filtro-FIR-y-Guitar-Hero/diagramas/Debug%20mode%20FIR%201000HZ%202.PNG)

**Figura 6:** Salida del filtro - señal de entrada de 1000Hz

En este caso, en la variable resultado notamos un valor considerablemente reducido en comparación con el caso anterior, en que el resultado a pesar de ser negativo, era un valor bastante elevado. A esta frecuencia, el filtro ya se encuentra atenuando la salida.

## II. Guitar Hero 

Se elaboró una función de prueba para medir la frecuencia de cada cuerda promediando entre 10 toques para cada medición, teniendo valores aceptables con margen de error de máximo ±3.5% del valor esperado, siendo esto suficiente para diferenciar una cuerda de otra.

![](https://github.com/danirivas7/EC3882-G4-EM2019/blob/Filtro-FIR-y-Guitar-Hero/diagramas/Resultados%20GH.PNG)

**Figura 6:** Resultados del Guitar Hero - identificación de las frecuencias

La latencia entre el momento que se toca la cuerda y el momento en que se recibe la info por serial y el momento en que se reproduce el sonido se midió en 0.35 segundos promedio utilizando la función millis() que retorna la cantidad de milisegundos que suceden desde que empieza el programa y se calculó esta latencia con la diferencia entre el valor que retorna la función cuando se recibe el dato por serial y el momento en que se emite el sonido (valores de processing)

