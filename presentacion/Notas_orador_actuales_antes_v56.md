# Copia de las notas del orador de Google Slides antes de aplicar la v56

Copia de seguridad de las notas editadas directamente en la presentación (objectId de la diapositiva entre paréntesis), tal como estaban. Se conservan los errores de tipeo originales.

## Diapositiva 1 (p1)
TIEMPO: 0:24 | ACUMULADO: 0:24

Buenas noches mi nombre es Gustavo Julian Rivas y voy a presentar mi trabajo que se titula «Arquitectura de inteligencia artificial para detección temprana de estrés hídrico en cultivos hortícolas bajo escenarios de escasez y variabilidad de datos».

 Antes de comenzar, quiero agradecer a los integrantes del jurado por su tiempo, a Camilo, mi director y los profesores  por el acompañamiento durante todo el desarrollo del trabajo, y a todos los presentes en la sala.

## Diapositiva 2 (p2)
TIEMPO: 1:05 | ACUMULADO: 1:29

El trabajo nace de una temática abordada en la cursada de Agricultura Digital, esta despertó mi l interés por profundizar en el tema. Cuando una planta sufre por falta de agua, el daño puede empezar antes de que se note. Una de sus problemáticas fue la gestión del riego: sin agua suficiente, se afectan el crecimiento, el rendimiento y la calidad del cultivo

En muchos casos, el riego se decide por experiencia y observación directade un productor.
El problema es el momento:

 cuando los síntomas se ven, el cultivo ya puede haber empezado a sufrir. De ahí surge una primera pregunta: ¿es posible anticipar esas condiciones con inteligencia artificial?

Y aparece una segunda, menos evidente: ¿qué ocurre cuando los datos no son los ideales? La diapositiva contrasta una serie ideal, continua y completa, con una real, con ruido, picos y tramos sin datos, que son las franjas sombreadas. Tener mediciones no equivale a tener información adecuada, y ese segundo escenario es el foco del trabajo.

## Diapositiva 3 (p3)
TIEMPO: 0:51 | ACUMULADO: 2:20

REspecto al estado del arte ¿Qué herramientas ofrece la literatura para este tipo de problema? 
La revisión de antecedentes ordenó cuatro componentes. El modelado predictivo, que anticipa condiciones futuras a partir de información histórica. La detección de anomalías para  identificar observaciones atípicas. Los datos sintéticos que buscan compensar la falta de datos. Y la retroalimentación humana que incorpora el conocimiento de un operador para revisar las predicciones.

Además, ninguna familia de algoritmos es una solución general: la técnica adecuada depende de la cantidad de observaciones, de la estructura temporal, de la calidad de las etiquetas y de lo que se desea predecir, y una mayor complejidad no garantiza mejores resultados.

Cada componente tiene su camino recorrido. Pero dentro de los antecedentes relevados no se encontró una integración de los cuatro al mismo tiempo. ¿Qué significa eso para este trabajo?

## Diapositiva 4 (p4)
TIEMPO: 0:48 | ACUMULADO: 3:08

Allí se identificó una oportunidad de investigación. El recuadro central lo resume: los cuatro componentes se habían estudiado por separado o en combinaciones parciales, y dentro del corpus relevado no se identificó un enfoque que los integrara para abordar este problema. Allí está la vacancia.

De aquí surge la hipótesis: la combinación de los cuatro componentes puede mejorar la detección temprana frente a configuraciones de referencia, particularmente bajo escasez, ruido y variabilidad de datos.

Pero integrar técnicas no garantiza un mejor resultado. La pregunta del trabajo es qué aporta cada componente y qué ocurre al combinarlos, y queda abierta hasta presentar los resultados. Para responderla, primero hay que fijar qué se va a construir y hasta dónde.

## Diapositiva 5 (p5)
TIEMPO: 0:46 | ACUMULADO: 3:54

Con esa hipótesis como punto de partida, el objetivo general fue diseñar, implementar y evaluar una arquitectura de inteligencia artificial que permita anticipar condiciones de baja humedad del suelo, como apoyo a la decisión. 

Los objetivos específicos fueron cuatro: preparar las series temporales, estimar la probabilidad de baja humedad a 3 días, comparar el efecto de los sintéticos y de las anomalías ante escasez y ruido, e integrar alertas, revisión humana y trazabilidad.

