# Guion de defensa v28 (voz impersonal, 25 min hablados + 4 min de video)

**3.312 palabras habladas.** Exposición: 25:00 sin el video. Con el video (4:00): 29:00 en total. El tiempo por diapositiva es el que corresponde a su cantidad de palabras. a un ritmo de unas 132 palabras por minuto.

Cómo usarlo: no hace falta memorizarlo palabra por palabra. Lo importante es la idea de cada párrafo, los números y el orden. Los textos entre corchetes son indicaciones y no se leen.

## Mapa de tiempos

| Diap. | Título | Tiempo | Acumulado hablado | Acumulado con video |
|---|---|---|---|---|
| 1 | Portada | 0:31 | 0:31 | 0:31 |
| 2 | Contexto y motivación | 1:07 | 1:38 | 1:38 |
| 3 | Estado del arte | 0:52 | 2:30 | 2:30 |
| 4 | Síntesis y vacancia identificada | 0:48 | 3:18 | 3:18 |
| 5 | Objetivos y alcance del trabajo | 0:48 | 4:06 | 4:06 |
| 6 | Enfoque metodológico | 1:04 | 5:10 | 5:10 |
| 7 | Formulación del problema y fuentes de datos | 1:07 | 6:17 | 6:17 |
| 8 | Preparación y mecanismos de robustez | 0:59 | 7:16 | 7:16 |
| 9 | Diseño experimental y estrategia de modelado | 1:12 | 8:28 | 8:28 |
| 10 | Arquitectura de la solución | 1:02 | 9:30 | 9:30 |
| 11 | Registro de modelos y conservación de la información | 0:50 | 10:20 | 10:20 |
| 12 | Consulta del estado y tratamiento de incidencias | 0:34 | 10:54 | 10:54 |
| 13 | Reproducción histórica y disponibilidad temporal | 0:48 | 11:42 | 11:42 |
| 14 | Persistencia y trazabilidad del feedback | 0:48 | 12:30 | 12:30 |
| 15 | Integración del ensamble predictivo | 1:01 | 13:31 | 13:31 |
| 16 | Estrategia de evaluación | 0:54 | 14:25 | 14:25 |
| 17 | Evaluación de los mecanismos de robustez en Melchor Romero | 1:10 | 15:35 | 15:35 |
| 18 | Evaluación temporal en Pergamino | 2:07 | 17:42 | 17:42 |
| 19 | Evaluación del ensamble y del horizonte de anticipación | 1:23 | 19:05 | 19:05 |
| 20 | Evaluación de la retroalimentación y la recalibración | 1:22 | 20:27 | 20:27 |
| 21 | Alcance de la evidencia respecto de la hipótesis | 1:27 | 21:54 | 21:54 |
| 22 | Recorridos de demostración (video) | 0:31 | 22:25 | 26:25 |
| 23 | Conclusiones generales | 1:14 | 23:39 | 27:39 |
| 24 | Trabajo futuro | 0:53 | 24:32 | 28:32 |
| 25 | Cierre | 0:28 | 25:00 | 29:00 |

**Puntos de control (con cronómetro):** diapositiva 5 termina a los 4:06. La 9, a los 8:28. La 15, a los 13:31. La 17, a los 15:35. La 21, a los 21:54. La 22 (antes del video), a los 22:25. Si en la 9 vas más de 40 segundos atrasado o adelantado, ajustá en la 18 a la 21, que son las más largas.

**Si te pasás de tiempo:** recortá en la 7, la 8 y la 10 (podés decir solo el recorrido y las tres partes). **Si te sobra:** pausá más en los gráficos (17 a 20), que es donde conviene que el jurado mire.

## Cifras de referencia (no se leen, son para tenerlas a mano)

