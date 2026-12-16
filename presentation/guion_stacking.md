# Stacking, cascading y métodos híbridos · Guion de exposición

Juan Rodríguez Díaz de Greñu · Machine Learning · UPM

Duración objetivo de 6 minutos y 55 segundos. Las indicaciones entre corchetes no se leen en voz alta.

## Diapositiva 24 · Portada · 20 s

Venimos del boosting. Allí cada modelo tiene un peso, pero ese peso es el mismo para todos los ejemplos. ¿Y si aprendemos a combinar los modelos? ¿Y si la combinación depende del ejemplo que tenemos delante?

## Diapositiva 25 · Stacking: un modelo aprende a combinar · 1 min 10 s

*[Señala el esquema de izquierda a derecha.]*

En el stacking, un segundo modelo aprende a combinar a los demás. Lo llamamos metamodelo.

Imaginad un caso. El árbol da a la clase A una probabilidad de 0,9. Naive Bayes, 0,4. Y k-NN, 0,6. El metamodelo ha aprendido que debe fiarse más del árbol, y les da pesos de 0,5, 0,1 y 0,4. Multiplicamos, sumamos y la clase A obtiene 0,73.

¿De dónde salen esos pesos? De las predicciones de cada modelo sobre los datos de entrenamiento. Y ahí hay una trampa.

*[Señala el recuadro rojo.]*

Si un modelo predice ejemplos que ya ha visto, el que más memoriza parece el mejor. Por eso usamos validación cruzada. Dividimos los datos en V partes, y cada ejemplo lo predice un modelo que no lo ha visto.

## Diapositiva 26 · Stacking: tres preguntas · 1 min 15 s

*[Señala la primera caja.]*

¿Qué recibe el metamodelo? Ting y Witten recomiendan probabilidades, porque un 51 % y un 99 % no indican la misma confianza. Para combinarlas basta una regresión lineal por clase.

*[Señala la segunda caja.]*

¿Supera al mejor modelo? Džeroski y Ženko lo estudiaron en 30 conjuntos. Con un metamodelo lineal, apenas. Con SMM5, que usa árboles con una regresión lineal en cada hoja, el error baja casi un 13 % en términos relativos.

*[Señala la tercera caja.]*

¿Hay garantías? El super learner es, con suficientes datos, al menos tan bueno como el mejor candidato. Con pocos datos, la teoría no asegura nada.

Hasta aquí, los modelos trabajan en paralelo. ¿Y si los ponemos en fila?

## Diapositiva 27 · Cascading (1): para acertar más · 50 s

*[Señala el esquema y después la flecha discontinua.]*

La palabra cascading se usa para dos ideas. La primera busca acertar más. Cada modelo recibe los atributos originales y las probabilidades del anterior.

Gama y Brazdil pusieron naive Bayes delante de un árbol. En 26 conjuntos, el error medio del árbol bajó del 16 % al 13,4 %.

Aquí no hay validación cruzada. Se gana tiempo, pero las probabilidades que pasan de un modelo a otro son optimistas.

La idea reaparece en deep forest y en AutoGluon, que sí corrigen ese problema.

## Diapositiva 28 · Cascading (2): para gastar menos · 45 s

*[Señala el esquema.]*

La segunda idea busca gastar menos. Responde primero un modelo barato. Si está seguro, hemos terminado. Si duda, pasa el ejemplo al siguiente.

Viola y Jones lo usaron para detectar caras, descartando enseguida las zonas fáciles. FrugalGPT lo aplica a modelos de lenguaje. En un conjunto de titulares igualó a GPT-4 con un 98 % menos de coste.

*[Señala el recuadro rojo.]*

¿Cuándo falla? Cuando el modelo barato se equivoca y está seguro de su respuesta.

## Diapositiva 29 · Partir el espacio (1): clasificadores híbridos · 45 s

¿Y si cada modelo se ocupa solo de una zona?

*[Señala el árbol.]*

En un clasificador híbrido, el árbol reparte los ejemplos y cada hoja tiene su propio modelo.

NBTree pone un naive Bayes en cada hoja. En 28 conjuntos acierta un 84,5 % de media, frente al 81,9 % de C4.5.

LMT pone una regresión logística. Cada hoja continúa el ajuste de su nodo padre, así que no empieza de cero. El resultado es un único modelo, más fácil de interpretar.

## Diapositiva 30 · Partir el espacio (2): selección dinámica y mixture of experts · 1 min 10 s

*[Señala el punto rojo y sus vecinos.]*

La selección dinámica decide ejemplo a ejemplo. Busca sus k vecinos más cercanos en un conjunto de validación. Esa es su región de competencia. Después mide qué modelos aciertan en ella.

OLA elige el mejor de la región. KNORA puede quedarse con varios. META-DES entrena un metamodelo que predice qué modelos serán competentes.

En la comparación de Cruz, con 30 conjuntos, la mejor variante de META-DES alcanzó un 83,9 % de acierto. Random forest se quedó en el 80,8 %.

*[Señala la fórmula.]*

En mixture of experts no buscamos vecinos. Una puerta, la *g* de la fórmula, reparte el peso entre los expertos según el ejemplo. La puerta y los expertos se entrenan a la vez, y cada experto se especializa.

Switch Transformer lleva esta idea a los modelos de lenguaje y activa un solo experto.

## Diapositiva 31 · Comparativa y mayor desafío · 40 s

*[Señala la columna «Limitación».]*

¿Con cuál nos quedamos? Ninguno gana siempre. El stacking apenas supera al mejor modelo si el metamodelo es lineal. La selección dinámica necesita vecinos fiables. En mixture of experts hay que decidir cuántos expertos usar.

*[Señala el recuadro rojo.]*

Casi todos dependen de probabilidades estimadas, que pierden fiabilidad cuando cambian los datos.

Nos queda una pregunta abierta. ¿Cómo decidir, para cada ejemplo, qué modelos usar y cuánto cómputo gastar, con una confianza que siga siendo fiable? Muchas gracias.

## Control del tiempo durante el ensayo

| Diapositiva | Duración | Acumulado |
|---|---:|---:|
| 24 · Portada | 0:20 | 0:20 |
| 25 · Stacking | 1:10 | 1:30 |
| 26 · Tres preguntas | 1:15 | 2:45 |
| 27 · Cascading, acertar más | 0:50 | 3:35 |
| 28 · Cascading, gastar menos | 0:45 | 4:20 |
| 29 · Híbridos | 0:45 | 5:05 |
| 30 · Selección dinámica y MoE | 1:10 | 6:15 |
| 31 · Comparativa | 0:40 | 6:55 |

Si vas tarde, omite la frase de OLA, KNORA y META-DES en la diapositiva 30 y la de LMT en la 29.
