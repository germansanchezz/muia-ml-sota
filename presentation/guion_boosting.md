GUIÓN BLOQUE III — BOOSTING
Duración estimada: 7 minutos.


DIAPOSITIVA 15. INTRODUCCIÓN (15 s)

Hasta ahora hemos visto métodos que entrenan modelos por separado y después combinan sus predicciones.

El boosting introduce una diferencia fundamental: los modelos se entrenan secuencialmente, de manera que cada nuevo modelo intenta corregir los errores del conjunto anterior.


DIAPOSITIVA 16. FUNDAMENTOS Y ADABOOST (50 s)

El fundamento teórico del boosting se encuentra en el trabajo de Schapire de 1990. Su idea es que, bajo determinadas condiciones, podemos combinar clasificadores que predicen algo mejor que el azar para construir un clasificador mucho más preciso.

En 1997 aparece AdaBoost, que lleva esta idea a la práctica.

Inicialmente, todos los ejemplos de entrenamiento tienen el mismo peso. En cada ronda entrenamos un clasificador y aumentamos el peso relativo de los ejemplos mal clasificados. Así, el siguiente clasificador presta más atención a ellos.

[Señalar la primera ecuación]

La predicción final se obtiene mediante un voto ponderado, dando mayor importancia a los clasificadores con menor error ponderado.

[Señalar la segunda ecuación]

Posteriormente, Friedman relacionó este mecanismo con la pérdida exponencial, que penaliza especialmente las predicciones incorrectas realizadas con mucha seguridad. Esto abrió la puerta a utilizar otras funciones de pérdida.


DIAPOSITIVA 17. GRADIENT BOOSTING Y TREEBOOST (55 s)

En 2001, Friedman propone Gradient Boosting, que permite utilizar distintas funciones de pérdida diferenciables.

La idea es determinar cómo debemos corregir las predicciones actuales para reducir la pérdida.

[Señalar la primera fórmula]

Para ello calculamos los pseudorresiduos, que son el gradiente negativo de la pérdida respecto a las predicciones actuales. Estos nos indican en qué dirección debemos corregir la puntuación de cada ejemplo.

[Señalar la segunda fórmula]

Entrenamos un nuevo modelo para aproximar esos pseudorresiduos y añadimos su contribución al conjunto, controlando el tamaño de la corrección mediante la tasa de aprendizaje. Después repetimos el proceso.

[Señalar el árbol de la derecha]

Si utilizamos árboles, podemos aplicar correcciones diferentes según la región del espacio. Como vemos en el esquema, en una hoja disminuimos la puntuación y en la otra la aumentamos.

Estos conjuntos se conocen como GBDT y constituyen la base de las siguientes variantes.


DIAPOSITIVA 18. XGBOOST (50 s)

XGBoost, presentado en 2016, introduce mejoras en la construcción de los árboles y en la eficiencia del entrenamiento.

[Señalar la ecuación superior]

Además del gradiente de la pérdida, utiliza su segunda derivada. Esto le proporciona información sobre la curvatura de la pérdida y permite estimar mejor el efecto de las correcciones.

También introduce términos de regularización que penalizan el número de hojas y las correcciones demasiado grandes.

De esta forma, al realizar un corte, XGBoost evalúa si la mejora que obtiene compensa el aumento de complejidad del árbol.

También incorpora mecanismos para buscar cortes eficientemente y gestionar valores ausentes.

[Señalar los resultados experimentales inferiores]

En el experimento sobre Higgs-1M podemos observar una reducción considerable del tiempo de entrenamiento por árbol respecto a scikit-learn, manteniendo un AUC prácticamente idéntico.


DIAPOSITIVA 19. LIGHTGBM (45 s)

LightGBM, presentado en 2017, se centra principalmente en reducir el coste computacional del entrenamiento.

Para ello introduce dos técnicas.

[Señalar el bloque izquierdo]

La primera, GOSS, reduce el número de filas que se procesan al construir los árboles. Conserva los ejemplos con gradientes de mayor magnitud y selecciona una muestra del resto, ajustando sus pesos para compensarlo.

[Señalar el bloque derecho]

La segunda, EFB, reduce el número de columnas que se deben procesar, agrupando variables dispersas que rara vez tienen valores no nulos simultáneamente.

[Señalar la tabla inferior]

En el experimento sobre Allstate, combinar ambas técnicas permite pasar de más de seis segundos por iteración a menos de tres décimas, manteniendo el mismo AUC a la precisión publicada.


DIAPOSITIVA 20. CATBOOST (50 s)

CatBoost, presentado en 2018, introduce dos mecanismos que buscan mejorar el uso de la información durante el entrenamiento.

Ambos se basan en establecer un orden aleatorio entre los ejemplos.

[Señalar el bloque izquierdo]