- Melchor Romero: 8 configuraciones, 5 semillas, 67 casos comunes de 2024 (39 positivos y 28 negativos). MCC: base −0,0135, sintéticos 0,0582, anomalías 0,0110, ambos −0,0706, escasez distribuida −0,0376, escasez reciente 0,1417. Cerca de 1/4 de los días sin observación original (cobertura 75,96 %).
- Pergamino, desarrollo 2015–2022: combinación 0,7080, regresión logística 0,6980, Random Forest 0,6954, Hist Gradient Boosting 0,6858. Margen práctico 0,05, se eligió la regresión logística por ser la más simple.
- Pergamino 2024–2025, 3 días: 728 casos, 128 positivos, MCC 0,66 frente a 0,57. Diferencia 0,0913, intervalo de 0,0227 a 0,1784. Modelo: 114 de 128 detectados y 75 falsas alertas. Persistencia: 83 detectados y 45 falsas alertas.
- Pergamino 2023, 3 días: 362 casos, 96 positivos, diferencia 0,0866, intervalo de −0,0146 a 0,2092. Intervalos de 95 %, remuestreo por bloques de 30 días, 5.000 remuestreos.
- Ensamble 2023, 3 días: omisiones 7 frente a 31, falsas alertas 52 frente a 28. 31 salidas entre 0,9 y 1: media 0,915 y proporción observada 0,645.
- Retroalimentación: 362 casos de 2022, 10 % de etiquetas alteradas, 5 semillas, diferencias −0,0339, 0,0084, 0,0071, 0,0044 y −0,0013. Operador: aceptó 20 de 20 y no identificó 4 etiquetas invertidas.
- Ensamble, ejemplo: 0,51, 0,51 y 0,01 dan 0,3433 (sin alerta).

---

## Guion

### Diapositiva 1. Portada

*0:31 - acumulado 0:31*

Buenas tardes. Antes de comenzar, quiero agradecer a los integrantes del jurado por su tiempo, a Camilo, mi director, por el acompañamiento durante todo el desarrollo del trabajo, y a quienes están presentes hoy.

El trabajo se titula «Arquitectura de inteligencia artificial para detección temprana de estrés hídrico en cultivos hortícolas bajo escenarios de escasez y variabilidad de datos». El punto de partida es el problema que lo motivó.

### Diapositiva 2. Contexto y motivación

*1:07 - acumulado 1:38*

El trabajo nace de una temática abordada en la cursada de Agricultura Digital, que despertó el interés por profundizar en ella. Una de las problemáticas fue la gestión del riego. Cuando el agua es insuficiente, se afectan el crecimiento, el rendimiento y la calidad del cultivo.

En muchos casos, la decisión de regar se apoya en la experiencia y en la observación directa, pero cuando los síntomas se ven, el cultivo ya puede haber empezado a sufrir. De ahí surge una primera pregunta: ¿es posible anticipar esas condiciones con inteligencia artificial?

Y aparece una segunda, menos evidente: ¿qué ocurre cuando los datos no son los ideales? La diapositiva contrasta una serie ideal, continua y completa, con una serie real, que puede tener faltantes, ruido, anomalías o pocos históricos. Disponer de mediciones no equivale a contar con información adecuada.

Sobre ese segundo escenario se puso el foco del trabajo.

### Diapositiva 3. Estado del arte

*0:52 - acumulado 2:30*

La revisión de antecedentes permitió ordenar el problema en cuatro componentes. El modelado predictivo anticipa condiciones futuras a partir de información histórica. La detección de anomalías identifica observaciones atípicas. Los datos sintéticos buscan compensar la disponibilidad limitada de información. Y la retroalimentación humana incorpora el conocimiento de un operador para revisar las predicciones.

Los antecedentes muestran además que ninguna familia de algoritmos es una solución general. La técnica adecuada depende de la cantidad de observaciones, de la estructura temporal, de la calidad de las etiquetas y de lo que se desea predecir, y una mayor complejidad no garantiza mejores resultados.

Cada componente tiene antecedentes propios. La pregunta es qué ocurre cuando se consideran juntos.

### Diapositiva 4. Síntesis y vacancia identificada

*0:48 - acumulado 3:18*

En el corpus analizado, estos cuatro componentes se habían estudiado por separado o en combinaciones parciales, y no se identificó un enfoque que los integrara para abordar este problema. Esa es la vacancia.

