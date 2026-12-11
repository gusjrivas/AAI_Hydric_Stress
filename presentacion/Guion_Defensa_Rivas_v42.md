# Guion de defensa v42 (notas del orador vigentes en Google Slides)

Trabajo Final, Maestría en Inteligencia Artificial (FIUBA). Texto idéntico a las notas cargadas en la presentación. Contenido de las diapositivas sin modificar.

- Voz impersonal; primera persona solo en agradecimientos y cierre.
- Extensión: unas 3.630 palabras habladas. Los encabezados suman 28:25 con el video (4:00). A 150 palabras por minuto son unos 24:15 hablados y 28:15 en total. A 140 son unos 26:00 hablados y 30:00 en total. Con ritmo más lento se pasa del máximo de 30:00.
- Cambios sobre v41: diapositiva 9 explica precisión, exhaustividad, F1, ROC y AP; las diapositivas 5 y 6 reflejan ediciones hechas directamente en Google Slides.
- Máximo absoluto de 30:00; mínimo de 27:00 en total.
- Cuando la diapositiva ya muestra una frase escrita, no se la anuncia por su ubicación. La referencia de lugar se reserva para recuadros, gráficos y esquemas.
- En la diapositiva 16 se aclara el modelo y la referencia de cada estudio. En el cuarto estudio, Random Forest surge del código del repositorio (`src/experiment_runner/scientific_auxiliary/auxiliary_hitl_v1.py`, línea 485), no de la memoria.
- Orden de la presentación: el video (guion 22) está en la posición 16 de la presentación; el guion sigue el orden de exposición.

---

## Diapositiva 1. Portada

**Tiempo:** 0:25 | **Acumulado:** 0:25

Buenas tardes. Antes de comenzar, quiero agradecer a los integrantes del jurado por su tiempo, a Camilo, mi director, por el acompañamiento durante todo el desarrollo del trabajo, y a quienes están presentes hoy.

El trabajo se titula «Arquitectura de inteligencia artificial para detección temprana de estrés hídrico en cultivos hortícolas bajo escenarios de escasez y variabilidad de datos».

---

## Diapositiva 2. Problema y motivación

**Tiempo:** 1:06 | **Acumulado:** 1:31

Cuando una planta sufre por falta de agua, el daño puede empezar antes de que se note. El trabajo nace de una temática abordada en la cursada de Agricultura Digital, que despertó el interés por profundizar en ella. Una de sus problemáticas fue la gestión del riego: sin agua suficiente, se afectan el crecimiento, el rendimiento y la calidad.

En muchos casos, el riego se decide por experiencia y observación directa. El problema es el momento: cuando los síntomas se ven, el cultivo ya puede haber empezado a sufrir. De ahí surge una primera pregunta: ¿es posible anticipar esas condiciones con inteligencia artificial?

Y aparece una segunda, menos evidente: ¿qué ocurre cuando los datos no son los ideales? La diapositiva contrasta una serie ideal, continua y completa, con una real, con ruido, picos y tramos sin datos, que son las franjas sombreadas. Tener mediciones no equivale a tener información adecuada, y ese segundo escenario es el foco del trabajo.

---

## Diapositiva 3. Antecedentes

**Tiempo:** 0:51 | **Acumulado:** 2:22

¿Qué herramientas ofrece la literatura para un problema así? La revisión de antecedentes ordenó cuatro componentes. El modelado predictivo anticipa condiciones futuras a partir de información histórica. La detección de anomalías identifica observaciones atípicas. Los datos sintéticos buscan compensar la falta de datos. Y la retroalimentación humana incorpora el conocimiento de un operador para revisar las predicciones.

Además, ninguna familia de algoritmos es una solución general: la técnica adecuada depende de la cantidad de observaciones, de la estructura temporal, de la calidad de las etiquetas y de lo que se desea predecir, y una mayor complejidad no garantiza mejores resultados.

Cada componente tiene su camino recorrido. Pero ningún antecedente los integró. ¿Qué significa eso para este trabajo?

---

## Diapositiva 4. Hipótesis

**Tiempo:** 0:49 | **Acumulado:** 3:11

Significa que hay un espacio sin explorar. El recuadro central lo resume: los cuatro componentes se habían estudiado por separado o en combinaciones parciales, y no se identificó un enfoque que los integrara para abordar este problema. Allí está la vacancia.

De aquí surge la hipótesis: la combinación de los cuatro componentes puede mejorar la detección temprana frente a configuraciones de referencia, particularmente bajo escasez, ruido y variabilidad de datos.

