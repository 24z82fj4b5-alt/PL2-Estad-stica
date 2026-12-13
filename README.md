Análisis estadístico inferencial del valor de mercado de futbolistas: comparación entre defensas y mediocentros

Autor: Diego Alonso Fernández
Asignatura: Estadística
Titulación: Grado en Ingeniería de Computadores
Universidad: Universidad de Alcalá
Práctica: PL2 – Informe de estadística inferencial




1. Introducción
1.1 Contexto
El mercado de fichajes del fútbol profesional permite observar diferencias en la valoración económica de los jugadores según sus características y su posición dentro del campo. El valor de mercado de un futbolista constituye una variable cuantitativa que puede utilizarse para analizar estas diferencias y estudiar si existen variaciones relevantes entre distintos grupos de jugadores.
En este informe se estudia el valor de mercado de dos grupos de futbolistas: defensas y mediocentros. La comparación entre ambas posiciones permite analizar si sus valoraciones económicas presentan diferencias estadísticamente significativas, tanto en términos de medidas de tendencia central como de proporciones de jugadores que alcanzan determinados valores de mercado.
El análisis se realiza a partir de los datos utilizados en la práctica anterior, correspondientes a una muestra de futbolistas. Sobre estos datos se aplican técnicas de estadística inferencial con el objetivo de obtener información sobre las poblaciones de referencia a partir de las muestras seleccionadas.

1.2 Objetivo
El objetivo principal de este informe es comparar el valor de mercado de los futbolistas que desempeñan las posiciones de defensa y mediocentro, utilizando herramientas de estadística inferencial.
Para ello, se pretende analizar si existen diferencias estadísticamente significativas entre ambos grupos en relación con sus medias y medianas, así como comparar la proporción de jugadores cuyo valor de mercado es igual o superior a 10.000.000 de euros.
A partir de los datos disponibles, se realizaron estimaciones mediante intervalos de confianza y contrastes de hipótesis, con el fin de obtener conclusiones sobre las diferencias entre ambas poblaciones.




1.3 Alcance
El estudio se centra en la comparación del valor de mercado de dos grupos de futbolistas: defensas y mediocentros. La variable estadística analizada es el valor de mercado de cada jugador, expresado en euros.
La investigación se limita a los datos disponibles en el conjunto de futbolistas utilizado para la práctica, por lo que las conclusiones obtenidas estarán condicionadas por las características de dichos datos y por el procedimiento de selección de las muestras.
El análisis comprende la comparación de las medias y medianas de ambos grupos, así como de la proporción de jugadores cuyo valor de mercado es igual o superior a 10.000.000 de euros. Para ello, se emplearán procedimientos de estimación y contraste de hipótesis propios de la estadística inferencial.

2. Diseño del estudio y metodología
2.1 Poblaciones y propiedad estudiada
En este estudio se consideran dos poblaciones de interés: los futbolistas que desempeñan la posición de defensa y los futbolistas que desempeñan la posición de mediocentro. Ambas poblaciones se comparan en relación con una misma característica estadística: su valor de mercado.
La propiedad estudiada es una variable cuantitativa, medida en euros, que representa la valoración económica asignada a cada futbolista. Se trata de una variable cuantitativa cuya distribución puede analizarse mediante medidas como la media y la mediana, así como mediante el estudio de proporciones.
A partir de esta variable, se pretende comparar el valor de mercado de ambas poblaciones y estudiar si existen diferencias estadísticamente significativas entre ellas.




2.2 Muestras y origen de los datos
Los datos utilizados en este estudio proceden del conjunto de datos empleado en la práctica PL1, que contiene información sobre el valor de mercado de distintos futbolistas. Para la realización de la PL2 se ha mantenido la misma variable estadística y se han organizado los datos en dos grupos, correspondientes a las posiciones de defensa y mediocentro.
El conjunto de datos está formado por 69 futbolistas: 35 defensas y 34 mediocentros. Estos dos grupos constituyen las muestras grandes utilizadas en el análisis, ya que ambos cuentan con más de 30 observaciones. Las conclusiones obtenidas se referirán a las poblaciones de interés a partir de los datos disponibles, teniendo en cuenta las limitaciones derivadas del tamaño y del procedimiento de selección de las muestras.
Además, se seleccionaron muestras pequeñas de 20 futbolistas para cada grupo, siguiendo el procedimiento utilizado en la práctica 11. La selección se realizó de forma aleatoria, fijando una semilla de 123 para facilitar la reproducibilidad de los resultados.
En todos los casos, la variable analizada es el valor de mercado de cada futbolista, expresado en euros.
Los datos analizados se organizan en dos grupos de futbolistas, defensas y mediocentros, diferenciando entre las muestras grandes y las pequeñas utilizadas en el estudio. 
Tabla 1. Tamaño de las muestras utilizadas en el estudio 
Grupo de futbolistas
Muestra grande
Muestra pequeña
Defensas
35
20
Mediocentros
34
20
Total
69
40