De ella surge la hipótesis que figura en la parte inferior: la combinación de los cuatro componentes puede mejorar la detección temprana frente a configuraciones de referencia, particularmente bajo escasez, ruido y variabilidad de datos.

Integrar técnicas no garantiza, por sí solo, un mejor resultado. Por eso, el trabajo se orientó a una pregunta: ¿qué aporta cada componente y qué ocurre al combinarlos? A esa pregunta se vuelve después de presentar los resultados.

### Diapositiva 5. Objetivos y alcance del trabajo

*0:48 - acumulado 4:06*

Sobre esa hipótesis se definió el objetivo general: diseñar, implementar y evaluar una arquitectura de inteligencia artificial que permita anticipar condiciones de baja humedad del suelo, como apoyo a la decisión.

Los objetivos específicos fueron preparar las series temporales, estimar la probabilidad de baja humedad a 3 días, comparar el efecto de los datos sintéticos y de las anomalías ante escasez y ruido, e integrar las alertas con la revisión humana y la trazabilidad.

Quedan fuera del alcance los sensores físicos, el control automático del riego y la validación agronómica en campo. El sistema aporta información para una decisión, no reemplaza a quien debe tomarla.

### Diapositiva 6. Enfoque metodológico

*1:04 - acumulado 5:10*

Metodológicamente, se trata de una investigación aplicada y cuantitativa, organizada con una adaptación de CRISP-DM y una estrategia incremental y modular. Esta elección responde a la incertidumbre inicial sobre los datos y los resultados posibles, y la modularidad permite activar o desactivar componentes para atribuir las diferencias a mecanismos concretos. En el esquema, las fuentes y los sensores son insumos, los mecanismos de inteligencia artificial son la contribución central y las alertas trazables son el apoyo a la decisión.

Hay una distinción que atraviesa toda la exposición. La factibilidad técnica consiste en lograr que los componentes se integren y funcionen. El desempeño predictivo, en demostrar que esa integración mejora las predicciones. Y la eficacia agronómica, en determinar si esas predicciones reducen el consumo de agua o mejoran el rendimiento.

El trabajo evalúa las dos primeras. La tercera queda fuera de su alcance.

### Diapositiva 7. Formulación del problema y fuentes de datos

*1:07 - acumulado 6:17*

Para evaluar los resultados con precisión, el problema se formuló como una clasificación binaria sobre series temporales. En un día dado, solo se dispone de información hasta ese día, y lo posterior no se utiliza. El modelo estima la probabilidad de que, 3 días después, la humedad del suelo esté por debajo del percentil 20 calculado con los datos de entrenamiento.

Ese percentil es una definición operativa y reproducible de baja humedad, no un diagnóstico agronómico de estrés hídrico. Tampoco debe confundirse con el umbral de decisión de 0,5, que luego convierte la probabilidad en una alerta.

Los datos corresponden a dos localizaciones de la provincia de Buenos Aires. En Melchor Romero, la humedad proviene de ESA CCI y, en Pergamino, de ERA5-Land, ambas con variables meteorológicas de NASA POWER. Son estimaciones satelitales y de reanálisis, sin sensores propios, y esa limitación se tiene presente al interpretar los resultados.

### Diapositiva 8. Preparación y mecanismos de robustez

*0:59 - acumulado 7:16*

Antes de modelar hubo que preparar los datos, con una prioridad: evitar la fuga de información, es decir, que el modelo acceda sin querer a información del futuro.

Las observaciones se organizaron en una grilla diaria por localización, con variables derivadas: retardos de 1, 2 y 3 días, y medias móviles de 3 y 7 días calculadas solo con datos pasados. Los faltantes de las entradas se completan hacia adelante, con la última observación válida, y la variable objetivo nunca se imputa.

Para la robustez se incorporaron dos mecanismos: Isolation Forest, que detecta anomalías sin necesidad de etiquetas, y datos sintéticos generados solo a partir del entrenamiento. Una observación anómala no se considera automáticamente un error.

Por último, el percentil y los parámetros de preparación se calculan exclusivamente con el entrenamiento.

### Diapositiva 9. Diseño experimental y estrategia de modelado

