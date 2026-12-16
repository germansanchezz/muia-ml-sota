# Fundamentos y bagging · Guion de 6 minutos

Yanhao Shan · Machine Learning · UPM

El tiempo empieza al pasar del separador de la diapositiva 3 a la primera diapositiva de contenido. Las indicaciones en cursiva son para el ensayo.

## Diapositiva 4 · ¿Cuánto mejora un árbol al combinarlo con otros? · 0:00–1:00

Buenos días. En un árbol de decisión, quitar unos pocos datos puede cambiar
la primera división y, con ella, todas las ramas. ¿Cómo conseguimos una
predicción más estable?
Una opción es combinar varios modelos.
En boosting, cada etapa depende de las anteriores. Por ejemplo, en gradient boosting seguimos la dirección que reduce la pérdida.
En stacking, un metamodelo aprende a combinar predicciones.
En el bagging clásico, usa el mismo modelo booststrap aggregating, pero se usa por separado la muestra y recibe el mismo peso.

Breiman comparó el bagging con un solo árbol CART. La reducción relativa mediana del error fue del 30 % en once problemas de clasificación y del 40 % en cinco de regresión.

Hemos visto que combinar árboles puede reducir el error. Pero ¿cómo conseguimos que los árboles sean diferentes si utilizamos el mismo algoritmo y los mismos datos? Para ello utilizamos el bootstrap.

## Diapositiva 5 · Bootstrap · 1:00–2:15

En el bootstrap, hacemos n extracciones al azar con reemplazamiento en los n casos.
Tras cada extracción devolvemos el caso, así que puede repetirse.
Imaginad cinco tarjetas, de la A a la E, se elige uno al azar y se reemplaza. Esto se repite n veces.

En cada extracción tiene una probabilidad de 1/n de salir.
La de omitirlo es 1-(1/n).

¿Y para quedarse fuera de toda la muestra? Tiene que faltar las n veces.
Cuando n crece, el resultado se acerca a e^-1 que se aproxima a un 36,8 %.
Ese 36,8 % de casos queda fuera de la remuestra de cada árbol. Eso es la evaluación out-of-bag.

El resto, un 63,2 %, es la probabilidad de aparecer al menos una vez.
Con mil casos, cada árbol ve unos 632 distintos y deja 368 fuera.

Ahora cada árbol se entrena con una muestra diferente. Pero ¿por qué combinar sus predicciones puede reducir el error? Aquí entra en juego la diversidad.

## Diapositiva 6 · ¿Cuándo se compensan los errores? · 2:15–3:15

En un caso x, tenemos fb(x) que es la predicción del árbol
y f̄b_(x) es la media de los B árboles.

El error del conjunto se saca a partir del error medio individual menos la diversidad.
La diversidad mide cuánto se alejan las predicciones de cada árbol de la prediccion media del conjunto.

En la gráfica de la izquierda podemos observar cómo disminuye el error esperado a medida que añadimos árboles.
En la gráfica de la derecha observamos que el ruido y el sesgo al cuadrado, así como la varianza individual, se mantienen constantes, mientras que la diversidad aumenta.

Al tomar esperanzas (valor esperado), el error medio individual se descompone en ruido, sesgo al cuadrado y varianza.

Hemos visto que promediar predicciones puede reducir la varianza sin cambiar el sesgo. Pero volvamos a la pregunta inicial. ¿Hasta qué punto conseguimos que la predicción sea estable si retiramos un único dato de entrenamiento?

## Diapositiva 7 · ¿Cuánto cambia la predicción al retirar un dato? · 3:15–4:30

Δ_i(x) mide el cambio en la proporción de votos positivos del bagging al retirar una observación i en el caso x.
Repetimos la comparación retirando cada vez una observación distinta y contamos cuántos cambios superan un umbral ε.

Calculando el promedio exacto con bootstrap ordinario, obtenemos salidas entre 0 y 1.

La izquierda, la fracción de eliminaciones que superan ε.
A la derecha, su límite teórico.

Tomemos los 14240 casos de CreditCardSubset. Si promediamos sobre todos los remuestreos posibles, la cota da 42,96.
Como contamos eliminaciones enteras, a lo sumo 42 superan el umbral.

Con B árboles, el azar del remuestreo eleva el umbral a ε + r_B.
A igual confianza, r_B es inversamente proporcional a la raíz cuadrada de B.

Volvamos al promedio exacto. Sabemos que, como máximo, 42 eliminaciones pueden superar el umbral. Pero ¿qué ocurre si precisamente entre ellas se encuentran los 23 casos positivos?

## Diapositiva 8 · ¿Quedan protegidos los 23 positivos? · 4:30–6:00

La cota permite que esto ocurra, pero no nos dice si ocurre en CreditCardSubset.
Para saber si influyen tanto, habría que medir los cambios por clase.

La tabla compara cuatro variantes de bagging
La G-mean es la raiz del producto de sensibilidad (positivos detectados) y la especificidad (negativos detectados).
El MCC mide la correlación entre etiquetas reales y predichas.

Aquí uNBBag obtiene la mejor G-mean y el peor MCC de los cuatro. CostBag invierte el orden.

Si predijeramos siempre negativo, acertaríamos el 99,84 % de las veces y se nos escaparían todos los positivos.
Además, con solo 4 o 5 positivos en una partición, detectar uno más aumenta la sensibilidad en 20 o 25 puntos porcentuales.

La estabilidad global no garantiza que detectemos correctamente los casos minoritarios. Además, si todos los árboles cometen los mismos errores, el voto mayoritario apenas ayuda. Hasta ahora hemos introducido diversidad cambiando las observaciones de entrenamiento. ¿Y si también introducimos aleatoriedad en las variables que utiliza cada árbol?

---
