# Fundamentos y bagging · Guion de 6 minutos

Yanhao Shan · Machine Learning · UPM

El tiempo empieza al pasar del separador de la diapositiva 3 a la primera diapositiva de contenido. Las indicaciones en cursiva son para el ensayo.

## Diapositiva 4 · ¿Cuánto mejora un árbol al combinarlo con otros? · 0:00–1:00

*Señala las dos medianas y sitúa el extremo de Shuttle. Informe, §§1.1–1.2, págs. 1–2.*

Buenos días. ¿Cuánto mejora un árbol de decisión si lo combinamos con otros? Depende de cómo los entrenemos. En boosting, cada etapa depende de las anteriores. Por ejemplo, en gradient boosting seguimos la dirección que reduce la pérdida. En stacking, otro modelo aprende a combinar predicciones. En el bagging clásico entrenamos cada árbol por separado con una muestra aleatoria. Después combinamos sus predicciones con el mismo peso.

Breiman comparó el bagging con un solo árbol CART. La reducción relativa mediana del error fue del 30 % en once problemas de clasificación y del 40 % en cinco de regresión.

¿De dónde sale el 77 % que se cita a veces? De Shuttle, donde el error ya era inferior al 0,1 %. Veamos cómo construimos esas muestras.

## Diapositiva 5 · Bootstrap · 1:00–2:15

*Señala un factor, después el exponente y por último los dos porcentajes. Informe, §1.2, págs. 1–2.*

En el bootstrap, si tenemos n casos, hacemos n extracciones al azar para cada árbol. Tras cada extracción devolvemos el caso, así que puede repetirse.

Fijémonos en uno. En cada extracción tiene una probabilidad de uno entre n de salir. La de quedarse fuera es uno menos uno entre n. ¿Y para quedarse fuera de toda la muestra? Tiene que faltar las n veces. Como las extracciones son independientes, multiplicamos esa probabilidad por sí misma n veces.

Cuando n crece, el resultado se acerca a uno dividido entre e, un 36,8 %. El resto, un 63,2 %, es la probabilidad de aparecer al menos una vez.

Con mil casos, cada árbol ve unos 632 distintos. Para evaluar un caso usamos los árboles que lo dejaron fuera. Eso es la evaluación out-of-bag.

## Diapositiva 6 · ¿Cuándo se compensan los errores? · 2:15–3:15

*Explica el ejemplo antes de señalar la curva roja y la verde. Informe, §1.3, págs. 2–3.*

¿Por qué puede mejorar el promedio? El valor real es diez. Dos árboles predicen nueve y quince. Sus errores al cuadrado son uno y veinticinco. El error medio es trece. Si promediamos las predicciones, obtenemos doce y el error baja a cuatro. La diferencia, nueve, es la diversidad. Aun así, el primer árbol era mejor que el promedio.

La figura resume muchos casos. Al añadir árboles con el mismo procedimiento mantenemos el sesgo y podemos reducir la varianza del promedio. Al principio es cuando más cae el error, en rojo, y más crece la diversidad, en verde.

En clasificación votamos. Imaginad tres votos, sí, no y sí. Si la respuesta era sí, la mayoría acertó. Si era no, el único árbol que acertó quedó en minoría.

## Diapositiva 7 · ¿Cuánto cambia la predicción al retirar un dato? · 3:15–4:30

*Distingue el promedio exacto de una estimación con un número finito de árboles. Informe, §§1.4 y 1.7, págs. 3–6.*

¿Cuánto depende el voto de un solo dato? Fijamos un caso de prueba. Retiramos una observación de entrenamiento y medimos cuánto cambia la proporción de votos positivos. Repetimos la comparación retirando cada vez una observación distinta. Contamos cuántos cambios superan diez puntos porcentuales.

La cota de Soloff y sus colaboradores vale para cualquier algoritmo con salidas entre cero y uno. Usamos bootstrap ordinario y mantenemos el número de extracciones al retirar cada dato.

Tomemos los 14.240 casos de CreditCardSubset. Si promediamos sobre todos los remuestreos posibles, la cota da 42,96. Como contamos eliminaciones enteras, a lo sumo 42 superan el umbral. Es un límite teórico. Todavía no sabemos qué casos serían.

Con B árboles, el azar del remuestreo añade un margen al umbral. A igual confianza, ese margen es inversamente proporcional a la raíz cuadrada de B. Por eso, al pasar de 100 a 400 árboles, el margen se reduce a la mitad.

## Diapositiva 8 · ¿Quedan protegidos los 23 positivos? · 4:30–6:00

*Relaciona 42 con 23, contrasta las columnas y enlaza con los bosques. Informe, §§1.5–1.7, págs. 4–6.*

Entre las 42 eliminaciones que admite la cota podrían estar los 23 positivos. Para saber si influyen tanto, habría que medir los cambios por clase. En el bootstrap ordinario podemos reutilizar los árboles que dejaron fuera cada dato.

La tabla responde a otra pregunta. ¿Cómo clasifican estos métodos? Si siempre dijéramos negativo, acertaríamos el 99,84 % y perderíamos todos los positivos. La G-mean combina las tasas de acierto de las dos clases. El MCC mide la correlación entre etiquetas reales y predichas.

Aquí uNBBag obtiene la mejor G-mean y el peor MCC de los cuatro. CostBag invierte el orden. Con solo cinco positivos en una partición, detectar uno más aumenta la sensibilidad en veinte puntos porcentuales. Si hay cuatro, sube veinticinco puntos.

La estabilidad global no garantiza que los positivos estén protegidos. Si los árboles se equivocan en los mismos casos, el voto apenas ayuda. ¿Y si en cada nodo sorteamos también las variables candidatas? Esa es la idea que nos lleva a los bosques aleatorios.

---

**Para ensayar.** Si falta tiempo, omite el ejemplo de Shuttle y conserva el cálculo de las 42 eliminaciones. El límite se refiere al promedio exacto con bootstrap ordinario. La tabla de Abdi et al. no mide la estabilidad.