Pero integrar técnicas no garantiza un mejor resultado. La pregunta del trabajo es qué aporta cada componente y qué ocurre al combinarlos, y queda abierta hasta presentar los resultados. Para responderla, primero hay que fijar qué se va a construir y hasta dónde.

---

## Diapositiva 5. Objetivos y alcance

**Tiempo:** 0:55 | **Acumulado:** 4:06

Con esa hipótesis como punto de partida, el objetivo general fue diseñar, implementar y evaluar una arquitectura de inteligencia artificial que permita anticipar condiciones de baja humedad del suelo, como apoyo a la decisión.

Los objetivos específicos fueron cuatro: preparar las series temporales, estimar la probabilidad de baja humedad a 3 días, comparar el efecto de los sintéticos y de las anomalías ante escasez y ruido, e integrar alertas, revisión humana y trazabilidad.

Quedan fuera los sensores físicos, el control automático del riego y la validación agronómica en campo. El sistema aporta información para una decisión, no reemplaza a quien debe tomarla. Con el alcance claro, queda ver cómo se llevó adelante.

---

## Diapositiva 6. Enfoque metodológico

**Tiempo:** 0:58 | **Acumulado:** 5:04

El esquema superior ordena el recorrido: las fuentes y los sensores son los insumos, los mecanismos de inteligencia artificial son la contribución central y la alerta trazable es el apoyo a la decisión.

La investigación es aplicada y cuantitativa, con una adaptación de CRISP-DM y una estrategia incremental y modular, que permite activar o desactivar componentes para atribuir las diferencias a mecanismos concretos.

La última tarjeta resume la distinción que atraviesa toda la exposición. La factibilidad técnica es lograr que los componentes se integren y funcionen. El desempeño predictivo, demostrar que esa integración mejora las predicciones. La eficacia agronómica, determinar si reduce el consumo de agua o mejora el rendimiento. El trabajo evalúa las dos primeras. La tercera queda fuera de su alcance. Y para evaluar las dos primeras, hay que formular el problema.

---

## Diapositiva 7. Formulación del problema

**Tiempo:** 0:56 | **Acumulado:** 6:00

El problema se formuló como una clasificación binaria sobre series temporales, como muestra la línea de tiempo. En un día t, solo se dispone de información hasta t, y lo posterior no se utiliza. Con esa información se estima la probabilidad de que, dentro de 3 días, la humedad del suelo quede dentro del 20 % más seco de los valores del período de entrenamiento. Ese límite se llama percentil 20.

El percentil es una definición operativa y reproducible de baja humedad, no un diagnóstico agronómico de estrés hídrico. Y no debe confundirse con el umbral de 0,5, que convierte la probabilidad en alerta.

Los datos son de Melchor Romero, con humedad de ESA CCI, y de Pergamino, con ERA5-Land, ambas con variables de NASA POWER: estimaciones satelitales y de reanálisis, sin sensores propios. Falta prepararlos sin que el modelo vea el futuro.

---

## Diapositiva 8. Preparación de datos

**Tiempo:** 0:45 | **Acumulado:** 6:45

La prioridad antes de modelar fue evitar la fuga de información: que el modelo acceda, sin querer, a datos del futuro. El esquema recorre tres bloques: ingesta, preparación temporal y robustez.

La preparación arma un registro por día y por localización. Cada día se describe con lo que pasó 1, 2 y 3 días antes y con los promedios de los últimos 3 y 7 días, siempre con datos pasados. Si falta un dato de entrada, se completa con el último valor conocido. Lo que se quiere predecir nunca se completa. En la robustez, Isolation Forest detecta anomalías sin etiquetas y los sintéticos se generan solo con el entrenamiento.

Con los datos listos, la pregunta es qué modelos usar y cómo juzgarlos.

---

## Diapositiva 9. Diseño experimental y estrategia de modelado

**Tiempo:** 1:20 | **Acumulado:** 8:05

El diseño se resume en un motor, una decisión y un juez.

El motor son tres modelos con estrategias de aprendizaje distintas: la regresión logística, una referencia lineal e interpretable, Random Forest, que combina muchos árboles y representa relaciones no lineales, e Hist Gradient Boosting, que aprende en forma secuencial con árboles. Y sobre ellos, un ensamble por Soft Voting. En Melchor Romero, Random Forest fue el predictor común, para atribuir las diferencias a los mecanismos de robustez y no al algoritmo.

