# Random forest y rotation forest · Guion de exposición

Chen Yue Shan · Machine Learning · UPM

Duración objetivo de 6 minutos y 30 segundos, con 30 segundos de margen. Las indicaciones entre corchetes son para ti y no debes leerlas en voz alta.

## Diapositiva 9 · Portada · 15 s

Venimos del bagging. ¿Qué ganamos si, además de cambiar los datos que ve cada árbol, cambiamos las variables que puede usar o incluso los ejes sobre los que corta?

## Diapositiva 10 · ¿Por qué funciona random forest? · 1 min 30 s

*[Señala el recuadro.]*

En random forest, el parámetro m-try indica cuántas variables elegidas al azar puede considerar el árbol en cada nodo. ¿Por qué ayuda limitar esa elección?

Antes conviene distinguir dos ideas. Scornet y Hooker explican que buena parte de la teoría estudia versiones simplificadas. Un preprint de Chetverikov y sus colaboradores muestra que, en regresión con una sola variable, bootstrap y tamaño mínimo de nodo fijo, el bosque puede ser inconsistente.

Al aumentar el número de árboles, *B*, la predicción se estabiliza. Aun así, al aumentar el número de observaciones, *n*, esa predicción podría seguir lejos de la función real.

*[Señala las dos columnas.]*

Mentch y Zhou proponen que elegir menos variables reduce los grados de libertad y regulariza el modelo. Esto ayuda cuando la relación señal-ruido es baja.

Liu y Mazumder encuentran otra ventaja con una relación señal-ruido alta. Algunos árboles descubren señales que el bagging suele pasar por alto. Así puede reducirse también el sesgo.

Según la revisión de Probst, ajustar solo m-try mejora el AUC medio en seis milésimas. Ajustarlo todo lo mejora en una centésima.

⏱ Tiempo acumulado: 1:45

## Diapositiva 11 · Rotation forest y la forma del corte · 1 min 15 s

*[Señala primero la escalera y después la diagonal.]*

Ahora fijaos en esta frontera diagonal. Un árbol que solo corta por una variable cada vez necesita una escalera de cortes para aproximarla. Si giramos los ejes en la dirección adecuada, basta uno.

Esa es la idea de rotation forest. Para cada árbol, se agrupan las variables al azar y se aplica un PCA por grupo sobre muestras de datos. Se conservan todas las componentes y se entrena el árbol con todos los ejemplos rotados.

El PCA busca máxima varianza, que puede no coincidir con la dirección que mejor separa las clases.

*[Señala la columna «Nivel».]*

La tabla muestra dónde cambia la dirección del corte. Rotation forest cambia los ejes por árbol. Las rotaciones densas mezclan muchas variables. SPORF combina pocas en cada nodo.

En 105 conjuntos, SPORF obtuvo mejores resultados globales que random forest, XGBoost y las rotaciones densas, sensibles a las variables de ruido.

⏱ Tiempo acumulado: 3:00

## Diapositiva 12 · Evidencia experimental de rotation forest · 1 min 25 s

*[Señala la tabla izquierda.]*

¿Compensa rotar? En el estudio original de Rodríguez, rotation forest superó a random forest y a AdaBoost en la comparación sobre 33 conjuntos.

El preprint de Bagnall comparó modelos ajustados en 39 conjuntos con variables continuas. Rotation forest destacó en error, AUC y log-verosimilitud negativa. En error balanceado, la ventaja no fue significativa.

Juez-Gil llevó el método a Spark, con hasta 11 millones de ejemplos. Ganó en cuatro de seis conjuntos frente a un random forest sin ajustar.

La variante semisupervisada de Ramírez-Sanz no mostró una mejora global significativa en 54 conjuntos.

*[Señala la fila de Random Forest y la de Rotation Forest de la tabla derecha.]*

Con 200 árboles, el acierto medio pasa del 85 % al 87 %. Las cuatro variantes con PCA rondan ese 87 %. Esto sugiere que el PCA explica buena parte de la mejora.

La contrapartida es el coste. Cuando rotation forest tardaba más de diez minutos, entrenar sus 200 árboles llevó de media 11,6 veces lo que tardó random forest con 500.

⏱ Tiempo acumulado: 4:25

## Diapositiva 13 · JARF y el papel del PCA · 1 min 20 s

En ICLR 2026, Rauniyar presentó JARF. Este método aprende una sola transformación supervisada para todo el bosque. Usa los gradientes estimados de un random forest previo, así que depende de lo bien que se estimen.

*[Señala el gráfico.]*

En 15 conjuntos de clasificación, JARF alcanza un kappa medio de 0,81. Esta medida corrige el acuerdo esperado por azar. Los demás métodos rondan el 0,71.

Son pocos conjuntos y la comparación principal carece de contrastes estadísticos.

*[Señala la fórmula.]*

En regresión, si bastan unas pocas direcciones relevantes y se estiman bien, el exponente de la cota de riesgo depende de su número, *r*. El total de variables, *p*, queda fuera del exponente.