2.3. Normalidad de los datos
Se ha comprobado la normalidad de los datos correspondientes a las muestras pequeñas de defensas y mediocentros, ambas formadas por 20 observaciones. Para ello, se ha utilizado el test de Shapiro-Wilk, que permite evaluar si los datos de una muestra proceden de una distribución normal.
Se ha establecido un nivel de significación del 5 % (α = 0,05). En esta prueba, la hipótesis nula considera que los datos siguen una distribución normal, mientras que la hipótesis alternativa establece que no siguen dicha distribución.
En el caso de las muestras grandes, formadas por más de 30 observaciones cada una, no se considera necesario comprobar la normalidad para los contrastes paramétricos, de acuerdo con el Teorema Central del Límite.
Los resultados de las pruebas de normalidad se presentan en el apartado 3.1.

2.4. Homogeneidad de las varianzas
Dado que el cálculo del intervalo de confianza para la diferencia de medias poblacionales y el contraste de hipótesis correspondiente, cuando se utilizan muestras pequeñas, depende de si las varianzas de las dos poblaciones pueden considerarse iguales o no, se ha realizado una comprobación de la homogeneidad de las varianzas.
Para ello, se han utilizado las muestras pequeñas de defensas y mediocentros, ambas de 20 observaciones, y se ha aplicado el test de Levene, que permite comprobar si las varianzas de ambos grupos pueden considerarse homogéneas.
Se ha establecido un nivel de significación del 5 % (α = 0,05). Los resultados de esta prueba se presentan en el apartado 3.2.

2.5. Hipótesis
La investigación pretende comprobar si existen diferencias estadísticamente significativas entre el valor de mercado de los defensas y el de los mediocentros. Para ello, se plantean las siguientes hipótesis:
1. Hipótesis sobre la diferencia de medias
Se pretende comprobar si existe una diferencia significativa entre la media del valor de mercado de los defensas y la media del valor de mercado de los mediocentros.
H₀: μD = μM
Hₐ: μD ≠ μM


2. Hipótesis sobre la comparación de distribuciones
Se pretende comprobar si existen diferencias entre las distribuciones del valor de mercado de los defensas y los mediocentros mediante un contraste no paramétrico para dos muestras independientes.
H₀: Las distribuciones del valor de mercado de defensas y mediocentros son iguales.
Hₐ: Las distribuciones del valor de mercado de defensas y mediocentros son diferentes.

3. Hipótesis sobre la diferencia de proporciones
Se pretende comprobar si existe una diferencia significativa entre la proporción de defensas y la proporción de mediocentros cuyo valor de mercado es igual o superior a 10.000.000 de euros.
H₀: pD = pM
Hₐ: pD ≠ pM
Donde D representa a los defensas y M a los mediocentros; μD y μM representan las medias poblacionales de cada grupo, y pD y pM representan sus respectivas proporciones poblacionales.

2.6. Herramientas
Para el tratamiento y análisis de los datos se ha utilizado RStudio para Windows, junto con diferentes paquetes y funciones del lenguaje R.
Se han empleado los siguientes paquetes:
BSDA: para utilizar la función z.test() en el cálculo de intervalos de confianza y contrastes de hipótesis sobre muestras grandes.
car: para realizar el test de Levene, utilizado en la comprobación de la homogeneidad de las varianzas, y obtener los diagramas Q-Q para el análisis de normalidad.
ggplot2: para elaborar los gráficos necesarios para representar visualmente los resultados del estudio.
Además, se han utilizado funciones propias de R para realizar los cálculos estadísticos y gestionar las muestras.
3. Resultados
3.1. Normalidad de los datos (muestras pequeñas)
Se ha realizado una comprobación visual de la normalidad de las dos muestras pequeñas, correspondientes a los defensas y mediocentros, obteniendo los histogramas de la figura 1, en los que se observa una distribución asimétrica, con una concentración de valores en los intervalos inferiores y una cola hacia los valores más elevados.
Figura 1. Histogramas del valor de mercado de las muestras pequeñas de defensas y mediocentros. 
También se han obtenido los diagramas Q-Q, con región de aceptación del 95 %, que se representan en la figura 2.