El primero se utiliza para codificar variables categóricas. Imaginemos que queremos representar una ciudad mediante la proporción de ejemplos positivos asociados a ella.

Si utilizamos todas las etiquetas, podríamos revelar indirectamente la etiqueta del propio ejemplo. Para evitarlo, CatBoost utiliza las etiquetas de las filas anteriores y un valor de referencia.

[Señalar el bloque derecho]

El segundo mecanismo, Ordered Boosting, obtiene la predicción de cada ejemplo mediante un modelo entrenado con las filas anteriores. Así reduce las diferencias entre las predicciones sobre datos de entrenamiento y sobre datos nuevos.

En el experimento inferior podemos observar una mejora de la pérdida logarítmica al utilizar Ordered Boosting.


DIAPOSITIVA 21. LOS GBDT EN TABARENA (55 s)

Una vez conocidas las principales variantes, nos interesa saber si el boosting sigue siendo competitivo frente a los modelos más recientes.

Para ello analizamos TabArena, un benchmark publicado en 2025 que compara diferentes modelos en 51 tareas de datos tabulares.

La puntuación Elo nos indica la frecuencia con la que cada modelo supera a sus competidores.

[Señalar la tabla de la izquierda]

Cuando combinamos varias configuraciones de hiperparámetros, las primeras posiciones las ocupan dos redes neuronales, seguidas de LightGBM y CatBoost.

Sin embargo, con una única configuración ajustada, CatBoost lidera la comparativa.

[Señalar la tabla de la derecha]

También podemos observar que combinar configuraciones de LightGBM mejora su rendimiento, pero multiplica por ocho el tiempo de predicción.

Además, modelos fundacionales como TabPFNv2 lideran en los conjuntos compatibles con sus limitaciones.

Por tanto, el boosting sigue siendo muy competitivo, aunque su rendimiento relativo depende del problema y del coste computacional.


DIAPOSITIVA 22. ROBUSTEZ FRENTE AL RUIDO DE ETIQUETADO (1 min 5 s)

Otra cuestión importante es qué ocurre cuando algunas etiquetas del conjunto de entrenamiento son incorrectas.

Recordemos que AdaBoost presta especial atención a los ejemplos mal clasificados. Esto puede ser un problema si el modelo intenta corregir una predicción que realmente era correcta, pero cuya etiqueta es errónea.

[Señalar el primer estudio]

En 2010, Long y Servedio demostraron este problema mediante un contraejemplo en el que el clasificador terminaba cometiendo un error del 50 % sobre las etiquetas originales.

[Señalar el segundo estudio]

En 2023, Mansour y sus colaboradores demostraron que, utilizando una arquitectura más flexible y una pérdida adecuada, era posible resolver ese mismo caso.

[Señalar el tercer estudio]

Más recientemente, RMBoost propone minimizar el error en el peor escenario compatible con la información disponible.

[Señalar la tabla de la derecha]

En los resultados podemos observar que RMBoost empeora bastante menos que AdaBoost cuando introducimos ruido.

XGBoost con pérdida cuadrática se deteriora todavía menos, pero parte de un error inicial mayor.

Por tanto, debemos distinguir entre cuánto empeora un modelo al introducir ruido y cuál es su error final. La robustez depende tanto de la función de pérdida como de la arquitectura y del tipo de ruido.


DIAPOSITIVA 23. CONCLUSIONES Y LÍNEAS FUTURAS (35 s)

Como conclusión, vemos que cada variante del boosting trata de mejorar un aspecto diferente del aprendizaje.

AdaBoost introduce la reponderación de ejemplos, Gradient Boosting generaliza las correcciones, XGBoost mejora la optimización, LightGBM la eficiencia y CatBoost el uso de la información durante el entrenamiento.

[Señalar las tres líneas futuras]

A partir de nuestra revisión identificamos tres líneas de investigación: estudiar su competitividad frente a los nuevos modelos, mejorar su robustez ante datos de baja calidad y evaluar su eficiencia bajo presupuestos computacionales equivalentes.

En definitiva, no existe una variante universalmente superior, sino que su elección depende del problema.


ESQUEMA MENTAL PARA MEMORIZAR EL BLOQUE

- AdaBoost: dar más importancia a los ejemplos mal clasificados.
- Gradient Boosting: corregir las predicciones mediante el gradiente negativo de la pérdida.
- XGBoost: mejorar la construcción de los árboles mediante la segunda derivada y la regularización.
- LightGBM: reducir el trabajo procesando menos filas y agrupando columnas.
- CatBoost: utilizar un orden de los ejemplos para controlar la información durante el entrenamiento.
- TabArena: comprobar si el boosting sigue siendo competitivo.
- Robustez: estudiar qué ocurre cuando las etiquetas son incorrectas.
- Conclusiones: competitividad, robustez y eficiencia.