La decisión es el umbral de 0,5: por debajo no hay alerta y por encima sí. El juez es la métrica: el coeficiente de correlación de Matthews, MCC. Resume en un solo número los aciertos y los dos tipos de error, las falsas alertas y los casos omitidos. Vale 1 si todo es perfecto y cerca de 0 si el modelo no distingue nada.

Lo complementan otras métricas. La precisión indica qué proporción de las alertas emitidas fue acertada. La exhaustividad, qué proporción de los casos positivos se detectó. F1 resume ambas en un solo número. Y el ROC y la precisión promedio, AP, miran qué tan bien el modelo ordena los casos, a través de distintos umbrales y no solo con el 0,5. La referencia es la persistencia, que supone que la condición actual se mantiene.

Queda ver sobre qué arquitectura corre todo.

---

## Diapositiva 10. Arquitectura de la solución

**Tiempo:** 0:40 | **Acumulado:** 8:45

La arquitectura se lee de izquierda a derecha, dentro de Docker Compose, como un prototipo local de demostración. El usuario consulta y revisa las alertas en una interfaz web, que se comunica con el servicio de aplicación, con cuatro módulos: ingesta, calidad, predicción y retroalimentación humana.

Ese servicio se conecta por API con MLflow, que registra los modelos, apoyado en PostgreSQL para los metadatos y en MinIO para los artefactos. Debajo, los datos locales en Parquet.

Los componentes están desacoplados, para cambiar un predictor o sumar un mecanismo sin reconstruir el resto. Pero una arquitectura que actualiza modelos necesita recordar qué hizo cada uno.

---

## Diapositiva 11. Versionado y trazabilidad

**Tiempo:** 0:42 | **Acumulado:** 9:27

Cuando los modelos pueden actualizarse, no alcanza con conocer la última versión: hay que saber qué versión produjo cada predicción. MLflow registra los modelos y sus versiones, y los demás componentes guardan los metadatos, los archivos y las series.

Como muestra el esquema, si una alerta fue emitida por el modelo V1 y luego, tras las revisiones humanas aplicadas, una recalibración dio origen a V2, esa alerta sigue ligada a V1. Pero, como aclara la propia diapositiva, el registro de versiones documenta la actualización, no demuestra una mejora de desempeño. Eso exige una evaluación independiente. Queda otro caso: cuando no se puede predecir.

---

## Diapositiva 12. Cuando no se puede predecir

**Tiempo:** 0:39 | **Acumulado:** 10:06

¿Qué ocurre cuando no se dan las condiciones para predecir? Ante una solicitud de pronóstico, el flujo plantea dos preguntas: si hay historial suficiente y si el predictor admite lo que se le pide, es decir, las variables de entrada y el horizonte para los que fue ajustado. Si ambas son afirmativas, se ejecuta la inferencia y se emite una alerta trazable, con probabilidad, fecha y modelo. Si no, se bloquea la inferencia y se informa la causa.

Una alerta negativa es una clasificación del modelo. Un error de procesamiento no significa ausencia de riesgo. Queda por ver cómo mostrar todo esto sin sensores en tiempo real.

---

## Diapositiva 13. Reproducción histórica

**Tiempo:** 0:44 | **Acumulado:** 10:50

¿Cómo mostrar el comportamiento de la arquitectura sin sensores transmitiendo en tiempo real? Con una reproducción histórica que usa un reloj simulado. Antes del origen, es decir, de la fecha de emisión, la predicción no está disponible. Desde el origen, se muestra la clase predicha. Y recién cuando el reloj llega a la fecha objetivo se revela lo observado, si existe. Así se reproduce algo propio del problema: al predecir, todavía no se conoce el resultado.

La predicción archivada permanece fija, sin reentrenar ni volver a ejecutar el modelo, y se conserva la procedencia de cada dato. Falta el último componente: la retroalimentación humana.

---

## Diapositiva 14. Retroalimentación humana

**Tiempo:** 0:43 | **Acumulado:** 11:33

La retroalimentación humana se implementó en dos circuitos que conviene no mezclar.

El primero es la reproducción histórica, demostrativa: cuando la observación está disponible, el operador revisa la predicción archivada, y su evaluación queda vinculada a la predicción sin modificar ningún modelo. Estas revisiones no alimentan la recalibración.

El segundo es el circuito de la aplicación, donde sí ocurre la recalibración: cuando una alerta rechazada tiene una etiqueta corregida, una operación explícita ajusta una copia del modelo y registra una nueva versión.

