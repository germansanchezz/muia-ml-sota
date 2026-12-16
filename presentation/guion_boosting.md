# GUIÓN BLOQUE III — BOOSTING
Duración estimada: 7 minutos.

## DIAPOSITIVA 15 · INTRODUCCIÓN · 15 s

Hasta ahora hemos visto cómo combinar modelos entrenados por separado. En boosting, el orden importa. Lo que el conjunto aún necesita corregir guía el entrenamiento del siguiente modelo.

## DIAPOSITIVA 16 · FUNDAMENTOS Y ADABOOST · 50 s

En 1990, Schapire demostró que podemos construir un clasificador preciso combinando modelos que apenas superan al azar. Eso sí, deben poder superar al azar aunque cambiemos cómo se distribuyen los ejemplos.

En 1997, AdaBoost llevó esa idea a la práctica. Todos los ejemplos empiezan con el mismo peso. Si un clasificador falla en un ejemplo, ese ejemplo gana peso relativo y cuenta más al entrenar el siguiente.

*Señalar la primera ecuación*

Al final, cada clasificador emite un voto. Cuantos menos errores comete al tener en cuenta el peso de los ejemplos, más vale su voto.

*Señalar la segunda ecuación*

Friedman y sus colaboradores relacionaron estos pesos con la pérdida exponencial. Si el conjunto se equivoca con mucha seguridad, la pérdida es grande y ese ejemplo gana importancia en la siguiente ronda.

## DIAPOSITIVA 17 · GRADIENT BOOSTING Y TREEBOOST · 55 s

¿Cómo decidimos qué corregir si cambiamos la función de pérdida? Friedman propuso mirar su pendiente.

*Señalar la primera fórmula*

Imaginad que subimos un poco la puntuación de un ejemplo. Si la pérdida aumenta, conviene bajar la puntuación. El pseudorresiduo indica esa dirección. Se calcula cambiando el signo de la pendiente.

*Señalar la segunda fórmula*

Entrenamos un modelo para aproximar esas correcciones. Con la función de pérdida elegimos cuánto corregir y con la tasa de aprendizaje damos un paso más pequeño. Después recalculamos los pseudorresiduos.

*Señalar el árbol de la derecha*

Si usamos un árbol, podemos corregir de forma distinta a cada grupo de ejemplos. Aquí el corte separa una hoja donde conviene bajar la puntuación de otra donde conviene subirla. Una vez hechos los cortes, ajustamos la corrección de cada hoja con la pérdida original. Estos conjuntos de árboles se conocen como GBDT.

## DIAPOSITIVA 18 · XGBOOST · 50 s

*Señalar la ecuación superior*

XGBoost se fija en la pendiente de la pérdida y también en su curvatura, que mide con la segunda derivada. Así estima mejor cuánto cambiará la pérdida al añadir un árbol.

Imaginad que dividimos una hoja en dos. Ahora podemos dar una corrección distinta a cada grupo, pero el árbol se hace más complejo. XGBoost comprueba si la mejora compensa añadir una hoja y penaliza las correcciones demasiado grandes.

*Señalar los resultados experimentales inferiores*

En el conjunto de datos Higgs-1M, XGBoost tardó menos de un segundo por árbol. Scikit-learn tardó unos 28,5 segundos. Con esa búsqueda exacta, ambos lograron un AUC de prueba casi idéntico.

## DIAPOSITIVA 19 · LIGHTGBM · 45 s

LightGBM ahorra trabajo al evaluar los cortes. Actúa sobre las filas y sobre las columnas.

*Señalar el bloque izquierdo*

GOSS calcula el gradiente de cada fila. Conserva todas las filas donde el gradiente es más grande en valor absoluto y toma una muestra del resto. Da más peso a esa muestra para representar a las filas que dejó fuera.

*Señalar el bloque derecho*

Por columnas, EFB aprovecha que algunas variables casi nunca tienen valores no nulos en la misma fila. Así pueden compartir un histograma.

*Señalar la tabla inferior*

En el conjunto de datos Allstate, activar ambas técnicas en el mismo motor redujo el tiempo por iteración de 6,07 a 0,28 segundos. El AUC coincidió a cuatro decimales.

## DIAPOSITIVA 20 · CATBOOST · 50 s

CatBoost usa un orden aleatorio de los ejemplos para resolver dos problemas de entrenamiento.

*Señalar el bloque izquierdo*