Figura 2. Diagramas Q-Q de las muestras pequeñas de defensas y mediocentros.



En la tabla 2 se muestran los resultados de los test de normalidad realizados para cada una de las muestras mediante el contraste de Shapiro-Wilk.
Tabla 2. Test de normalidad realizados 
Test de normalidad 
Muestra pequeña: defensas 
Muestra pequeña: mediocentros 
Shapiro-Wilk (p-valor) 
0,0004084 
0,001438 

Los resultados obtenidos muestran un p-valor de 0,0004084 para los defensas y de 0,001438 para los mediocentros. En ambos casos, los p-valores son inferiores al nivel de significación de 0,05. Por tanto, se rechaza la hipótesis de normalidad y se concluye que ninguna de las dos muestras presenta una distribución normal.
3.2. Análisis de homogeneidad de varianzas (muestras pequeñas)
Para comprobar si las varianzas de las poblaciones de defensas y mediocentros pueden considerarse iguales, se ha aplicado el test de Levene a las dos muestras pequeñas, formadas por 20 observaciones cada una.
Se ha establecido un nivel de significación del 5 % (α = 0,05). En la tabla 3 se muestran los resultados obtenidos mediante este contraste.
Los resultados presentan un estadístico F de 0,8824 y un p-valor de 0,3535. Como el p-valor es superior al nivel de significación de 0,05, no se rechaza la hipótesis nula de igualdad de varianzas.
Por tanto, se considera que las varianzas de ambas poblaciones son homogéneas, lo que permite asumir igualdad de varianzas en los procedimientos posteriores que utilicen las muestras pequeñas.
Tabla 3. Resultados del test de Levene para las muestras pequeñas
Test de homogeneidad 
Valor 
Test de Levene (F) 
0,8824 
Grados de libertad (grupo) 
1
Grados de libertad (residuales) 
38 
p-valor 
0,3535 


3.3. Intervalos de confianza
3.3.1. Intervalos de confianza para medias poblacionales
Se han calculado intervalos de confianza del 95 % para estimar las medias poblacionales del valor de mercado de los defensas y los mediocentros. Para ello, se han utilizado tanto las muestras grandes como las muestras pequeñas de cada grupo.
En la tabla 4 se presentan los intervalos de confianza obtenidos para las cuatro muestras analizadas.
Tabla 4. Intervalos de confianza del 95 % para las medias poblacionales
Grupo 
Tamaño de muestra 
Intervalo de confianza (95 %) 
Defensas (grande) 
35
[4.611.262 €, 10.138.429 €] 
Mediocentros (grande) 
34
[4.951.174 €, 10.061.110 €] 
Defensas (pequeña) 
20
[3.658.197 €, 11.506.504 €] 
Mediocentros (pequeña) 
20
[3.064.001 €, 8.513.767 €] 



Figura 3. Intervalos de confianza del 95 % para las medias poblacionales de defensas y mediocentros.

3.3.2. Intervalos de confianza para la diferencia de medias poblacionales
Se han calculado intervalos de confianza del 95 % para estimar la diferencia entre las medias poblacionales del valor de mercado de los defensas y los mediocentros. Para ello, se han utilizado las muestras grandes y las muestras pequeñas de ambos grupos.
La diferencia de medias se ha calculado restando la media de los mediocentros a la media de los defensas. En la tabla 5 se presentan las diferencias de medias muestrales y los intervalos de confianza obtenidos para cada tamaño de muestra.
Tabla 5. Intervalos de confianza del 95 % para la diferencia de medias
Medida 
Muestras grandes 
Muestras pequeñas 
Tamaño de las muestras 
D = 35; M = 34 
D = 20; M = 20
Diferencia de medias muestrales (D − M) 
−131.296,30 € 
1.793.467 € 
Intervalo de confianza del 95 % 
[−3.894.972 €, 3.632.380 €] 
[−2.827.325 €, 6.414.259 €] 