No se implementó aprendizaje autónomo, porque no puede asumirse que toda corrección humana sea correcta. Esa decisión de diseño cobra relevancia en la evaluación.

---

## Diapositiva 15. Ensamble

**Tiempo:** 0:46 | **Acumulado:** 12:19

El último componente es el ensamble. Cada modelo produce una probabilidad, que se ajusta para que se parezca a lo que realmente ocurre, y las tres se promedian con un peso de un tercio cada una. Si el promedio es mayor o igual que 0,5, se emite la alerta, y si falta un componente, ese horizonte se informa como no disponible.

Se eligió Soft Voting, y no votación por mayoría, para conservar la magnitud de las probabilidades. Por ejemplo, con salidas de 0,51, 0,51 y 0,01, dos modelos votan positivo, pero el promedio es 0,34 y no se emite alerta.

Falta saber si el ensamble aporta capacidad predictiva, y eso es lo que se evalúa a continuación.

---

## Diapositiva 16. Estrategia de evaluación (cuatro estudios)

**Tiempo:** 1:20 | **Acumulado:** 13:39

Hasta aquí se describió lo construido. Ahora, cómo se evaluó. Hay cuatro estudios, y en cada uno conviene tener claras tres cosas: qué se pregunta, con qué modelo y contra qué se compara.

El primero, en Melchor Romero: ¿ayudan los datos sintéticos y las anomalías cuando hay pocos datos? Se usa Random Forest y se compara contra Random Forest solo, sin esos agregados.

El segundo, en Pergamino: ¿cómo se comporta un modelo en períodos que no vio? Se usa la regresión logística y se compara contra la persistencia.

El tercero, también en Pergamino: ¿ayuda combinar los tres modelos? Se usa el ensamble y se compara contra cada modelo y contra la persistencia.

El cuarto: ¿mejoran las correcciones humanas al modelo? Se usa Random Forest y se compara contra el mismo modelo sin correcciones.

La idea es simple. Cuando se mide el efecto de un agregado, se compara contra el mismo modelo sin él. Cuando se mide si el modelo sirve, se compara contra la persistencia, la regla que supone que la condición actual se mantiene.

En todos, positivo significa humedad por debajo del percentil 20 del entrenamiento y la métrica principal es el MCC. Y se distingue entre evidencia, lo que los datos sostienen, e indicio, lo que solo sugiere seguir investigando.

---

## Diapositiva 17. Primer estudio (Melchor Romero)

**Tiempo:** 1:43 | **Acumulado:** 15:22

El primer estudio parte de una pregunta concreta: ¿los datos sintéticos y las anomalías mejoran las predicciones cuando hay escasez? Aquí escasez significa menos ejemplos para entrenar: 99 en lugar de 199, y no días faltantes en el calendario. Esos 99 se eligieron de dos maneras, distribuidos a lo largo de todo el período de entrenamiento o concentrados en su tramo más reciente.

Para medir el aporte de cada componente hace falta un punto de comparación: Random Forest solo, entrenado con los 199 ejemplos completos, sin datos sintéticos y sin detección de anomalías. En el gráfico es la barra que dice Base. Se compararon 8 configuraciones con 5 repeticiones sobre 67 casos comunes de 2024, y el gráfico muestra el MCC medio de 6 de ellas.

No hubo mejoras uniformes. Random Forest solo, la barra Base, quedó cerca de cero. Con sintéticos y con anomalías por separado, los valores fueron algo superiores. Al combinarlos, el resultado fue más bajo que el de Random Forest solo.

El resultado más marcado corresponde a las dos barras inferiores. Con los mismos 99 ejemplos, la mitad más reciente del entrenamiento alcanzó un MCC de 0,14, y la mitad distribuida, de menos 0,04. Es un indicio, no una conclusión: una sola localidad, un solo año, sin una medida de la incertidumbre y con cerca de una cuarta parte de los días sin observación original. Sugiere que importa no solo cuántos datos hay, sino cuándo ocurrieron. Queda ver qué pasa con más historia y en períodos posteriores.

---

## Diapositiva 18. Segundo estudio (Pergamino)

**Tiempo:** 1:56 | **Acumulado:** 17:18

El segundo estudio, en Pergamino, evalúa si un modelo simple le gana a la persistencia en períodos que no vio. Hay dos cortes: con datos hasta 2022 se evalúa 2023, y con datos hasta 2023 se evalúan 2024 y 2025.