Imaginad que representamos una ciudad con la proporción de ejemplos positivos. Si solo hay una fila de esa ciudad, la proporción sería cero o uno y revelaría su etiqueta. CatBoost calcula la proporción usando las filas anteriores de la misma ciudad y un valor de referencia.

*Señalar el bloque derecho*

Ordered Boosting aplica esa idea al ajuste. Si el modelo ya ha visto una fila al entrenarse, predecirla puede resultarle más fácil que predecir una nueva. Por eso, para predecir cada fila, CatBoost usa un modelo entrenado solo con las anteriores. La etiqueta de esa fila se usa después para calcular cuánto hay que corregir la predicción. En el conjunto de datos Internet, con la misma codificación, Ordered logró una pérdida logarítmica menor que el modo estándar.

## DIAPOSITIVA 21 · LOS GBDT EN TABARENA · 55 s

¿Siguen siendo competitivos estos árboles frente a modelos más recientes? TabArena compara métodos en 51 tareas tabulares. Su Elo resume cuántas veces ganan, empatan o pierden entre sí.

*Señalar la tabla de la izquierda*

Al combinar varias configuraciones por método, dos redes neuronales lideran por Elo. LightGBM queda tercero y CatBoost cuarto.

*Señalar los resultados de la derecha*

Con una sola configuración ajustada, CatBoost lidera. En LightGBM, combinar configuraciones mejora su Elo, pero multiplica por ocho el tiempo mediano de predicción. TabPFNv2 lidera en los 33 conjuntos donde se pudo aplicar. La elección también depende del tiempo que podemos dedicar a cada predicción.

## DIAPOSITIVA 22 · ROBUSTEZ FRENTE AL RUIDO DE ETIQUETADO · 1 min 5 s

Volvamos a AdaBoost. Si una etiqueta está mal, acertar la clase real cuenta como un fallo. AdaBoost puede entonces dar más peso a ese ejemplo.

*Señalar el primer estudio*

Long y Servedio mostraron hasta dónde puede llegar el problema. En su contraejemplo, tras entrenar con etiquetas alteradas, el modelo falla en la mitad de los ejemplos cuando lo evaluamos con las etiquetas originales.

*Señalar el segundo estudio*

Mansour y sus colaboradores resolvieron ese mismo caso con árboles y una pérdida simétrica. Un árbol permite corregir una región sin cambiar lo que predice en las demás.

*Señalar el tercer estudio*

Con las etiquetas observadas, RMBoost estima cuánto acierta cada regla. Esas estimaciones admiten varios escenarios. RMBoost elige el predictor con el menor error en el peor escenario compatible.

*Señalar la tabla de la derecha*

En las ocho tareas, el error de RMBoost subió menos que el de AdaBoost con ambos tipos de ruido. Con ruido uniforme, terminó en un 19,7 % frente al 22,3 % de AdaBoost. En XGBoost con pérdida cuadrática, el error subió aún menos, pero ya era mayor antes de añadir ruido. Importa cuánto empeora y también con qué error termina.

## DIAPOSITIVA 23 · CONCLUSIONES Y LÍNEAS FUTURAS · 35 s

La idea común es corregir el conjunto por etapas. AdaBoost cambia el peso de los ejemplos y Gradient Boosting usa la pérdida para orientar cada corrección. XGBoost usa la curvatura de la pérdida y penaliza los cortes que añaden complejidad. LightGBM ahorra trabajo al muestrear filas y agrupar columnas. CatBoost usa el orden de las filas para codificar categorías y ajustar el modelo. La elección depende de la tarea, la calidad de las etiquetas y el coste de entrenar y predecir.

*Señalar las tres líneas futuras*

Quedan tres preguntas. ¿Cómo compiten con modelos recientes en otros grupos o periodos? ¿Qué combinaciones de pérdida y arquitectura resisten mejor el ruido? ¿Cómo escalan con el mismo presupuesto de ajuste y predicción?

---

## ESQUEMA MENTAL PARA MEMORIZAR EL BLOQUE

- AdaBoost: dar más importancia a los ejemplos mal clasificados.
- Gradient Boosting: corregir las predicciones mediante el gradiente negativo de la pérdida.
- XGBoost: mejorar la construcción de los árboles mediante la segunda derivada y la regularización.
- LightGBM: reducir el trabajo procesando menos filas y agrupando columnas.
- CatBoost: utilizar un orden de los ejemplos para controlar la información durante el entrenamiento.
- TabArena: comprobar si el boosting sigue siendo competitivo.
- Robustez: estudiar qué ocurre cuando las etiquetas son incorrectas.
- Conclusiones: competitividad, robustez y eficiencia.