*1:12 - acumulado 8:28*

La estrategia de modelado tiene tres partes: los modelos, la decisión y la métrica.

Se eligieron tres modelos que representan estrategias de aprendizaje distintas. La regresión logística es una referencia lineal e interpretable. Random Forest combina muchos árboles y puede representar relaciones no lineales. Hist Gradient Boosting aprende en forma secuencial con árboles. Sobre ellos se construyó además un ensamble por Soft Voting. En Melchor Romero, Random Forest fue el predictor común a todas las configuraciones, para que las diferencias se atribuyan a los mecanismos de robustez y no al algoritmo.

La decisión es el umbral de 0,5: por debajo no hay alerta y por encima sí. La métrica principal es el coeficiente de correlación de Matthews, el MCC, porque considera los cuatro componentes de la matriz de confusión, y se acompaña de métricas complementarias.

La referencia es la persistencia, que supone que la condición actual se mantiene. Es simple, pero permite saber si la complejidad adicional aporta capacidad predictiva.

### Diapositiva 10. Arquitectura de la solución

*1:02 - acumulado 9:30*

Sobre esa base se diseñó la arquitectura, que se entiende mejor siguiendo el recorrido de la información. Las fuentes aportan las observaciones de humedad y las variables meteorológicas. Esa información se prepara, pasa por los controles de calidad, se transforma en las entradas de los modelos y termina en las alertas que se presentan al operador.

En términos tecnológicos son tres partes: una interfaz web con React y TypeScript, un servicio de aplicación con FastAPI que reúne ingesta, calidad, predicción y retroalimentación humana, y una capa de almacenamiento y trazabilidad, con MLflow, PostgreSQL y MinIO. Todo se integra con Docker Compose, en un entorno local reproducible pensado para evaluación y demostración.

El criterio fue mantener los componentes desacoplados, para poder cambiar un predictor o sumar un mecanismo sin reconstruir el resto. Más adelante, el video permitirá verlos funcionando.

### Diapositiva 11. Registro de modelos y conservación de la información

*0:50 - acumulado 10:20*

La trazabilidad es un aspecto central. Cuando los modelos pueden actualizarse, no alcanza con conocer la última versión: hay que saber qué versión produjo cada predicción. MLflow registra los modelos y sus versiones, PostgreSQL conserva la información descriptiva, MinIO almacena los archivos de los modelos y las series se guardan en Parquet.

Por ejemplo, si una alerta fue emitida por una primera versión y luego hubo una recalibración, esa alerta sigue ligada a la versión original, y los datos de la recalibración se identifican con una huella de su contenido. Eso permite reconstruir las actualizaciones.

Pero reconstruir una actualización no demuestra que haya mejorado el modelo. Eso exige una evaluación independiente.

### Diapositiva 12. Consulta del estado y tratamiento de incidencias

*0:34 - acumulado 10:54*

También era necesario definir qué ocurre cuando no se dan las condiciones para predecir. Ante una solicitud de pronóstico, la arquitectura verifica que haya historial suficiente y que las entradas cumplan el contrato de uso del predictor. Si se cumple, emite una alerta trazable. Si no, bloquea la inferencia e informa la causa.

La distinción es importante: una alerta negativa es una clasificación del modelo, mientras que un error de procesamiento no significa ausencia de riesgo.

### Diapositiva 13. Reproducción histórica y disponibilidad temporal

*0:48 - acumulado 11:42*

¿Cómo mostrar el comportamiento de la arquitectura sin sensores transmitiendo en tiempo real? Con una reproducción histórica que usa un reloj simulado. Antes de la fecha de emisión, la predicción no está disponible. Desde esa fecha, se muestra la predicción registrada. Y recién cuando el reloj llega a la fecha objetivo se revela lo observado, si existe. Así se reproduce algo propio del problema: al predecir, todavía no se conoce el resultado.

Avanzar el reloj no reentrena ni vuelve a ejecutar el modelo, porque la predicción archivada permanece fija. Además, se conserva la procedencia de cada dato: medido, imputado, sin dato en la fuente o no determinado.