A continuación, se representan gráficamente los intervalos de confianza para facilitar su comparación.
Figura 4. Intervalos de confianza del 95 % para la diferencia de medias según el tamaño de la muestra. 
3.3.3. Intervalos de confianza para proporciones (muestras grandes)
En este apartado se han calculado intervalos de confianza del 95 % para estimar las proporciones poblacionales de defensas y mediocentros cuyo valor de mercado es igual o superior a 10.000.000 €.
Para realizar los cálculos se han utilizado exclusivamente las muestras grandes, formadas por 35 defensas y 34 mediocentros. La proporción muestral se ha obtenido dividiendo el número de futbolistas que cumplen la condición entre el tamaño de la muestra correspondiente.
El cálculo de los intervalos de confianza se ha realizado mediante el método de Wald, siguiendo el procedimiento descrito en la práctica 11 para muestras grandes.
En la tabla 6 se presentan las proporciones muestrales y los intervalos de confianza del 95 % obtenidos para ambos grupos.
Tabla 6. Intervalos de confianza del 95 % para las proporciones poblacionales
Medida
Defensas
Mediocentros
Tamaño de la muestra
35
34
Nº >= 10.000.000€
11
10
Proporción muestral
0,3143 
0,2941 
Intervalo de confianza del 95 % 
[0,1605; 0,4681] 
[0,1410; 0,4473] 










A continuación, se representan gráficamente los intervalos de confianza para facilitar la visualización de las estimaciones de las proporciones poblacionales.

Figura 5. Intervalos de confianza del 95 % para las proporciones poblacionales de defensas y mediocentros.

3.3.4. Intervalo de confianza para la diferencia de proporciones (muestras grandes)
En este apartado se ha calculado un intervalo de confianza del 95 % para estimar la diferencia entre las proporciones poblacionales de defensas y mediocentros cuyo valor de mercado es igual o superior a 10.000.000 €.
Para ello, se han utilizado las muestras grandes de ambos grupos, formadas por 35 defensas y 34 mediocentros. La diferencia de proporciones se ha calculado restando la proporción de mediocentros a la proporción de defensas.
El intervalo de confianza se ha obtenido mediante el método de Wald para la diferencia de proporciones, siguiendo el procedimiento de la práctica 11.
En la tabla 7 se muestran las proporciones muestrales, la diferencia observada y los límites del intervalo de confianza del 95 %.


Tabla 7. Intervalo de confianza del 95 % para la diferencia de proporciones
Medida 
Resultado 
Tamaño de las muestras 
D = 35; M = 34 
Proporción de defensas 
0,3143 
Proporción de mediocentros 
0,2941 
Diferencia de proporciones (D − M) 
0,0202 
Intervalo de confianza del 95 % 
[−0,1969; 0,2372] 




A continuación, se representa gráficamente el intervalo de confianza de la diferencia de proporciones, tomando como referencia el valor cero, que indica la ausencia de diferencia entre ambas proporciones.

Figura 6. Intervalo de confianza del 95 % para la diferencia de proporciones entre defensas y mediocentros.

3.4.1. Contraste de hipótesis sobre la diferencia de medias poblacionales
En este apartado se ha realizado un contraste de hipótesis para comprobar si existen diferencias estadísticamente significativas entre las medias poblacionales del valor de mercado de los defensas y los mediocentros.
Se han planteado las siguientes hipótesis:
H₀: μD = μM
Hₐ: μD ≠ μM
Se ha establecido un nivel de significación del 5 % (α = 0,05). El contraste se ha realizado tanto con las muestras grandes como con las muestras pequeñas.
Para las muestras grandes se ha utilizado el estadístico Z, mientras que para las muestras pequeñas se ha aplicado el estadístico t de Student, considerando varianzas iguales, de acuerdo con el resultado del test de Levene presentado en el apartado 3.2.
Los resultados obtenidos se recogen en la tabla 8.
Tabla 8. Contraste de hipótesis sobre la diferencia de medias poblacionales

Elemento 
Muestras grandes 
Muestras pequeñas 
Tamaño de las muestras 
D = 35; M = 34 
D = 20; M = 20 
Hipótesis nula (H₀) 
μD = μM 
μD = μM 
Hipótesis alternativa (Hₐ) 
μD ≠ μM 
μD ≠ μM 
Estadístico observado 
Z₀ = −0,0684 
t₀ = 0,7857 
Región de aceptación 
(−1,96; 1,96) 
(−2,024; 2,024) 
p-valor 
0,9455 
0,4369 
Decisión 
No se rechaza H₀ 
No se rechaza H₀ 





