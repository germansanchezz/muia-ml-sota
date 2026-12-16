# GUIÓN BLOQUE III — BOOSTING
Duración estimada: 7 minutos.

## DIAPOSITIVA 15 · INTRODUCCIÓN · 15 s

Hasta ahora hemos visto cómo combinar árboles entrenados por separado. En boosting, los entrenamos por etapas. Las predicciones acumuladas determinan qué debe corregir el siguiente modelo.

## DIAPOSITIVA 16 · FUNDAMENTOS Y ADABOOST · 50 s

En 1990, Schapire demostró que, en el marco PAC, si podemos aprender algo mejor que el azar bajo cualquier distribución, podemos combinar esos aprendices hasta alcanzar el error y la confianza requeridos.

En 1997, Freund y Schapire llevaron la idea a la práctica con AdaBoost. Todos los ejemplos empiezan con el mismo peso. En cada ronda, los mal clasificados ganan peso relativo. Así, el siguiente clasificador presta más atención a los ejemplos difíciles.

*Señalar la primera ecuación*

En el voto final pesan más los clasificadores con menor error ponderado.

*Señalar la segunda ecuación*

Friedman y sus colaboradores relacionaron estos pesos con la pérdida exponencial, que penaliza especialmente los errores cometidos con mucha seguridad.

## DIAPOSITIVA 17 · GRADIENT BOOSTING Y TREEBOOST · 55 s

En 2001, Friedman generalizó el ajuste a distintas pérdidas diferenciables.

*Señalar la primera fórmula*

Para cada ejemplo calculamos un pseudorresiduo, que es la derivada negativa de la pérdida respecto a la puntuación actual. Su signo indica si conviene subirla o bajarla.

*Señalar la segunda fórmula*

Ajustamos un modelo a esos pseudorresiduos. La pérdida original fija el tamaño del paso y la tasa de aprendizaje lo reduce antes de actualizar la puntuación.

*Señalar el árbol de la derecha*

En TreeBoost, los pseudorresiduos guían los cortes y la pérdida original determina la corrección de cada hoja. Aquí una hoja baja la puntuación y la otra la sube. A estos conjuntos de árboles los llamamos GBDT.

## DIAPOSITIVA 18 · XGBOOST · 50 s

*Señalar la ecuación superior*

XGBoost usa la primera y la segunda derivada para aproximar cómo cambia la pérdida al añadir un árbol. También penaliza el número de hojas y las correcciones grandes. Así evalúa si la mejora de un corte compensa el aumento de complejidad.

La búsqueda aproximada usa cuantiles ponderados por la segunda derivada. Para los valores ausentes, aprende qué rama da más ganancia en cada corte.

*Señalar los resultados experimentales inferiores*

En Higgs-1M, con búsqueda exacta, XGBoost tardó menos de un segundo por árbol frente a unos 28,5 de scikit-learn, con un AUC de prueba prácticamente idéntico.

## DIAPOSITIVA 19 · LIGHTGBM · 45 s

LightGBM reduce el coste de construir los histogramas que guían los cortes.

*Señalar el bloque izquierdo*

GOSS calcula todos los gradientes, conserva las filas con los de mayor magnitud y muestrea el resto. Repondera esa muestra al estimar la ganancia del corte.

*Señalar el bloque derecho*

EFB agrupa columnas dispersas cuyos valores no nulos rara vez coinciden en la misma fila.

*Señalar la tabla inferior*

En Allstate, activar ambas técnicas en el mismo motor de histogramas redujo el tiempo por iteración de 6,07 a 0,28 segundos. El AUC de prueba coincidió a cuatro decimales.

## DIAPOSITIVA 20 · CATBOOST · 50 s

CatBoost usa un orden aleatorio de los ejemplos para dos operaciones.

*Señalar el bloque izquierdo*

Pensemos en codificar una ciudad mediante su proporción de ejemplos positivos. Para que la etiqueta de una fila no se filtre en su propia codificación, CatBoost usa las etiquetas anteriores de esa ciudad y un valor de referencia.

*Señalar el bloque derecho*

En Ordered Boosting, el modelo que predice una fila se entrena solo con las anteriores. Así se reduce el desajuste entre las predicciones de entrenamiento y las de datos nuevos. Para calcular el gradiente sí se usa la etiqueta de la fila. En el conjunto Internet, el modo Plain obtuvo una pérdida logarítmica un 3,9 % mayor con la misma codificación.

## DIAPOSITIVA 21 · LOS GBDT EN TABARENA · 55 s

TabArena compara modelos en 51 tareas tabulares. El Elo resume sus victorias, empates y derrotas por pares.

*Señalar la tabla de la izquierda*

Al combinar configuraciones, lideran dos redes neuronales, RealMLP y TabM, seguidas de LightGBM y CatBoost.

*Señalar los resultados de la derecha*

Con una única configuración ajustada, CatBoost lidera. Combinar configuraciones de LightGBM mejora su Elo, pero multiplica por ocho la latencia mediana de predicción. TabPFNv2 lidera en los 33 conjuntos compatibles con sus límites. Los árboles siguen siendo competitivos, y su posición depende de la tarea y del coste asumible.

## DIAPOSITIVA 22 · ROBUSTEZ FRENTE AL RUIDO DE ETIQUETADO · 1 min 5 s

¿Qué ocurre si AdaBoost aumenta el peso de un ejemplo porque su etiqueta es incorrecta?

*Señalar el primer estudio*

Long y Servedio mostraron un caso en el que un voto lineal con pérdida convexa decreciente, ajustado con ruido simétrico, falla en el 50 % de los ejemplos con etiquetas limpias.

*Señalar el segundo estudio*

Mansour y sus colaboradores recuperaron las clases originales en ese mismo caso con MODABoost, que combina árboles y una pérdida simétrica.

*Señalar el tercer estudio*

RMBoost minimiza el error bajo la peor distribución compatible con los acuerdos estimados entre reglas y etiquetas.

*Señalar la tabla de la derecha*

En ocho tareas binarias, el error de RMBoost aumentó menos que el de AdaBoost tanto con ruido uniforme como dirigido. Con ruido uniforme, el error final fue del 19,7 % en RMBoost y del 22,3 % en AdaBoost. XGBoost con pérdida cuadrática se deterioró aún menos, pero partía de un error mayor. Conviene mirar tanto cuánto aumenta el error como su valor final.

## DIAPOSITIVA 23 · CONCLUSIONES Y LÍNEAS FUTURAS · 35 s

Las variantes intervienen en decisiones distintas, desde qué ejemplos pesan más hasta cómo se construyen los árboles. La elección depende de la tarea, la calidad de las etiquetas y el coste de ajuste y predicción.

*Señalar las tres líneas futuras*

Queda por medir cómo compiten con redes y modelos fundacionales en datos de otros grupos o periodos, qué combinaciones de pérdida y arquitectura resisten mejor el ruido, y cómo escalan cuando igualamos los presupuestos de ajuste y latencia.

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