[[imagenes/fotodiodo.png]]
***

Para mejorar el funcionamiento de un amplificador se necesita que Cj (el capacitor afecta al ancho de banda y al ruido del amplificador) tenga un valor pequeño y Rj un valor alto. 
***

[[imagenes/amplificador.png]]
***

El valor de Rf debe ser lo mas alto posible. Si bien el ruido térmico es directamente proporcional a la resistencia Rf, la señal (transimpedance gain) aumenta cuando Rf lo hace. 

***
Para mejorar la sensibilidad del circuito se necesita un opamp de low bias current 
- OPA128LM -->  supply voltage = 18VDC, operative temperature range = -55 a 125 °C, quiescent current = 1.8mA
- OPA320 --> minimum supply voltage = 1.8V, operative temperature range = -40 a 150 °C, quiescent current = 1.45mA, gain bandwidth product = 20MHz
***
Los fotodiodos se pueden utilizar en dos modos: fotovoltaico o fotoconductivo
- Fotoconductivo (reverse bias): tiene un respuesta mas rápida y se obtiene un mayor ancho de banda, pero induce mayor ruido (dark current).
- Fotovoltaico (zero bias): es mas lento, pero tiene mayor sensibilidad y produce menor dark current 

- HAMAMATSU G1735 --> Spectral response range = 400 a 760 nm, Peak sensitivity wavelength = 710 nm, dark current = 0.1nA (Vr = 10V), effective area = 1.66 mm², operative temperature = -30 a 80°C
- OSRAM SFH213 --> Spectral response range = 400 a 1100 nm, Peak sensitivity wavelength = 850 nm, dark current = 1nA (Vr = 20V), effective area = 1 mm², operative temperature = -40 a 100°C, reverse light current = 90uA
- T1670P --> Spectral response range = 390 a 800 nm, Peak sensitivity wavelength = 560 nm, dark current = 0.1nA (Vr = 10V), effective area = 0.27 mm², operative temperature = -40 a 100°C, reverse light current = 138nA



