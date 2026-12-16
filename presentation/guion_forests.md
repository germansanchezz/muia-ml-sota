# Random forest y rotation forest · Guion de 7 minutos

Chen Yue Shan · Machine Learning · UPM

Duración objetivo de 6 minutos y 30 segundos, con 30 segundos de margen. Las indicaciones entre corchetes son para ti y no debes leerlas en voz alta.

Hilo conductor: aleatorización → limitaciones de los cortes → rotaciones → evidencia experimental → limitaciones del PCA → transformaciones supervisadas → problemas abiertos.

## Diapositiva 9 · Portada · 15 s

Con el *bagging* cambiamos los ejemplos que ve cada árbol. Pero ¿qué pasa si, aun así, todos eligen la misma variable y pasan por alto la misma señal?

## Diapositiva 10 · ¿Por qué funciona random forest? · 1 min 40 s

Ahí entra *random forest*. En cada nodo, el parámetro *m-try* limita cuántas variables se ofrecen al árbol.

Ahora bien, ¿hasta qué punto entendemos realmente por qué funciona?

*[Señala el recuadro.]*

La revisión de Scornet y Hooker de 2026 señala que gran parte de la teoría existente estudia versiones simplificadas del algoritmo.

**Un trabajo reciente de Chetverikov muestra precisamente las consecuencias de estas limitaciones.** En regresión con una sola variable, bootstrap y tamaño mínimo de nodo fijo, demuestra que el bosque puede ser inconsistente.

Es decir, aumentar el número de árboles estabiliza la predicción, pero no garantiza que aprendamos la función verdadera al aumentar los datos.

*[Señala la tabla.]*

Otra cuestión abierta es por qué ayuda seleccionar variables aleatoriamente.

Mentch y Zhou lo explican mediante la regularización implícita. Al reducir las variables disponibles, disminuyen los grados de libertad, lo que resulta especialmente beneficioso cuando hay mucho ruido.

**Sin embargo, esta explicación deja una pregunta abierta. ¿Por qué también funciona cuando la relación señal-ruido es alta?**

Liu y Mazumder muestran que la aleatorización también puede reducir el sesgo, permitiendo descubrir señales que el *bagging* pasa por alto.

Ambas explicaciones son complementarias y ayudan a entender la importancia práctica de *m-try*. Según Probst, ajustarlo individualmente mejora el AUC en 0,006, frente a 0,010 ajustando todos los hiperparámetros.

⏱ Acumulado: 1:55

## Diapositiva 11 · Rotation forest y geometría de los cortes · 1 min 5 s

Hasta aquí hemos hablado de cómo seleccionar mejores variables. Pero ¿qué ocurre cuando las variables relevantes se encuentran y, aun así, la forma del corte limita al árbol?

*[Señala el dibujo.]*

Por ejemplo, ante una frontera diagonal, random forest necesita construir esta escalera de cortes. Si rotamos adecuadamente los ejes, podemos resolverlo con uno solo.

Esta es la motivación de rotation forest, propuesto por Rodríguez en 2006.

Cada árbol utiliza agrupaciones aleatorias de variables, aplica PCA por bloques conservando todas las componentes y se entrena con todos los datos rotados.

**A partir de esta idea surge otra cuestión. ¿Cuál es la mejor manera de transformar el espacio?**

Tomita propone SPORF, que utiliza proyecciones dispersas en cada nodo. En 105 conjuntos supera a random forest, XGBoost y las rotaciones densas, mostrando la importancia de evitar la incorporación de variables irrelevantes.

⏱ Acumulado: 3:00

## Diapositiva 12 · Evidencia experimental · 1 min 25 s

Pero ¿hasta qué punto estas transformaciones mejoran realmente el rendimiento?

El trabajo original de Rodríguez obtiene mejores resultados que random forest y AdaBoost en 33 conjuntos, aunque utiliza únicamente diez árboles.

**Esto plantea si la ventaja se mantiene frente a competidores ajustados y en evaluaciones más exhaustivas.**

