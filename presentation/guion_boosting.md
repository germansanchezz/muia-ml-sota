# GUIÓN BLOQUE III — BOOSTING
Duración estimada: 7 minutos.

## DIAPOSITIVA 15 · INTRODUCCIÓN · 15 s

Hasta ahora hemos visto cómo combinar modelos entrenados por separado. En boosting, el orden importa. Miramos qué errores sigue cometiendo el conjunto y, a partir de ahí, decidimos cómo entrenar el siguiente modelo.

## DIAPOSITIVA 16 · FUNDAMENTOS Y ADABOOST · 50 s

En 1990, Schapire demostró que, bajo las condiciones del marco PAC, basta con aprender algo mejor que el azar bajo cualquier distribución para construir un conjunto que alcance el error y la confianza requeridos.

En 1997, AdaBoost llevó esa idea a la práctica. Todos los ejemplos empiezan con el mismo peso. Si un clasificador falla en un ejemplo, ese ejemplo gana peso relativo y cuenta más al entrenar el siguiente.

*Señalar la primera ecuación*

Al final, cada clasificador emite un voto. Cuanto menor es su error ponderado, más pesa su voto.

*Señalar la segunda ecuación*

Friedman y sus colaboradores relacionaron estos pesos con la pérdida exponencial. Si el conjunto se equivoca con mucha seguridad, la pérdida es grande y ese ejemplo condiciona más la siguiente ronda.

## DIAPOSITIVA 17 · GRADIENT BOOSTING Y TREEBOOST · 55 s

¿Cómo decidimos qué corregir si cambiamos la función de pérdida? En 2001, Friedman propuso usar su gradiente.

*Señalar la primera fórmula*

Para cada ejemplo miramos la pendiente de la pérdida en su puntuación actual. Si al subir la puntuación la pérdida aumenta, nos interesa bajarla. El pseudorresiduo es esa pendiente con el signo cambiado.

*Señalar la segunda fórmula*

Entrenamos un modelo para aproximar esas correcciones. La pérdida original sirve para elegir el tamaño del paso y la tasa de aprendizaje lo reduce. Con las puntuaciones actualizadas, volvemos a calcular los pseudorresiduos.

*Señalar el árbol de la derecha*

Si usamos un árbol, podemos corregir de forma distinta a cada grupo de ejemplos. Aquí el corte separa una hoja donde conviene bajar la puntuación de otra donde conviene subirla. Una vez hechos los cortes, ajustamos la corrección de cada hoja con la pérdida original. Estos conjuntos de árboles se conocen como GBDT.

## DIAPOSITIVA 18 · XGBOOST · 50 s

*Señalar la ecuación superior*

En XGBoost, la pendiente indica cómo empieza a cambiar la pérdida y la segunda derivada indica cómo cambia esa pendiente. Las dos ayudan a estimar qué pasa al añadir un árbol.

Imaginad que dividimos una hoja en dos. Ahora podemos dar una corrección distinta a cada grupo, pero el árbol se hace más complejo. XGBoost compara esa mejora con la penalización por añadir hojas y asignarles correcciones grandes.

*Señalar los resultados experimentales inferiores*

En Higgs-1M, con búsqueda exacta, XGBoost tardó menos de un segundo por árbol frente a unos 28,5 de scikit-learn. El AUC de prueba fue prácticamente el mismo en ese experimento.

## DIAPOSITIVA 19 · LIGHTGBM · 45 s

LightGBM busca ahorrar trabajo al evaluar los cortes. Podemos pensar en dos formas de hacerlo, una por filas y otra por columnas.

*Señalar el bloque izquierdo*

Por filas, GOSS calcula todos los gradientes, conserva las filas con los de mayor magnitud y toma una muestra del resto. Las filas muestreadas reciben más peso para representar a las que se han quedado fuera.

*Señalar el bloque derecho*

Por columnas, EFB aprovecha que algunas variables casi nunca tienen valores no nulos en la misma fila. Así pueden compartir un histograma.

*Señalar la tabla inferior*

