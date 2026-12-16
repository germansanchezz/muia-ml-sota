# Random Forest y Rotation Forest

**Guion oral · 7 minutos**  
Objetivo de ensayo de 6 min 35 s, con 25 s de margen para pausas y cambios de diapositiva. Las indicaciones en cursiva entre corchetes son para quien presenta.

## 9 · Portada | 0:00–0:15

Con el *bagging* cambiamos los ejemplos que recibe cada árbol. Pero si casi todos eligen la misma variable para el primer corte, ¿cómo conseguimos que exploren otras opciones?

## 10 · ¿Por qué funciona Random Forest? | 0:15–1:50

Random Forest añade un segundo sorteo. En cada nodo, el árbol solo puede elegir entre las variables seleccionadas al azar. El parámetro *mtry* indica cuántas se le ofrecen.

*[Señala el recuadro sobre consistencia.]*

¿Bastaría con añadir más árboles? Scornet y Hooker recuerdan que buena parte de la teoría estudia versiones simplificadas del algoritmo.

Chetverikov y sus colaboradores ilustran la diferencia entre estabilizarse y acertar. En un ejemplo de regresión con una variable, *bootstrap* y tamaño mínimo de nodo fijo, la predicción se estabiliza al añadir árboles, pero puede seguir lejos de la función real incluso cuando aumentan los datos.

*[Señala las dos columnas.]*

Entonces, ¿por qué ayuda el sorteo? Según Mentch y Zhou, limitar las opciones de cada corte reduce los grados de libertad. Eso regulariza el modelo y puede ayudar cuando hay mucho ruido.

¿Y cuando hay poco ruido? En un ejemplo de Liu y Mazumder, una variable domina casi todos los cortes. Otra solo importa para el 5 % de los casos. Cuando la primera queda fuera del sorteo, algunos árboles descubren la segunda. Así también puede reducirse el sesgo.

Ambos mecanismos pueden coexistir. Según la revisión de Probst, ajustar solo *mtry* mejora el AUC medio en seis milésimas, frente a una centésima al ajustarlo todo.

## 11 · Rotation Forest y la forma del corte | 1:50–3:00

¿Y si el árbol ya tiene las dos variables que necesita, pero lo que separa las clases es su suma?

*[Recorre la escalera y después señala la diagonal.]*

Con los ejes originales, el árbol pregunta por una variable cada vez. Necesita varios cortes para aproximar esta diagonal. Si un nuevo eje coincide con la dirección de la suma, basta un corte.

Esa es la idea de Rotation Forest. Para cada árbol, Rodríguez y sus colaboradores agrupan las variables al azar, aplican PCA a cada grupo sobre una muestra de ejemplos y conservan todas las componentes. Después entrenan el árbol con todos los ejemplos transformados.

*[Señala la columna «Nivel».]*

Rotation Forest cambia los ejes por árbol. SPORF puede cambiar de dirección en cada nodo combinando unas pocas variables. En 105 conjuntos, Tomita y sus colaboradores observaron que SPORF superaba a Random Forest, XGBoost y las rotaciones densas, especialmente sensibles al ruido.

## 12 · Evidencia experimental de Rotation Forest | 3:00–4:20

¿Compensa rotar los ejes? En 33 conjuntos, Rodríguez obtuvo mejores resultados que Random Forest y AdaBoost, aunque utilizó solo diez árboles. ¿Se mantiene la ventaja al ajustar también a los competidores?

En 39 conjuntos con variables continuas, Bagnall y sus colaboradores encontraron una ventaja en error, AUC y log-verosimilitud negativa. En error balanceado, la diferencia no fue significativa.

*[Señala la tabla de la derecha.]*

Para entender qué aporta cada componente, los autores prueban varias versiones del método. Con 200 árboles, el acierto medio pasa del 85 % con Random Forest al 87 % con Rotation Forest.

Las cuatro variantes con PCA rondan ese 87 %, incluso al juntar todas las variables en un solo bloque. Y aquí está el detalle clave. Se eliminan los bloques, pero se sigue recalculando el PCA para cada árbol.

En los casos en que Rotation Forest superó los diez minutos, entrenar sus 200 árboles llevó de media 11,6 veces lo que tardó Random Forest con 500.

También se ha llevado el método a Spark y se ha probado una variante semisupervisada, sin mejora global significativa en 54 conjuntos.

## 13 · JARF y el papel del PCA | 4:20–5:55

Los bloques no eran imprescindibles. ¿Basta entonces con un solo PCA para todo el bosque?

*[Señala la última fila del gráfico.]*

Rauniyar lo prueba y sale peor: el kappa, que es el acierto descontando el azar, baja de 0,704 a 0,692. Quizá ayuda que cada árbol tenga sus propios ejes, pero son estudios distintos y no podemos asegurarlo.

Además, el PCA no mira las clases. Busca dónde varían más los datos, no dónde se separan.

*[Señala la frase de arriba de la diapositiva.]*

JARF sí mira las clases. Primero entrena un random forest, que ya sabe dónde cambia la clase. Luego busca las direcciones en las que más cambian sus predicciones, como nuestra diagonal. Gira los ejes hacia ellas, los mismos para todo el bosque, y entrena un segundo bosque.

*[Señala la fila de JARF.]*

Así queda el primero, con 0,81.

*[Señala el recuadro «Teoría».]*

Además, tiene una garantía teórica, aunque solo para regresión. Si el problema depende de pocas direcciones, *r*, y se estiman bien, la velocidad de aprendizaje depende sobre todo de *r*, no del total de variables, *p*.

*[Señala el recuadro «Limitaciones».]*

Pero tiene límites. Son solo 15 conjuntos, la comparación principal no tiene pruebas estadísticas y todo depende de que el primer bosque estime bien esas direcciones.

## 14 · Conclusiones y líneas futuras | 5:55–6:35

*[Señala la columna de random forest.]*

Resumiendo. Random forest es competitivo con poco ajuste. Aun así, por defecto queda el 37.º de 44 en TabArena.

*[Señala la columna de rotation forest.]*

Rotation forest va bien con variables continuas. Pero es más caro, y TabArena no lo incluye.

*[Señala las tres preguntas.]*

Quedan tres preguntas abiertas.

Primera: ¿por qué funcionan los algoritmos originales? La teoría aún no lo explica del todo.

Segunda: ¿cuándo compensa transformar el espacio? Por ejemplo, con muchas variables, con ruido o con variables categóricas.

Tercera: ¿siguen siendo competitivos? Falta comparar rotation forest con el *gradient boosting* en las mismas condiciones.

Esa pregunta nos lleva al siguiente bloque: el boosting.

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