Quedan fuera los sensores físicos, el control automático del riego y la validación agronómica en campo. El sistema aporta información para una decisión, no reemplaza a quien debe tomarla. Con el alcance claro, queda ver cómo se llevó adelante.

## Diapositiva 6 (p6)
TIEMPO: 0:40 | ACUMULADO: 4:34

Como podemos observar en el esquema, partimos de distintas fuentes de datos, aplicamos mecanismos de inteligencia artificial y generamos alertas trazables como apoyo a la toma de decisiones.

La contribución central del trabajo está en los mecanismos de inteligencia artificial.

Se utilizó una metodología de investigación aplicada y cuantitativa, basada en una adaptación de CRISP-DM, con una estrategia incremental y modular.

Esto permitió evaluar por separado la factibilidad técnica de la arquitectura y el desempeño predictivo de los modelos.

La eficacia agronómica, es decir, el beneficio real sobre los cultivos, quedó fuera del alcance de esta investigación.

## Diapositiva 13 (p13)
TIEMPO: 0:42 | ACUMULADO: 10:51

Esto fue realizado  con una reproducción histórica que usa un reloj simulado. Antes del origen, es decir, de la fecha de emisión, la predicción no está disponible. Desde el origen, se muestra la clase predicha. Y recién cuando el reloj llega a la fecha objetivo se revela lo observado, si existe. Así se reproduce algo propio del problema: al predecir, todavía no se conoce el resultado.

La predicción archivada permanece fija, sin reentrenar ni volver a ejecutar el modelo, y se conserva la procedencia de cada dato. Falta el último componente: la retroalimentación humana.

## Diapositiva 16 (p17)
TIEMPO: 0:41 | ACUMULADO: 13:04

Hasta aquí se describió la arquitectura. Ahora vamos a ver cómo se evaluó.

Se realizaron cuatro estudios. El primero analizó los mecanismos de robustez en Melchor Romero. El segundo evaluó el desempeño predictivo en períodos posteriores al entrenamiento, en Pergamino. El tercero examinó el ensamble y los horizontes de anticipación. Y el cuarto estudió el aporte de las correcciones humanas.

En todos los estudios, la condición positiva corresponde a una humedad inferior al percentil 20 del entrenamiento y la métrica principal es el MCC. Las comparaciones permiten examinar el aporte de cada mecanismo dentro de las condiciones estudiadas. Veamos los resultados.

## Diapositiva 17 (p18)
TIEMPO: 1:25 | ACUMULADO: 14:29

En este primer estudio se buscó evaluar si la generación de datos sintéticos y la detección de anomalías podían mejorar las predicciones cuando se dispone de pocos datos.

Para ello, se utilizó Random Forest como modelo de referencia. Se generaron datos sintéticos mediante una distribución normal multivariada y se utilizó Isolation Forest para detectar anomalías.

Se evaluaron ocho configuraciones con cinco semillas, siempre sobre los mismos 67 casos de 2024.

Como podemos observar en el gráfico, cuando se incorporaron por separado, se obtuvieron valores de MCC ligeramente superiores al modelo de referencia. Sin embargo, al combinarlos, el MCC quedó por debajo del modelo de referencia. Por lo tanto, no se observó una mejora uniforme.

Otro resultado interesante surgió al analizar la distribución temporal de los datos.

Con la misma cantidad de ejemplos de entrenamiento, se obtuvo un MCC de 0,14 utilizando los datos más recientes, frente a menos 0,04 cuando se utilizaron datos distribuidos a lo largo del período.

Esto nos deja un indicio interesante: además de la cantidad de datos disponibles, también podría ser relevante a qué períodos corresponden esos datos.

Como se trata de una sola localidad y un solo año, y no se calcularon intervalos de incertidumbre para esta comparación, el resultado no puede generalizarse.

## Diapositiva 18 (p19)
TIEMPO: 1:29 | ACUMULADO: 15:58

En este segundo estudio, realizado en Pergamino, se buscó evaluar si un modelo predictivo podía mejorar los resultados de la persistencia, que supone que la condición actual se mantendrá en los próximos días.

Se compararon diferentes modelos y se seleccionó la regresión logística porque los modelos más complejos no mostraron una ventaja consistente.

Como podemos observar en el esquema superior, se realizaron dos evaluaciones temporales.

En la primera, se utilizaron datos hasta 2022 para predecir sobre 2023. El resultado no fue concluyente, porque el intervalo de confianza de la diferencia incluyó el cero.