¿Con qué modelo? Durante el desarrollo se compararon cuatro opciones: la regresión logística, Random Forest, Hist Gradient Boosting y el promedio de los tres. Dieron valores muy parecidos, entre 0,69 y 0,71. Antes de mirar los resultados se había fijado un margen de 0,05 para considerar que una opción era realmente distinta. Las diferencias fueron menores, así que se eligió la más simple: la regresión logística.

Primer resultado. En 2024 y 2025, a 3 días y sobre 728 casos, el MCC fue de 0,66 frente a 0,57 de la persistencia. Una diferencia de unos 0,09.

¿Cuánta confianza da esa diferencia? Para eso están los intervalos del 95 %: un rango de valores compatibles con los datos para la diferencia de MCC respecto de la persistencia. En 2024 y 2025 va de 0,02 a 0,18, todo por encima del cero: hay evidencia favorable en ese período, sin que eso implique utilidad práctica. En 2023 la diferencia fue parecida, pero el rango va de menos 0,01 a 0,21 e incluye el cero. Con esos datos no se puede establecer una diferencia concluyente, y eso no significa que no exista.

Segundo resultado, el gráfico. El modelo detectó 114 de los 128 casos positivos, frente a 83 de la persistencia. A cambio, emitió 75 falsas alertas en lugar de 45. No se asignó costo a cada tipo de error, así que esta mejora no se traslada al riego. Es un análisis retrospectivo y exploratorio. Queda ver si combinar los tres modelos mejora este resultado.

---

## Diapositiva 19. Tercer estudio (ensamble y horizonte)

**Tiempo:** 1:24 | **Acumulado:** 18:42

El tercer estudio responde dos preguntas: si combinar los tres modelos mejora la predicción y qué pasa cuando se intenta anticipar más días. Se evaluó en Pergamino sobre 2023.

Primero, el gráfico de la izquierda. A más días de anticipación, el MCC baja en todos los modelos. Y el ensamble no es el mejor en ningún horizonte. No apareció una ventaja sistemática, y los intervalos de su diferencia con la persistencia incluyen el cero: con estos datos no se puede establecer una diferencia.

Segundo, el gráfico de la derecha, a 3 días. El ensamble dejó pasar menos casos: omitió 7, frente a 31 de la persistencia. Pero emitió más falsas alertas: 52, frente a 28. Es decir, detecta más a costa de avisar de más.

Tercero, el recuadro naranja, que explica qué significan los números que da el modelo. Si se toman las 31 veces en que el ensamble dio un valor muy alto, entre 0,9 y 1, el promedio fue 0,915: parecía estar seguro en más del 90 %. Pero la baja humedad ocurrió en 0,645 de esos casos, poco menos de dos de cada tres. Es como un pronóstico que anuncia 90 % de probabilidad de lluvia y llueve dos de cada tres veces. Por eso esos valores altos no deben leerse como porcentajes de riesgo.

Por último, 2023 ya se había usado en análisis previos, así que este estudio es exploratorio. Falta el cuarto: ¿ayuda la corrección humana?

---

## Diapositiva 20. Cuarto estudio (retroalimentación humana)

**Tiempo:** 1:19 | **Acumulado:** 20:01

El cuarto estudio evaluó si usar correcciones humanas para reajustar el modelo lo mejora. Se compararon tres condiciones: sin información adicional, reajustado con datos nuevos, y reajustado con esos datos más las correcciones, con un 10 % de etiquetas alteradas de forma controlada. Se evaluaron 362 casos de Pergamino de 2022, con 5 repeticiones. El gráfico muestra, por repetición, la diferencia de MCC con y sin correcciones: tres positivas, de entre 0,004 y 0,008, y dos negativas, la mayor la de la repetición 0, de menos 0,034. No hubo una mejora uniforme.

También se hizo una prueba con una persona. Un operador revisó 20 registros. Aceptó los 20 y no identificó ninguna de las 4 etiquetas invertidas deliberadamente: son las dos cifras que se ven en la diapositiva, 20 de 20 y 0 de 4. Debe leerse con cautela: el operador estaba vinculado con el desarrollo y tenía a la vista la observación posterior y el umbral.

Aun así, deja una reflexión: incorporar a una persona no garantiza que su información sea correcta. La corrección humana es una fuente más y puede contener errores, y su calidad merece investigarse.

---

## Diapositiva 21. Resultados y limitaciones

**Tiempo:** 1:25 | **Acumulado:** 21:26