En Allstate, con el mismo motor, el tiempo por iteración bajó de 6,07 a 0,28 segundos al activar ambas técnicas. El AUC coincidió a cuatro decimales.

## DIAPOSITIVA 20 · CATBOOST · 50 s

CatBoost usa un orden aleatorio de los ejemplos para resolver dos problemas de entrenamiento.

*Señalar el bloque izquierdo*

Imaginad que representamos una ciudad con la proporción de ejemplos positivos. Si solo hay una fila de esa ciudad, esa proporción revelaría su propia etiqueta. CatBoost calcula la proporción usando las filas anteriores de la misma ciudad y un valor de referencia.

*Señalar el bloque derecho*

Ordered Boosting aplica esa idea al ajuste. Si el modelo ya se entrenó con una fila, su predicción para esa fila puede ser demasiado optimista. Por eso la predice con un modelo que solo ha visto las anteriores. La etiqueta de esa fila se usa después para calcular cuánto hay que corregir la predicción. En el conjunto Internet, Ordered obtuvo menor pérdida logarítmica que Plain con la misma codificación.

## DIAPOSITIVA 21 · LOS GBDT EN TABARENA · 55 s

¿Siguen siendo competitivos estos árboles frente a modelos más recientes? TabArena compara métodos en 51 tareas tabulares. Su Elo resume cuántas veces ganan, empatan o pierden entre sí.

*Señalar la tabla de la izquierda*

Cuando combinamos varias configuraciones por método, las dos primeras posiciones son para redes neuronales. Después vienen LightGBM y CatBoost.

*Señalar los resultados de la derecha*

Con una sola configuración ajustada, CatBoost lidera. Fijaos en LightGBM. Combinar configuraciones mejora su Elo, pero multiplica por ocho el tiempo mediano de predicción. Y TabPFNv2 lidera en los 33 conjuntos compatibles con sus límites. Qué modelo conviene depende también de cuánto podemos gastar al predecir.

## DIAPOSITIVA 22 · ROBUSTEZ FRENTE AL RUIDO DE ETIQUETADO · 1 min 5 s

Volvamos a AdaBoost. Si una etiqueta está equivocada, el modelo puede dar más peso a un ejemplo porque acertaba su clase real y eso cuenta como un fallo frente a la etiqueta que recibió.

*Señalar el primer estudio*

Long y Servedio construyeron un caso en el que un voto lineal con pérdida convexa decreciente, ajustado con ruido simétrico, acaba fallando en el 50 % de los ejemplos al evaluarlo con las etiquetas originales.

*Señalar el segundo estudio*

Mansour y sus colaboradores resolvieron ese mismo caso con árboles y una pérdida simétrica. Un árbol permite corregir una región sin cambiar lo que predice en las demás.

*Señalar el tercer estudio*

RMBoost considera varias distribuciones compatibles con lo que sabemos sobre cuánto concuerdan las reglas con las etiquetas observadas y elige el predictor que mejor se comporta en su peor caso.

*Señalar la tabla de la derecha*

En estas ocho tareas, RMBoost se deterioró menos que AdaBoost con ambos tipos de ruido. Con ruido uniforme, el error final fue del 19,7 % frente al 22,3 % de AdaBoost. XGBoost con pérdida cuadrática se deterioró aún menos, pero partía de un error mayor. Por eso conviene mirar cuánto aumenta el error y en qué valor acaba.

## DIAPOSITIVA 23 · CONCLUSIONES Y LÍNEAS FUTURAS · 35 s

La idea común es corregir el conjunto por etapas. AdaBoost cambia el peso de los ejemplos y Gradient Boosting usa la pérdida para orientar cada corrección. La elección depende de la tarea, de la calidad de las etiquetas y de cuánto cuesta entrenar y predecir.

*Señalar las tres líneas futuras*

Queda por estudiar cómo compiten con modelos recientes en datos de otros grupos o periodos, qué combinaciones de pérdida y arquitectura resisten mejor el ruido, y cómo escalan cuando igualamos los presupuestos de ajuste y latencia.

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