En la segunda, se utilizaron datos hasta 2023 para evaluar el período 2024-2025.

En esta última evaluación, sobre 728 casos, la regresión logística obtuvo un MCC de 0,66 frente a 0,57 de la persistencia. En este caso, el intervalo de confianza de la diferencia quedó por encima de cero.

Ahora bien, ¿qué representa esta mejora en términos concretos?

De los 128 casos de baja humedad, el modelo logró anticipar 114, mientras que la persistencia detectó 83.

Sin embargo, las falsas alertas también aumentaron, de 45 a 75.

Este resultado nos muestra que una mayor capacidad de detección también puede generar más falsas alertas. Por eso, para determinar el beneficio en el contexto de aplicación, sería necesario evaluar las consecuencias de ambos tipos de error.

## Diapositiva 19 (p20)
TIEMPO: 1:53 | ACUMULADO: 17:51

El tercer estudio buscó responder dos preguntas: si combinar diferentes modelos permitía mejorar las predicciones y cómo variaba el desempeño al aumentar los días de anticipación.

Para ello, se utilizó un ensamble mediante Soft Voting, que promedia las probabilidades calibradas de los tres modelos, y se evaluaron horizontes de uno, dos y tres días con datos de Pergamino de 2023.

En el gráfico de la izquierda podemos observar que, al aumentar el horizonte, disminuyó el MCC de todos los métodos. Además, el ensamble no obtuvo el mejor resultado en ninguno de los tres horizontes. Aunque su MCC fue superior al de la persistencia, los intervalos de confianza incluyeron el cero. Por eso, la mejora no fue concluyente.

Sin embargo, al analizar las predicciones a tres días, encontramos que el ensamble redujo los casos positivos no detectados de 31 a 7 respecto de la persistencia, aunque las falsas alertas aumentaron de 28 a 52.

Otro aspecto que se evaluó fue la confiabilidad de las probabilidades.

Si un modelo asigna probabilidades cercanas al 90 por ciento, esperaríamos que la condición predicha ocurriera aproximadamente en nueve de cada diez casos.

Sin embargo, para las 31 predicciones que se muestran en la diapositiva, la probabilidad media fue del 91,5 por ciento y la condición positiva ocurrió solamente en el 64,5 por ciento de los casos.

Es decir, en ese grupo, las probabilidades asignadas fueron mayores que la frecuencia con la que ocurrió la condición predicha.

Este estudio nos permite destacar dos aspectos: combinar modelos no garantiza mejores resultados y obtener probabilidades elevadas no significa necesariamente que estén bien calibradas.

El ensayo es exploratorio porque 2023 ya se había utilizado en análisis previos.

## Diapositiva 20 (p21)
TIEMPO: 1:39 | ACUMULADO: 19:30

El último estudio estuvo orientado a evaluar si la incorporación de correcciones humanas podía mejorar el desempeño predictivo.

Para ello, se introdujeron errores de manera controlada en el 10 por ciento de las etiquetas y se compararon tres escenarios.

En el primero se mantuvo el modelo original. En el segundo se actualizó con nuevos datos. Y en el tercero se incorporaron esos mismos datos junto con correcciones simuladas.

De esta manera, se pudo distinguir el aporte de los nuevos datos del aporte específico de las correcciones. Se evaluaron 362 casos de Pergamino de 2022, con cinco semillas.

El gráfico compara las actualizaciones con y sin correcciones. De las cinco ejecuciones, en tres se obtuvieron pequeñas mejoras y en dos el MCC disminuyó.

Por lo tanto, no se observó una mejora consistente. Estas diferencias son descriptivas: no se calcularon intervalos de incertidumbre.

Complementariamente, se realizó una prueba de interacción humana.

Un único operador, vinculado al desarrollo, revisó veinte registros, entre los cuales se habían introducido deliberadamente cuatro etiquetas incorrectas. El operador aceptó los veinte registros sin identificar esas inconsistencias. En esta prueba no se actualizó el modelo.

Si bien esta prueba no permite generalizar el comportamiento humano, nos deja una reflexión importante.

La retroalimentación humana constituye una fuente adicional de información y, como cualquier otra fuente, puede contener errores.

Por eso, no solo es importante incorporar la participación humana, sino también evaluar la calidad de esa información antes de utilizarla para actualizar los modelos.