Es momento de volver a la pregunta que quedó abierta al comienzo: ¿integrar estos componentes mejora la detección temprana bajo escasez, ruido y variabilidad de datos? La evidencia no respaldó la hipótesis en su formulación general.

La diapositiva ordena lo hallado en tres franjas. En verde, lo que se logró: implementar una arquitectura con factibilidad técnica y registrar la retroalimentación de forma trazable. En amarillo, resultados mixtos o condicionados: sintéticos y anomalías sin mejoras uniformes y, combinados, por debajo de Random Forest solo, un ensamble sin superioridad sistemática y, en Pergamino, más detección pero también más falsas alertas. Y en rojo, la hipótesis no quedó respaldada en su formulación general, también porque las correcciones no mostraron una mejora uniforme.

Eso no vuelve falsa la hipótesis en todo contexto: los datos y períodos estudiados no la sostienen.

Los límites figuran en el panel de la derecha: fuentes satelitales y de reanálisis, un umbral relativo que no es un diagnóstico, cerca de una cuarta parte de los días de Melchor Romero con entradas completadas, correcciones simuladas con un solo operador, y ausencia de medición del ahorro de agua o del rendimiento. Entre lo que se logró y lo que no, hay algo que conviene ver funcionando.

---

## Diapositiva 22. Recorridos de demostración (video)

**Tiempo:** 0:32 + video 4:00 | **Acumulado:** 25:58

Para ver cómo quedaron integrados los componentes, se presenta un video de 4 minutos. Recorre los casos históricos de Pergamino y de Melchor Romero, con el reloj simulado, la predicción que permanece fija y la revisión humana registrada por separado, y un laboratorio con sensores simulados.

INICIAR EL VIDEO. No se habla durante la reproducción (4:00).

AL TERMINAR EL VIDEO: lo recorrido muestra una arquitectura funcional, que conserva la trazabilidad de las predicciones y de las intervenciones realizadas. Con eso a la vista, llega el momento de las conclusiones.

---

## Diapositiva 23. Conclusiones

**Tiempo:** 1:03 | **Acumulado:** 27:01

Tres ideas resumen el trabajo.

Primera: la factibilidad técnica no es mejora predictiva. Se implementó una arquitectura modular y trazable, pero no se demostró una mejora atribuible a la combinación de componentes, y la eficacia agronómica quedó fuera de lo evaluado.

Segunda: con datos limitados, importa no solo cuántos hay sino cómo se distribuyen en el tiempo. Es un indicio que merece investigarse, no una regla general.

Tercera: la anticipación debe leerse junto con los errores. En Pergamino hubo más detección que con la persistencia, a costa de más falsas alertas, y las salidas altas no son porcentajes de riesgo validados.

Estas conclusiones valen para los datos y los períodos estudiados. No son un fracaso: la propuesta se sometió a una evaluación experimental que delimitó con evidencia dónde la hipótesis no se sostiene y qué habría que cambiar para volver a ponerla a prueba. Y de ahí sale el camino a seguir.

---

## Diapositiva 24. Trabajo futuro

**Tiempo:** 0:53 | **Acumulado:** 27:54

El trabajo es el punto de partida de una línea de investigación sobre arquitecturas de inteligencia artificial que se adapten a escenarios con información limitada, cambiante y con participación humana.

Para volver a contrastar la hipótesis con rigor, la diapositiva propone seis pasos: una campaña independiente con protocolo definido antes de ver los resultados, referencias agronómicas y especialistas, y medir la disponibilidad real de los datos y sus errores.

El cuarto paso, participantes ajenos al desarrollo, conecta con la calidad de la retroalimentación humana. Queda abierta una línea: definir con qué criterios se acepta, se rechaza o se revierte una actualización del modelo.

Los dos últimos son calibrar y fijar umbrales con datos separados, y una prueba prospectiva. Con esto se cierra el recorrido.

---

## Diapositiva 25. Cierre

**Tiempo:** 0:31 | **Acumulado:** 28:25

Para terminar, quiero agradecer nuevamente a Camilo por el acompañamiento durante todo este proceso, a los integrantes del jurado por su tiempo y a todos los que me acompañaron en esta etapa de formación.

Fue una experiencia de mucho aprendizaje y el punto de partida de una línea de investigación que espero seguir profundizando. Incluso cuando la evidencia no confirma lo esperado, deja un camino más claro.

Muchas gracias. Quedo a disposición para las consultas.

---