Bagnall aborda esta cuestión en 2020. En 39 conjuntos con variables continuas, rotation forest supera a sus competidores ajustados en error, AUC y log-verosimilitud negativa, aunque no encuentra una ventaja significativa en error balanceado.

*[Señala la ablación.]*

Lo especialmente interesante de este trabajo es que también intenta identificar de dónde procede la mejora.

Las variantes sin PCA alcanzan entre un 80 y un 85 % de acierto, mientras que las cuatro variantes con PCA rondan el 87 %.

**Esto sugiere que buena parte de la mejora procede del PCA, pero deja abierta la importancia de utilizar bloques.**

La contrapartida es el coste computacional, que en los problemas más lentos alcanza una media de 11,6 veces el tiempo de random forest, con 200 y 500 árboles respectivamente.

Esta limitación de escalabilidad se aborda en el trabajo de Juez-Gil mediante Spark. Por otra parte, Ramírez-Sanz extiende el método al aprendizaje semisupervisado, aunque sin mejoras globales significativas.

⏱ Acumulado: 4:25

## Diapositiva 13 · JARF y el papel del PCA · 1 min 20 s

**Si el PCA explica buena parte de la mejora observada por Bagnall, ¿bastaría con aplicarlo una sola vez antes de entrenar random forest?**

*[Señala las dos filas inferiores del gráfico.]*

Curiosamente, en el trabajo de Rauniyar de 2026 ocurre lo contrario. El kappa disminuye de 0,704 a 0,692.

Una posible explicación es que Bagnall recalcula el PCA para cada árbol, mientras que aquí se utiliza una transformación común. Sin embargo, las diferencias entre protocolos impiden aislar este efecto.

Además, el PCA presenta una limitación fundamental. Maximiza la varianza, pero esas direcciones pueden no ser las mejores para separar las clases.

**JARF aborda precisamente esta cuestión mediante una transformación supervisada**, aprendida a partir de los gradientes de un random forest previo.

En clasificación alcanza un kappa medio de 0,81, frente a valores próximos a 0,71 de sus competidores.

En regresión, proporciona una garantía teórica bajo determinadas hipótesis, cuya tasa depende de la dimensión intrínseca *r*.

Los resultados son prometedores, aunque la comparación principal incluye únicamente 15 conjuntos de clasificación y carece de contrastes estadísticos.

⏱ Acumulado: 5:45

## Diapositiva 14 · Conclusiones y líneas futuras · 45 s

En conjunto, la literatura muestra dos estrategias para mejorar los bosques de árboles. Random forest introduce diversidad mediante la selección aleatoria de variables y rotation forest mediante la transformación del espacio.

Random forest sigue siendo competitivo con poco ajuste, aunque ocupa el puesto 37 de 44 en TabArena con su configuración por defecto.

Rotation forest presenta buenos resultados con variables continuas, pero tiene un coste mayor y está ausente de esta comparativa.

**De esta revisión se desprenden tres preguntas abiertas.**

- ¿Hasta dónde llega la teoría para explicar los algoritmos originales?
- ¿En qué condiciones compensa transformar el espacio?
- ¿Siguen siendo competitivos frente a métodos modernos de *gradient boosting* bajo un protocolo común?

Y esta última pregunta nos lleva al siguiente bloque de la presentación.

⏱ Acumulado objetivo: 6:30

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
| 10 · Random forest | 1:40 | 1:55 |
| 11 · Rotation forest | 1:05 | 3:00 |
| 12 · Evidencia experimental | 1:25 | 4:25 |
| 13 · JARF | 1:20 | 5:45 |
| 14 · Conclusiones | 0:45 | 6:30 |
| Margen | 0:30 | 7:00 |

Los tiempos son orientativos hasta hacer un ensayo real. Si vas tarde, en la diapositiva 12 puedes omitir el último párrafo, sobre Juez-Gil y Ramírez-Sanz.