### Diapositiva 14. Persistencia y trazabilidad del feedback

*0:48 - acumulado 12:30*

La retroalimentación humana se implementó en dos circuitos que conviene no mezclar.

El primero es la reproducción histórica, de carácter demostrativo: cuando la observación está disponible, el operador revisa la predicción archivada y registra su evaluación, que queda vinculada a la predicción sin modificar ningún modelo. Estas revisiones no alimentan la recalibración.

El segundo es la aplicación base, donde ocurre la recalibración: cuando una alerta rechazada tiene una etiqueta corregida, una operación explícita ajusta una copia del modelo y registra una nueva versión.

No se implementó aprendizaje autónomo, porque no puede asumirse que toda corrección humana sea correcta. Esa decisión de diseño cobra relevancia en la evaluación.

### Diapositiva 15. Integración del ensamble predictivo

*1:01 - acumulado 13:31*

El último componente es el ensamble de los tres modelos. Cada uno produce una probabilidad que pasa por su propio calibrador, y las tres se promedian con un peso de un tercio cada una. Si el promedio es mayor o igual que 0,5, se emite la alerta, y si falta algún componente, ese horizonte se informa como no disponible.

Se eligió Soft Voting y no votación por mayoría para conservar la magnitud de las probabilidades. Por ejemplo, con salidas de 0,51, 0,51 y 0,01, dos modelos votan positivo, pero el promedio es 0,34 y no se emite alerta. Para Pergamino se prepararon 9 modelos y 9 calibradores, por las tres familias de algoritmos y los horizontes de 1, 2 y 3 días.

Con esto, la integración técnica queda resuelta. Falta saber si aporta capacidad predictiva.

### Diapositiva 16. Estrategia de evaluación

*0:54 - acumulado 14:25*

Hasta aquí se describió lo construido. Desde esta diapositiva comienza la evaluación, organizada en cuatro estudios, cada uno con una pregunta. En Melchor Romero, qué efecto tienen los datos sintéticos, las anomalías, la escasez y el ruido. En Pergamino, cómo se comportan los modelos en períodos posteriores a los de entrenamiento. Tercero, si combinar modelos y ampliar el horizonte de 1 a 3 días ayuda. Y cuarto, qué efecto tienen las correcciones humanas.

En todos, positivo significa humedad por debajo del percentil 20 del entrenamiento, la métrica principal es el MCC y la referencia es la persistencia. Y se distingue entre evidencia, lo que los datos sostienen, e indicio, lo que sugiere seguir investigando pero no alcanza para afirmar.

### Diapositiva 17. Evaluación de los mecanismos de robustez en Melchor Romero

*1:10 - acumulado 15:35*

El primer estudio evaluó si los datos sintéticos y las anomalías mejoran las predicciones cuando hay escasez. Se compararon 8 configuraciones con 5 semillas sobre 67 casos comunes de 2024, y el gráfico muestra el MCC medio de 6 de ellas.

No hubo mejoras uniformes. La configuración base quedó cerca de cero, apenas por debajo. Con sintéticos y con anomalías por separado, los valores fueron algo superiores, y al combinarlos el resultado fue más bajo que el de la base.

Un resultado llamó la atención: con selecciones de igual tamaño pero distribuidas distinto en el tiempo, la escasez reciente alcanzó un MCC de 0,14, y la distribuida, de aproximadamente menos 0,04. Es un indicio, no una conclusión: corresponde a una sola localidad y un solo año, sin intervalo de incertidumbre, y con cerca de una cuarta parte de los días sin observación original. Sugiere que importa no solo cuántos datos hay, sino cuándo ocurrieron.

### Diapositiva 18. Evaluación temporal en Pergamino

*2:07 - acumulado 17:42*

El segundo estudio, en Pergamino, evaluó cómo se comportan los modelos en períodos que no vieron. Se hicieron dos cortes: con datos hasta 2022 se evaluó 2023, y con datos hasta 2023 se evaluaron 2024 y 2025. En el desarrollo, ninguna de las tres familias mostró una superioridad estable, y con el margen práctico de 0,05 definido de antemano se aplicó el criterio previsto de elegir la más simple, la regresión logística, que se comparó con la persistencia.

