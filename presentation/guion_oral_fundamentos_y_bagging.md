# Fundamentos y bagging · Guion oral de 6 minutos

Empieza el cronómetro cuando pases del separador a la diapositiva 4. Las indicaciones en cursiva son para el ensayo. Las referencias remiten al apartado 1 del informe.

## 4 · ¿Cuánto mejora un árbol al combinarlo con otros? · 0:00–1:00

*Señala «Bagging clásico» y después las dos medianas de la tabla. · §§ 1.1 y 1.2*

Buenos días. En un árbol de decisión, quitar unos pocos datos puede cambiar la primera división y, con ella, todas las ramas. ¿Cómo conseguimos una predicción más estable?

Una opción es combinar varios modelos. En **boosting**, cada modelo se apoya en los anteriores. En **stacking**, otro modelo aprende a combinar sus respuestas. En **bagging**, que viene de bootstrap aggregating, usamos el mismo algoritmo, cambiamos la muestra de entrenamiento y damos el mismo peso a cada árbol. En clasificación votamos y en regresión hacemos la media.

Breiman comparó el bagging con un solo árbol CART. La reducción relativa mediana del error fue del **30 % en clasificación** y del **40 % en regresión**. ¿Cómo generamos esas muestras?

## 5 · Bootstrap · 1:00–2:15

*Recorre la fórmula de izquierda a derecha. Al volver al caso B, señala el bloque OOB. · § 1.2*

Imaginad cinco tarjetas, de la A a la E. Sacamos una al azar, apuntamos la letra y la devolvemos. Repetimos hasta tener cinco letras. Eso es el **bootstrap**, un muestreo con reemplazamiento.

Podrían salir A, A, C, D y E. Seguimos teniendo cinco datos, pero la A aparece dos veces y la B se queda fuera. Para el siguiente árbol volvemos a sortear.

¿Qué probabilidad tiene la B de quedarse fuera? Con cinco tarjetas, en cada extracción tiene cuatro posibilidades de cinco de no salir. Con ene tarjetas, sería uno menos uno entre ene. Elevamos esa probabilidad a ene porque la B debe faltar en todas las extracciones y son independientes. Para muestras grandes, el resultado se acerca al **36,8 %**.

Con mil datos, cada árbol ve, en promedio, **632 distintos y deja fuera 368**. Para evaluar el caso B usamos solo los árboles que se entrenaron sin él. Esa es la evaluación **out-of-bag**.

## 6 · ¿Cuándo se compensan los errores? · 2:15–3:15

*Señala primero el error medio individual, después la diversidad y al final la curva roja. · § 1.3*

¿Por qué ayuda hacer la media? El valor real es diez y dos árboles predicen nueve y quince. Sus errores al cuadrado son uno y veinticinco. De media, trece.

Si promediamos las predicciones, obtenemos doce. El error al cuadrado baja a cuatro. **La diferencia, nueve, es la diversidad** de la fórmula. Mejoramos el error medio, aunque el primer árbol se acercaba más al valor real.

En la gráfica, la curva roja baja sobre todo con los primeros árboles. Si mantenemos la misma forma de muestrear, añadir árboles puede **reducir la varianza** del promedio sin cambiar el sesgo. Es decir, la predicción fluctúa menos, pero un error sistemático puede persistir.

En clasificación, dos árboles pueden votar «no» y uno «sí». Si la respuesta era «sí», la mayoría descarta el único voto correcto.

## 7 · ¿Cuánto cambia la predicción al retirar un dato? · 3:15–4:30

*Haz una pausa al llegar a 42. Señala la fórmula inferior al pasar de 100 a 400 árboles. · §§ 1.4 y 1.7*

¿Cuánto influye un solo dato en el voto? Para un caso de prueba, el 60 % de los árboles vota «sí». Retiramos un dato de entrenamiento y la proporción baja al 48 %. Son doce puntos porcentuales.

Retiramos los datos de uno en uno, reponiendo siempre el anterior. A la izquierda vemos qué fracción de las retiradas cambia esa proporción en **más de diez puntos**. A la derecha, su límite teórico.

Con los 14 240 casos de CreditCardSubset, la cota da 42,96. Como contamos retiradas enteras, **como máximo 42** pueden superar el umbral. ¿Cuáles son? La fórmula no nos lo dice.

Esto supone promediar todos los remuestreos posibles del bootstrap ordinario. Con un número finito de árboles añadimos un margen al umbral. A igual confianza, pasar de cien a cuatrocientos árboles **reduce ese margen a la mitad**.

## 8 · ¿Quedan protegidos los 23 positivos? · 4:30–6:00

*Compara 42 con 23. Alterna entre las dos cifras azules de la tabla y deja una pausa antes de la pregunta final. · §§ 1.5 a 1.7*

¿Por qué importa saber cuáles son? Porque solo hay **23 positivos** y los 23 caben entre esas 42 posibles retiradas. Para comprobar cuánto influyen, habría que medir los cambios por clase.

La tabla mide el rendimiento al clasificar. Si dijéramos siempre «negativo», acertaríamos el **99,84 %** de las veces y se nos escaparían todos los positivos.

La G-mean es la media geométrica de las tasas de acierto de ambas clases. El MCC mide la correlación entre etiquetas reales y predicciones. Fijaos en **uNBBag**. Tiene la mejor G-mean y el peor MCC de los cuatro. Con **CostBag** ocurre justo al revés.

Con cinco positivos en una partición, pasar de detectar dos a detectar tres sube la sensibilidad del 40 al 60 %. Un solo caso cambia mucho el resultado.

El bagging puede estabilizar la predicción, pero si todos los árboles cometen el mismo error, votar sirve de poco. ¿Y si en cada nodo sorteamos también qué variables puede usar el árbol? Así llegamos a **random forest**.