Interpretación del contraste de hipótesis
En las muestras grandes se ha obtenido un estadístico de contraste Z = −0,068374 y un p-valor de 0,9455. Como este último es superior al nivel de significación establecido (α = 0,05), no se rechaza la hipótesis nula.
En las muestras pequeñas se ha obtenido un estadístico t = 0,78573, con 38 grados de libertad, y un p-valor de 0,4369. Al ser también superior a 0,05, no se rechaza la hipótesis nula.
Por tanto, en ninguno de los dos casos se obtiene evidencia estadística suficiente para afirmar que exista una diferencia entre las medias poblacionales del valor de mercado de defensas y mediocentros.
Consideración sobre las muestras pequeñas
En el apartado 3.1 se comprobó que las muestras pequeñas no siguen una distribución normal según el test de Shapiro-Wilk. Por ello, los resultados del contraste t de Student deben interpretarse con prudencia, teniendo en cuenta esta limitación en la aplicación del procedimiento paramétrico. La homogeneidad de las varianzas sí quedó respaldada por el test de Levene, cuyo p-valor fue superior al nivel de significación del 5 %.
3.4.2. Contraste no paramétrico de Wilcoxon-Mann-Whitney para dos muestras independientes
En este apartado se ha realizado un contraste no paramétrico de Wilcoxon-Mann-Whitney para dos muestras independientes, con el objetivo de comprobar si existen diferencias entre las distribuciones del valor de mercado de defensas y mediocentros.
Se han planteado las siguientes hipótesis:
H₀: Las distribuciones del valor de mercado de defensas y mediocentros son iguales.
Hₐ: Las distribuciones del valor de mercado de defensas y mediocentros son diferentes.
Se ha establecido un nivel de significación del 5 % (α = 0,05). El contraste se ha aplicado tanto a las muestras grandes como a las pequeñas.
Los resultados obtenidos se presentan en la tabla 9.


Tabla 9. Contraste de Wilcoxon-Mann-Whitney para dos muestras independientes 
Elemento 
Muestras grandes 
Muestras pequeñas 
Tamaño de las muestras 
D = 35; M = 34 
D = 20; M = 20 
Hipótesis nula (H₀) 
Distribuciones iguales 
Distribuciones iguales 
Hipótesis alternativa (Hₐ) 
Distribuciones diferentes 
Distribuciones diferentes 
Mediana de defensas 
3.000.000 € 
3.500.000 € 
Mediana de mediocentros 
5.500.000 € 
3.400.000 € 
Estadístico W 
553 
210,5 
Valor observado del estadístico de contraste (calculado manualmente)
−0,4981 
0,2705 
p-valor 
0,6182 
0,7866 
Decisión 
No se rechaza H₀ 
No se rechaza H₀ 

Justificación del cálculo del estadístico observado
El estadístico Z se ha calculado manualmente a partir del estadístico de Mann-Whitney obtenido en RStudio, utilizando la aproximación normal y la corrección de continuidad. Este cálculo proporciona una aproximación del estadístico normalizado. Los p-valores presentados en la tabla corresponden a los resultados obtenidos mediante la función wilcox.test() de RStudio.
Los valores obtenidos son Z = −0,4981 para las muestras grandes y Z = 0,2705 para las muestras pequeñas.
En ambos casos, los p-valores son superiores al nivel de significación establecido (α = 0,05), por lo que no se rechaza la hipótesis nula. Por tanto, no se ha encontrado evidencia estadística suficiente para afirmar que las distribuciones del valor de mercado de defensas y mediocentros sean diferentes.
Interpretación del contraste de hipótesis
En las muestras grandes se ha obtenido un estadístico W = 553 y un p-valor de 0,6182. Como este último es superior al nivel de significación establecido (α = 0,05), no se rechaza la hipótesis nula.
En las muestras pequeñas se ha obtenido un estadístico W = 210,5 y un p-valor de 0,7866. Al ser también superior a 0,05, no se rechaza la hipótesis nula.
Por tanto, en ninguno de los dos casos se obtiene evidencia estadística suficiente para afirmar que existan diferencias entre las distribuciones del valor de mercado de defensas y mediocentros.
3.4.3. Contraste de hipótesis sobre la diferencia de proporciones poblacionales
En este apartado se ha realizado un contraste de hipótesis para comprobar si existen diferencias estadísticamente significativas entre las proporciones poblacionales de defensas y mediocentros cuyo valor de mercado es igual o superior a 10.000.000 €.
Se han planteado las siguientes hipótesis:
H₀: pD = pM
Hₐ: pD ≠ pM
Se ha establecido un nivel de significación del 5 % (α = 0,05). Para realizar el contraste se han utilizado las muestras grandes, formadas por 35 defensas y 34 mediocentros.
Los resultados del contraste se presentan en la tabla 10.
Tabla 10. Contraste de hipótesis sobre la diferencia de proporciones poblacionales