Antes de los números, una aclaración sobre los intervalos. Son intervalos del 95 % para la diferencia de MCC respecto de la persistencia, calculados por remuestreo de bloques de 30 días. Si incluyen el cero, con estos datos no puede establecerse una diferencia concluyente, lo que no significa que no exista ni que lo observado se deba al azar. Si no lo incluyen, hay evidencia favorable en esa serie y en ese período, aunque eso no implica utilidad práctica.

En 2024 y 2025, a 3 días, sobre 728 casos, el MCC fue de 0,66 frente a 0,57 de la persistencia. La diferencia, de unos 0,09, tiene un intervalo de aproximadamente 0,02 a 0,18, que no incluye el cero. En 2023 la diferencia fue similar, pero su intervalo, de aproximadamente menos 0,01 a 0,21, sí lo incluye, por lo que ese resultado no es concluyente.

Además, el modelo detectó 114 de los 128 casos positivos, frente a 83 de la persistencia, pero con 75 falsas alertas en lugar de 45. No se asignó costo a cada tipo de error, de modo que esta mejora no se traslada al riego. Es un análisis retrospectivo y exploratorio.

### Diapositiva 19. Evaluación del ensamble y del horizonte de anticipación

*1:23 - acumulado 19:05*

El tercer estudio evaluó el ensamble y el horizonte de anticipación, en Pergamino sobre 2023. Se esperaba que combinar modelos aportara robustez, pero no apareció una superioridad sistemática: el ensamble no alcanzó el mayor MCC en ningún horizonte, y los intervalos de su diferencia con la persistencia incluyen el cero en los tres, es decir, sin una diferencia concluyente.

Lo que sí aparece es un intercambio entre detección y falsas alertas. A 3 días, el ensamble omitió 7 casos positivos frente a 31 de la persistencia, pero emitió 52 falsas alertas frente a 28.

Hay otro aspecto a considerar: la lectura de las salidas. Si las probabilidades estuvieran bien calibradas, a salidas cercanas a 0,9 les corresponderían aciertos en nueve de cada diez casos. Sin embargo, en las 31 predicciones con salidas entre 0,9 y 1, la media fue de unos 0,92 y la condición positiva ocurrió en cerca de 0,65. Las salidas altas sobreestimaron la frecuencia observada, y por eso no se interpretan como porcentajes de riesgo validados. Además, 2023 ya había intervenido en análisis previos, así que este estudio es exploratorio.

### Diapositiva 20. Evaluación de la retroalimentación y la recalibración

*1:22 - acumulado 20:27*

El cuarto estudio evaluó si usar correcciones humanas para reajustar el modelo lo mejora. Se compararon tres condiciones: sin información adicional, reajustado con datos nuevos pero sin correcciones, y reajustado con esos mismos datos más las correcciones, con un 10 % de etiquetas alteradas de forma controlada. Se evaluaron 362 casos de Pergamino de 2022, con 5 semillas. El gráfico muestra la diferencia de MCC por semilla: tres positivas y dos negativas, todas pequeñas. No hubo una mejora uniforme.

También se hizo una prueba con una persona. Un operador revisó 20 registros, los aceptó todos y no identificó ninguna de las 4 etiquetas invertidas deliberadamente. Debe leerse con cautela: el operador estaba vinculado con el desarrollo y tenía a la vista la observación posterior y el umbral. Es una advertencia sobre el diseño de la prueba, no una conclusión sobre las personas.

Aun así, deja una reflexión: incorporar a una persona no garantiza que su información sea correcta. La corrección humana es una fuente más de información y, como cualquier otra, puede contener errores. Su calidad es una línea que merece investigarse.

### Diapositiva 21. Alcance de la evidencia respecto de la hipótesis

*1:27 - acumulado 21:54*

Con los cuatro estudios presentados, se retoma la pregunta del comienzo: ¿integrar estos componentes mejora la detección temprana bajo escasez, ruido y variabilidad de datos? La evidencia no respaldó la hipótesis en su formulación general.

