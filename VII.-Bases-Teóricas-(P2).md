## I. Frecuencia en las Cuerdas

Una cuerda fija en ambos extremos es pulsada o halada y en ese momento a lo largo de la cuerda viajan vibraciones transversales; estas perturbaciones rebotan en los extremos fijos, y se forma un patrón de onda estacionaria. Los modos naturales de vibración de la cuerda son excitados, y estas vibraciones dan origen a las ondas longitudinales en el aire del entorno, el cual los transmite a nuestros oídos en forma de sonido musical. Una cuerda fija que se halle fija en ambos extremos, puede resonar a frecuencias dadas por: 

![](https://github.com/danirivas7/EC3882-G4-EM2019/blob/Filtro-FIR-y-Guitar-Hero/diagramas/Frecuencia.PNG)

Aquí v es la velocidad de propagación en la cuerda y puede obtenerse de la expresión: 

![](https://github.com/danirivas7/EC3882-G4-EM2019/blob/Filtro-FIR-y-Guitar-Hero/diagramas/velocidad.PNG?raw=true) 

Donde T es la tensión a la que se halla sometida la cuerda y µ es la densidad lineal de la cuerda, es decir, la masa por unidad de longitud.

Las frecuencias de las guitarras en afinación estándar y con cuerdas standard de valor medio están estandarizados a los valores de la figura siguiente:

![](https://github.com/danirivas7/EC3882-G4-EM2019/blob/Filtro-FIR-y-Guitar-Hero/diagramas/Cuerdas.PNG?raw=true)
 
**Figura 1:** Frecuencias de las cuerdas de guitarra, y algunos trastes.

## II. Filtro FIR

Es un tipo de filtro digital que si su entrada es un impulso la salida será un número limitado de términos no nulos. Para obtener la salida sólo se emplean valores de la entrada actual y anteriores. También se llaman filtros digitales no-recursivos. Su expresión en el dominio discreto es:

![](https://github.com/danirivas7/EC3882-G4-EM2019/blob/Filtro-FIR-y-Guitar-Hero/diagramas/FIR.PNG?raw=true)

Un diagrama explicativo de su funcionamiento es el siguiente:

![](https://github.com/danirivas7/EC3882-G4-EM2019/blob/Filtro-FIR-y-Guitar-Hero/diagramas/FIR_estr.png?raw=true)

**Figura 2:** Diagrama de Funcionamiento del FIR