*[Señala la última línea.]*

Volvamos al PCA. En este estudio, aplicar un solo PCA antes de entrenar el bosque empeoró el resultado de random forest. En Bagnall, aplicar un PCA global por árbol dio resultados similares al PCA por bloques.

Quizá importe variar los ejes entre árboles. Los estudios usan protocolos distintos y no permiten aislar ese efecto.

⏱ Tiempo acumulado: 5:45

## Diapositiva 14 · Conclusiones y líneas futuras · 45 s

Random forest funciona bien con poco ajuste, aunque por defecto quedó en el puesto 37 de 44 en TabArena, versión 0.1. Rotation forest destaca con variables continuas, pero cuesta más entrenarlo y TabArena no lo evaluó.

Quedan tres preguntas.

¿Qué explica el rendimiento de los algoritmos originales?

¿Cuándo compensa rotar si hay muchas variables irrelevantes o categóricas?

Y, con las mismas condiciones de evaluación, ¿cómo quedaría rotation forest frente a un gradient boosting bien ajustado?

Con esa pregunta pasamos al boosting.

⏱ Tiempo acumulado: 6:30

## Posibles preguntas del profesor

Esta parte queda fuera de los siete minutos.

**1. ¿Qué es la relación señal-ruido?**
Compara cuánto varía la señal que intentamos aprender con cuánto varía el ruido. Si domina el ruido, es baja.

**2. ¿Por qué aumentar *B* no garantiza la consistencia?**
Con la misma muestra, añadir árboles estabiliza el promedio. La consistencia pregunta qué ocurre al disponer de más observaciones. El contraejemplo presentado se refiere a regresión con una variable, cortes CART, bootstrap y tamaño mínimo de nodo fijo.

**3. ¿Para qué se usa el error fuera de bolsa (OOB)?**
Para cada observación, se predice usando los árboles que no la incluyeron en su muestra de entrenamiento. La memoria recoge que tuneRanger emplea ese error para ajustar hiperparámetros. En 39 conjuntos, el error medio pasó de 0,105 a 0,092.

**4. ¿Por qué conservar todas las componentes del PCA?**
Para cambiar los ejes sin reducir la dimensión. En cada bloque, el PCA se calcula con una muestra de ejemplos de clases seleccionadas al azar. Después se aplica la transformación a todos los ejemplos para entrenar el árbol.

**5. ¿Cómo interpretar el dibujo de la escalera?**
RF puede preguntar si una variable supera un umbral. Un corte oblicuo puede preguntar si la suma de dos variables supera ese umbral. Para una frontera diagonal bien alineada, eso ahorra varios cortes.

**6. ¿Por qué los resultados del PCA parecen distintos?**
En el estudio de JARF, el kappa de RF baja de 0,704 a 0,692 con un PCA único. En Bagnall se estima un PCA global por árbol tras el muestreo. No se detectó una ventaja significativa de RotF sobre esas variantes. Cambian también las métricas y los conjuntos.

**7. ¿La cota de JARF explica la ventaja en el gráfico?**
La cota se refiere a regresión bajo ciertas hipótesis. El gráfico compara resultados de clasificación. Tampoco se puede atribuir esa garantía al PCA por bloques de RotF.

**8. ¿Gana rotation forest a XGBoost?**
En los datos continuos de Bagnall obtiene ventaja en error, AUC y log-verosimilitud negativa. En la tabla de JARF, el kappa medio es 0,715 frente a 0,709. Esa pequeña diferencia por sí sola no demuestra superioridad.

**9. ¿Qué pasa con las variables categóricas?**
En la comparación de Tomita, con codificación one-hot las rotaciones densas quedaron por debajo de RF. SPORF evitó esa desventaja en esa comparación.

**10. ¿Qué significa el puesto en TabArena?**
Corresponde a RF por defecto en la versión 0.1. La comparativa incluye 51 conjuntos. En su escala Elo, RF por defecto fija la referencia en 1000 puntos y la versión ajustada y combinada alcanza 1197. RotF quedó fuera de esa evaluación.

## Control del tiempo durante el ensayo

| Diapositiva | Duración | Acumulado |
|---|---:|---:|
| 9 · Portada | 0:15 | 0:15 |
| 10 · Random forest | 1:30 | 1:45 |
| 11 · Rotation forest | 1:15 | 3:00 |
| 12 · Evidencia experimental | 1:25 | 4:25 |
| 13 · JARF | 1:20 | 5:45 |
| 14 · Conclusiones | 0:45 | 6:30 |
| Margen | 0:30 | 7:00 |

Si vas tarde, en la diapositiva 12 puedes resumir los trabajos de Juez-Gil y Ramírez-Sanz en una sola frase:

> También se ha llevado a Spark y al aprendizaje semisupervisado, con resultados que dependen de la comparación.

Así ahorras aproximadamente 15 segundos sin eliminar ninguna línea de investigación.