La diapositiva ordena lo hallado en tres columnas. Se logró implementar una arquitectura con factibilidad técnica y registrar la retroalimentación de forma trazable. Los resultados fueron mixtos o condicionados: los datos sintéticos y las anomalías no mostraron mejoras uniformes y, combinados, quedaron por debajo de la base. El ensamble no tuvo una superioridad sistemática y, en Pergamino, hubo más detección, pero también más falsas alertas. Y la hipótesis no quedó respaldada en su formulación general, también porque las correcciones no mostraron una mejora uniforme.

Esto no significa que la hipótesis sea falsa en todo contexto, sino que los datos y los períodos estudiados no la sostienen. Además, hay limitaciones: fuentes satelitales y de reanálisis en lugar de sensores propios, un umbral relativo que no es un diagnóstico, cerca de una cuarta parte de los días de Melchor Romero con entradas completadas, correcciones simuladas con un solo operador, y ausencia de medición del ahorro de agua o del rendimiento.

### Diapositiva 22. Recorridos de demostración (video)

*0:31 hablado + 4:00 de video - acumulado hablado 22:25, con video 26:25*

Para ver cómo quedaron integrados los componentes, se presenta un video de 4 minutos. Muestra los recorridos históricos de Pergamino y de Melchor Romero, con el reloj simulado, la predicción que permanece fija y la revisión humana registrada por separado, y un laboratorio con sensores simulados.

[INICIAR EL VIDEO. No se habla durante la reproducción, 4:00.]

[AL TERMINAR EL VIDEO] El video mostró una arquitectura funcional, que conserva la trazabilidad de las predicciones y de las intervenciones realizadas. Quedan entonces las conclusiones.

### Diapositiva 23. Conclusiones generales

*1:14 - acumulado 23:39*

Tres ideas resumen el trabajo. Primera: que una arquitectura funcione no es lo mismo que mejore la predicción. Se implementó una arquitectura modular y trazable, pero la evidencia no permitió demostrar una mejora atribuible a la combinación de componentes, y la eficacia agronómica quedó fuera de lo evaluado.

Segunda: cuando los datos son limitados, importa no solo cuántos hay sino cómo se distribuyen en el tiempo. Es un indicio que merece investigarse, no una regla general.

Tercera: la anticipación debe leerse junto con los errores de clasificación y la interpretación de las salidas. En Pergamino, de forma retrospectiva, hubo más detección que con la persistencia a costa de más falsas alertas, y las salidas altas no son porcentajes de riesgo validados.

Estas conclusiones valen para los datos y los períodos estudiados. No constituyen un fracaso: la propuesta se sometió a una evaluación experimental que delimitó con evidencia dónde la hipótesis no se sostiene y qué habría que cambiar para volver a ponerla a prueba.

### Diapositiva 24. Trabajo futuro

*0:53 - acumulado 24:32*

El trabajo es el punto de partida de una línea de investigación sobre arquitecturas de inteligencia artificial capaces de adaptarse a escenarios donde la información es limitada, cambia con el tiempo y requiere participación humana.

Para volver a contrastar la hipótesis con mayor rigor haría falta una campaña independiente, con un protocolo definido antes de ver los resultados, referencias agronómicas y especialistas del dominio. También, medir la disponibilidad real de los datos y sus errores, calibrar con datos separados y realizar una prueba prospectiva.

Un punto particularmente interesante es la calidad de la retroalimentación humana: estudiarla con participantes ajenos al desarrollo y definir con qué criterios se acepta, se rechaza o se revierte una actualización del modelo.

### Diapositiva 25. Cierre

*0:28 - acumulado 25:00*

Para terminar, quiero agradecer nuevamente a Camilo por el acompañamiento durante todo este proceso, a los integrantes del jurado por su tiempo y a todos los que me acompañaron en esta etapa de formación.

Fue una experiencia de mucho aprendizaje y el punto de partida de una línea de investigación que espero seguir profundizando.

Muchas gracias. Quedo a disposición para las consultas.