Elemento 
Resultado 
Hipótesis nula (H₀) 
pD = pM 
Hipótesis alternativa (Hₐ) 
pD ≠ pM 
Proporción de defensas 
0,3143 
Proporción de mediocentros 
0,2941 
Estadístico observado 
Z₀ = 0,1820 
Región de aceptación 
(−1,96; 1,96) 
p-valor 
0,8556 
Decisión 
No se rechaza H₀ 


El contraste ha proporcionado un estadístico Z = 0,1820 y un p-valor de 0,8556. Como el p-valor es superior al nivel de significación establecido (α = 0,05), no se rechaza la hipótesis nula.
Por tanto, no se obtiene evidencia estadística suficiente para afirmar que exista una diferencia entre las proporciones poblacionales de defensas y mediocentros cuyo valor de mercado es igual o superior a 10.000.000 €.
4. Análisis
4.1. Diferencia de medias poblacionales
La comparación de las medias poblacionales de los valores de mercado de defensas y mediocentros se ha realizado mediante contrastes de hipótesis, utilizando tanto las muestras grandes como las muestras pequeñas.
En el contraste con muestras grandes, el estadístico observado fue (Z=-0,0684), con un p-valor de 0,9455. La diferencia entre las medias muestrales fue de −131.296,3 €. En el contraste con muestras pequeñas, se obtuvo un estadístico (t=0,7857), con 38 grados de libertad y un p-valor de 0,4369. En este segundo caso, la diferencia entre las medias muestrales fue de 1.793.467 €.
En ambos contrastes, los p-valores son superiores al nivel de significación establecido (α = 0,05), por lo que no se rechaza la hipótesis nula de igualdad de medias. Los resultados no proporcionan evidencia estadística suficiente para afirmar que exista una diferencia entre los valores medios de mercado de ambas posiciones.
Estos resultados indican que, aunque las medias muestrales presentan diferencias numéricas, estas no han resultado estadísticamente significativas con los datos analizados. Por tanto, no se puede afirmar que las medias poblacionales de defensas y mediocentros sean diferentes.
4.2. Comparación de las distribuciones del valor de mercado
Para analizar las posibles diferencias entre las distribuciones del valor de mercado de defensas y mediocentros, se ha utilizado el contraste no paramétrico de Wilcoxon-Mann-Whitney para dos muestras independientes.
En las muestras grandes, la mediana del valor de mercado de los defensas fue de 3.000.000 €, mientras que la de los mediocentros fue de 5.500.000 €. El contraste obtuvo un estadístico W = 553 y un p-valor de 0,6182.
En las muestras pequeñas, las medianas fueron de 3.500.000 € para los defensas y 3.400.000 € para los mediocentros. En este caso, el estadístico fue W = 210,5 y el p-valor de 0,7866.
En ambos contrastes, los p-valores son superiores al nivel de significación de 0,05. Por tanto, no se rechaza la hipótesis nula. No se ha encontrado evidencia estadística suficiente para afirmar que las distribuciones del valor de mercado de ambas posiciones sean diferentes.
Aunque las medianas muestrales presentan diferencias numéricas, estas no han resultado estadísticamente significativas. Por ello, las diferencias descriptivas deben interpretarse con prudencia.
4.3. Diferencia de proporciones poblacionales
Para comparar las proporciones poblacionales de defensas y mediocentros cuyo valor de mercado es igual o superior a 10.000.000 €, se ha calculado un intervalo de confianza del 95 % para la diferencia de proporciones y se ha realizado un contraste de hipótesis bilateral.
La proporción muestral de defensas que cumplen esta condición es del 31,43 %, mientras que en los mediocentros es del 29,41 %. La diferencia entre ambas proporciones muestrales es de 0,0202, equivalente a aproximadamente 2,02 puntos porcentuales.
El intervalo de confianza del 95 % para la diferencia de proporciones es [−0,1969; 0,2372], expresado en escala decimal. En términos porcentuales, corresponde a [−19,69 %; 23,72 %]. Este intervalo contiene el valor cero, por lo que no permite afirmar que exista una diferencia estadísticamente significativa entre las proporciones poblacionales.
El contraste de hipótesis obtuvo un estadístico observado (Z=0,1820) y un p-valor de 0,8556. Al ser este último superior al nivel de significación de 0,05, no se rechaza la hipótesis nula de igualdad de proporciones.
En consecuencia, no se ha encontrado evidencia estadística suficiente para afirmar que la proporción de futbolistas con un valor de mercado igual o superior a 10 millones de euros sea diferente entre defensas y mediocentros.
5. Conclusiones
A partir del análisis realizado, no se han encontrado diferencias estadísticamente significativas entre defensas y mediocentros en relación con el valor de mercado estudiado. Esta conclusión se mantiene al comparar las medias, las medianas y la proporción de jugadores cuyo valor alcanza o supera los 10 millones de euros.
En primer lugar, los contrastes de medias no han permitido rechazar la hipótesis de igualdad entre ambos grupos. Aunque las medias muestrales presentan diferencias numéricas, estas no han resultado estadísticamente significativas. Por tanto, los datos analizados no proporcionan evidencia suficiente para afirmar que exista una diferencia entre las medias poblacionales.
Por otro lado, el análisis mediante el contraste no paramétrico de Wilcoxon-Mann-Whitney ha ofrecido un resultado similar. A pesar de que las medianas muestrales presentan diferencias numéricas, los contrastes realizados no han proporcionado evidencia estadística suficiente para afirmar que las distribuciones del valor de mercado de ambas posiciones sean diferentes.
En cuanto a las proporciones, el porcentaje de defensas con un valor de mercado igual o superior a 10 millones de euros ha sido ligeramente mayor que el de mediocentros. Sin embargo, la diferencia observada ha sido reducida, el intervalo de confianza incluye el valor cero y el contraste de hipótesis no ha permitido rechazar la igualdad de proporciones.
En conjunto, los resultados obtenidos no aportan evidencia estadística suficiente para afirmar que la posición de defensa o mediocentro esté relacionada con diferencias significativas en el valor de mercado analizado. No obstante, esta conclusión debe interpretarse con prudencia, ya que la ausencia de significación estadística no demuestra que ambos grupos sean exactamente iguales, sino que los datos disponibles no permiten acreditar una diferencia.
Finalmente, la realización de esta práctica ha permitido aplicar distintos procedimientos de inferencia estadística a un conjunto de datos reales, comprobando la importancia de seleccionar el método adecuado en función de las características de las muestras. Asimismo, el uso conjunto de intervalos de confianza y contrastes de hipótesis ha facilitado una interpretación más completa de los resultados, tanto desde el punto de vista estadístico como en relación con el contexto del estudio.
6. Referencias
Material docente de la asignatura. Prácticas realizadas en clase. Material docente de la asignatura. 
Principal: PL2 y P11: Enunciado e instrucciones de elaboración del informe.
Código y programa de RStudio. 
Archivo de datos: PL1_futbol_datos_reales_DiegoAlonsoFdez.csv. 
Enlace de los datos: https://www.kaggle.com/datasets/mominullptr/fifa-world-cup-2026-dataset 

## 6. Representación gráfica

### Figura 1. Histograma de defensas
![Histograma de defensas](figura1_histograma_defensas.png)

### Figura 2. Histograma de mediocentros
![Histograma de mediocentros](figura2_histograma_mediocentros.png)

### Figura 3. Diagrama Q-Q de defensas
![Diagrama Q-Q de defensas](figura3_qq_defensas.png)

### Figura 4. Diagrama Q-Q de mediocentros
![Diagrama Q-Q de mediocentros](figura4_qq_mediocentros.png)

### Figura 5. Intervalos de confianza de las medias
![Intervalos de confianza de las medias](figura5_intervalos_medias.png)

### Figura 6. Intervalos de confianza de la diferencia de medias
![Intervalos de confianza de la diferencia de medias](figura6_intervalos_diferencia_medias.png)

### Figura 7. Intervalos de confianza de las proporciones
![Intervalos de confianza de las proporciones](figura7_intervalos_proporciones.png)

### Figura 8. Intervalo de confianza de la diferencia de proporciones
![Intervalo de confianza de la diferencia de proporciones](figura8_intervalo_diferencia_proporciones.png)
