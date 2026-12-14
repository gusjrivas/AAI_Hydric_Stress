# Guion de defensa v49

**Estado:** borrador para leer. NO está cargado en las notas de Google Slides ni se modificó ninguna diapositiva.

**Qué incluye respecto de la v48:** apertura de la 4 (vacancia que motivó la hipótesis), alcance resumido en la 5, la 9 con motor, decisión y juez y la explicación del MCC, la 10 más descriptiva, la 11 más simple, y recortes de frases repetidas en las diapositivas 6, 7, 12, 14, 23 y 24.

**Tiempos (a 125 palabras por minuto, tu ritmo medido):** 3337 palabras habladas, unos 26:42 sin el video y 29:41 con el video (2:59).

| Palabras por minuto | Hablado sin video | Total con video |
|---|---|---|
| 125 | 26:42 | 29:41 |
| 130 | 25:40 | 28:39 |
| 135 | 24:43 | 27:42 |

Marcas: `[PAUSA]` respirar, `[PUNTERO: …]` señalar con el puntero láser, `[VERIFICAR …]` y `[RECORDAR …]` son recordatorios. Ninguna se dice en voz alta.

---

## Diapositiva 1. Portada

**Tiempo:** 0:28 | **Acumulado:** 0:28

[RECORDAR: pasar las diapositivas con el teclado, usar el puntero láser y verificar antes que el video tenga audio.]

Buenas tardes. Antes de comenzar, quiero agradecer a los integrantes del jurado por su tiempo, a Camilo, mi director, por el acompañamiento durante todo el desarrollo del trabajo, y a quienes están presentes hoy.

El trabajo se titula «Arquitectura de inteligencia artificial para detección temprana de estrés hídrico en cultivos hortícolas bajo escenarios de escasez y variabilidad de datos».

---

## Diapositiva 2. Problema y motivación

**Tiempo:** 1:19 | **Acumulado:** 1:47

En esta sección voy a presentar el contexto y la motivación del trabajo: de dónde surge el problema y por qué interesa abordarlo. [PAUSA]

Cuando una planta sufre por falta de agua, el daño puede empezar antes de que se note. El trabajo nace de un tema que vimos en la cursada de Agricultura Digital y que despertó mi interés por profundizar en él, en particular en la gestión del riego.

En muchos casos, el riego se decide por experiencia y observación directa. El problema es el momento: cuando los síntomas se ven, el cultivo ya puede haber empezado a sufrir. De ahí surge una primera pregunta: ¿es posible anticipar esas condiciones con inteligencia artificial?

Y aparece una segunda, menos evidente: ¿qué ocurre cuando los datos no son los ideales? [PUNTERO: franjas sombreadas.] La diapositiva contrasta una serie ideal con una real, con ruido, picos y tramos sin datos, las franjas sombreadas. Tener mediciones no equivale a tener información adecuada, y ese segundo escenario es el foco del trabajo.

---

---

## Diapositiva 3. Antecedentes

**Tiempo:** 0:36 | **Acumulado:** 2:23

Esta sección presenta la revisión de antecedentes relevados en la literatura para un problema como este, que se ordenó en cuatro componentes. El modelado predictivo anticipa condiciones futuras a partir de información histórica. La detección de anomalías identifica observaciones atípicas. Los datos sintéticos buscan compensar la falta de datos. Y la retroalimentación humana incorpora el conocimiento de un operador para revisar las predicciones.

Cada componente tiene su camino recorrido. [PAUSA] Pero ningún antecedente los integró.

---

---

## Diapositiva 4. Hipótesis

**Tiempo:** 0:56 | **Acumulado:** 3:19

De lo contado en los antecedentes surge un punto de vacancia. [PUNTERO: recuadro central.] Como resume el recuadro central, los cuatro componentes se habían estudiado por separado o en combinaciones parciales, y no se identificó un enfoque que los integrara para abordar este problema. Ese vacío motivó la hipótesis. [PAUSA]

La hipótesis plantea que la combinación de los cuatro componentes puede mejorar la detección temprana frente a configuraciones de referencia, particularmente bajo escasez, ruido y variabilidad de datos.

Pero integrar técnicas no garantiza un mejor resultado. La pregunta del trabajo es qué aporta cada componente y qué ocurre al combinarlos, y queda abierta hasta presentar los resultados. Para responderla, primero hay que fijar qué se va a construir y hasta dónde.

---

## Diapositiva 5. Objetivos y alcance

**Tiempo:** 1:07 | **Acumulado:** 4:26

Con esa hipótesis como punto de partida, el objetivo general fue diseñar, implementar y evaluar una arquitectura de inteligencia artificial que anticipe condiciones de baja humedad del suelo, como apoyo a la decisión. Los cuatro objetivos específicos recorren el proceso completo, de los datos a la revisión humana. [PAUSA]

Lo más importante es el alcance, porque define qué se afirma y qué no. [PUNTERO: panel «Fuera del alcance».] Se construyó un prototipo funcional y se evaluó con series públicas de humedad del suelo y variables meteorológicas. La condición que se predice se define con un umbral relativo y no es un diagnóstico fisiológico del cultivo. Quedan fuera los sensores físicos, el control automático del riego y la validación agronómica en campo. Y incorporar retroalimentación humana no implica, por sí sola, una mejora predictiva: eso se evalúa. Con el alcance claro, queda ver cómo se llevó adelante.

---

## Diapositiva 6. Enfoque metodológico

**Tiempo:** 1:02 | **Acumulado:** 5:28

El esquema superior ordena el recorrido: las fuentes y los sensores son los insumos, los mecanismos de inteligencia artificial son la contribución central y la alerta trazable es el apoyo a la decisión.

La investigación es aplicada y cuantitativa, con una adaptación de CRISP-DM y una estrategia incremental y modular, que permite activar o desactivar componentes para atribuir las diferencias a mecanismos concretos.

[PUNTERO: última tarjeta.] La última tarjeta resume la distinción central. La factibilidad técnica es lograr que los componentes se integren y funcionen. El desempeño predictivo, demostrar que esa integración mejora las predicciones. La eficacia agronómica, determinar si reduce el consumo de agua o mejora el rendimiento. El trabajo evalúa las dos primeras. La tercera queda fuera de su alcance. Y para evaluar las dos primeras, hay que formular el problema.

---

---

## Diapositiva 7. Formulación del problema

**Tiempo:** 0:48 | **Acumulado:** 6:16

El problema se formuló como una clasificación binaria sobre series temporales, como muestra la línea de tiempo. En un día t, solo se dispone de información hasta t, y lo posterior no se utiliza. Con esa información se estima la probabilidad de que, dentro de 3 días, la humedad del suelo quede dentro del 20 % más seco de los valores del período de entrenamiento. Ese límite se llama percentil 20.

El percentil es una definición operativa de baja humedad, no un diagnóstico agronómico.

Con el problema formulado, falta preparar los datos sin que el modelo vea el futuro.

---

---

## Diapositiva 8. Preparación de datos

**Tiempo:** 0:55 | **Acumulado:** 7:11

La prioridad antes de modelar fue evitar la fuga de información: que el modelo acceda, sin querer, a datos del futuro. El esquema recorre tres bloques: ingesta, preparación temporal y robustez.

Cada día de cada localización se describe con lo que pasó 1, 2 y 3 días antes y con los promedios de los últimos 3 y 7 días, siempre con datos pasados. Si falta un dato de entrada, se completa con el último valor conocido. Lo que se quiere predecir nunca se completa. En la robustez, Isolation Forest detecta anomalías sin etiquetas y los sintéticos se generan solo con el entrenamiento.

Con los datos listos, la pregunta es qué modelos usar y cómo juzgarlos.

---

## Diapositiva 9. Diseño experimental y estrategia de modelado

**Tiempo:** 2:02 | **Acumulado:** 9:13

El diseño se resume en un motor, una decisión y un juez. [PUNTERO: los tres bloques superiores.]

El motor son los modelos, que estiman la probabilidad de que dentro de 3 días la humedad quede entre el 20 % más seco. Son tres, con estrategias de aprendizaje distintas: regresión logística, Random Forest e Hist Gradient Boosting, más un ensamble que promedia sus probabilidades. En Melchor Romero se usó solo Random Forest, para atribuir las diferencias a los mecanismos y no al algoritmo.

La decisión es el umbral de 0,5. [PUNTERO: escala de 0 a 1.] Convierte la probabilidad en alerta: por debajo no hay alerta, por encima sí. No es el percentil 20, que define qué se considera un caso positivo.

El juez es el MCC, el coeficiente de correlación de Matthews. [PAUSA] Resume en un solo número los aciertos y los dos tipos de error: las falsas alertas y los casos omitidos. Vale 1 si coincide todo, 0 si no hay relación entre lo que se predice y lo que ocurre, y menos 1 si discrepa por completo. Se eligió porque los casos de baja humedad son los menos frecuentes y porque una falsa alerta y un caso omitido pueden costar distinto: una métrica que solo cuente aciertos podría verse bien con un modelo que casi nunca avisa.

Lo complementan la precisión, qué proporción de las alertas fue acertada, y la exhaustividad, qué proporción de los casos positivos se detectó. F1 resume ambas. El ROC y la precisión promedio, AP, miran cómo el modelo ordena los casos con distintos umbrales. La referencia es la persistencia.

---

## Diapositiva 10. Arquitectura de la solución

**Tiempo:** 0:57 | **Acumulado:** 10:10

La arquitectura se puede pensar como el camino que recorre una consulta, dentro de Docker Compose, como prototipo local de demostración. [PUNTERO: arrancar por el usuario, a la izquierda.] El operador trabaja desde una interfaz web, donde consulta y revisa las alertas. Esa interfaz le pide la información a un servicio de aplicación, el centro del sistema, con cuatro módulos: uno incorpora los datos, otro controla su calidad, otro genera las predicciones y el cuarto registra las correcciones humanas.

El servicio se apoya en MLflow, que guarda los modelos y sus versiones. [PUNTERO: parte inferior.] Debajo están los datos locales, en Parquet. Cada parte tiene su función, así que se puede cambiar un modelo sin reconstruir el resto. Pero un sistema que actualiza modelos necesita recordar qué hizo cada uno.

---

## Diapositiva 11. Versionado y trazabilidad

**Tiempo:** 0:56 | **Acumulado:** 11:06

Si un modelo puede actualizarse, hay que poder responder con qué versión se generó cada alerta. Para eso se armó el registro de modelos: MLflow guarda cada versión, PostgreSQL su descripción y MinIO los archivos del modelo. [PAUSA]

[PUNTERO: V1 y V2 en el esquema.] Un ejemplo: V1 es el modelo original y emite alertas. El operador las revisa y, cuando decide recalibrar, con esas revisiones se obtiene una nueva versión, V2. Las alertas ya emitidas siguen ligadas a V1, y de los datos de la recalibración queda una huella de su contenido. Esa relación entre versiones se llama linaje.

El linaje documenta la actualización, pero no demuestra que V2 sea mejor. Eso exige una evaluación independiente. Queda otro caso: cuando no se puede predecir.

---

## Diapositiva 12. Cuando no se puede predecir

**Tiempo:** 0:46 | **Acumulado:** 11:52

¿Qué ocurre cuando no se dan las condiciones para predecir? Ante una solicitud de pronóstico, el flujo plantea dos preguntas: si hay historial suficiente y si el predictor admite lo que se le pide, es decir, las variables de entrada y el horizonte para los que fue ajustado. Si ambas son afirmativas, se ejecuta la inferencia y se emite una alerta trazable, con probabilidad, fecha y modelo. Si no, se bloquea la inferencia y se informa la causa.

Una alerta negativa es una clasificación del modelo, y un error de procesamiento no significa ausencia de riesgo.

---

---

## Diapositiva 13. Reproducción histórica

**Tiempo:** 0:43 | **Acumulado:** 12:35

¿Cómo mostrar el comportamiento de la arquitectura sin sensores transmitiendo en tiempo real? Con una reproducción histórica que usa un reloj simulado. Antes del origen, es decir, de la fecha de emisión, la predicción no está disponible. Desde el origen, se muestra la clase predicha. Y recién cuando el reloj llega a la fecha objetivo se revela lo observado, si existe.

La predicción archivada permanece fija, sin reentrenar ni volver a ejecutar el modelo, y se conserva la procedencia de cada dato. Falta el último componente: la retroalimentación humana.

---

## Diapositiva 14. Retroalimentación humana

**Tiempo:** 0:45 | **Acumulado:** 13:20

La retroalimentación humana se implementó en dos circuitos distintos.

El primero es la reproducción histórica, demostrativa: cuando la observación está disponible, el operador revisa la predicción archivada, y su evaluación queda vinculada a la predicción sin modificar ningún modelo. Estas revisiones no alimentan la recalibración.

El segundo es el circuito de la aplicación, donde sí ocurre la recalibración: cuando una alerta rechazada tiene una etiqueta corregida, una operación explícita ajusta una copia del modelo y registra una nueva versión.

No se implementó aprendizaje autónomo, porque no puede asumirse que toda corrección humana sea correcta.

---

---

## Diapositiva 15. Ensamble

**Tiempo:** 0:39 | **Acumulado:** 13:59

El último componente es el ensamble. Cada modelo produce una probabilidad, que se ajusta para que se parezca a lo que realmente ocurre, y las tres se promedian con un peso de un tercio cada una. Si el promedio es mayor o igual que 0,5, se emite la alerta.

Se eligió Soft Voting, y no votación por mayoría, para conservar la magnitud de las probabilidades.

Falta saber si el ensamble aporta capacidad predictiva, y eso es lo que se evalúa a continuación.

---

## Diapositiva 16. Estrategia de evaluación (cuatro estudios)

**Tiempo:** 1:42 | **Acumulado:** 15:41

Hasta aquí se describió lo construido. Ahora, cómo se evaluó. Hay cuatro estudios, y en cada uno conviene tener claras tres cosas: qué se pregunta, con qué modelo y contra qué se compara.

El primero, en Melchor Romero: ¿ayudan los datos sintéticos y las anomalías cuando hay pocos datos? Se usa Random Forest y se compara contra Random Forest solo, sin esos agregados.

El segundo, en Pergamino: ¿cómo se comporta un modelo en períodos que no vio? Se usa la regresión logística y se compara contra la persistencia.

El tercero, también en Pergamino: ¿ayuda combinar los tres modelos? Se usa el ensamble y se compara contra cada modelo y contra la persistencia.

El cuarto: ¿mejoran las correcciones humanas al modelo? Se usa Random Forest y se compara contra el mismo modelo sin correcciones. [PAUSA]

La idea es simple. Cuando se mide el efecto de un agregado, se compara contra el mismo modelo sin él. Cuando se mide si el modelo sirve, se compara contra la persistencia, la regla que supone que la condición actual se mantiene.

En todos, positivo significa humedad por debajo del percentil 20 del entrenamiento y la métrica principal es el MCC. Y se distingue entre evidencia, lo que los datos sostienen, e indicio, lo que solo sugiere seguir investigando.

---

## Diapositiva 17. Primer estudio (Melchor Romero)

**Tiempo:** 1:31 | **Acumulado:** 17:12

El primer estudio pregunta si los datos sintéticos y las anomalías mejoran las predicciones cuando hay escasez. Aquí escasez significa menos ejemplos para entrenar: 99 en lugar de 199, y no días faltantes en el calendario. Esos 99 se eligieron de dos maneras: los más recientes del entrenamiento, o distribuidos en todo el período.

[PUNTERO: barra Base.] El punto de comparación es Random Forest solo, con los 199 ejemplos completos, sin datos sintéticos ni detección de anomalías. En el gráfico es la barra que dice Base. Se probaron 8 configuraciones, y el gráfico muestra 6, sobre 67 casos de 2024.

No hubo mejoras uniformes: los sintéticos y las anomalías por separado quedaron algo por encima de Random Forest solo y, combinados, por debajo.

[PUNTERO: las dos barras inferiores.] Lo más marcado está en las dos barras inferiores: con los mismos 99 ejemplos, los más recientes alcanzaron un MCC de 0,14, y los distribuidos, de menos 0,04. Es un indicio, no una conclusión: una sola localidad, un solo año y sin una medida de la incertidumbre. Sugiere que importa no solo cuántos datos hay, sino cuándo ocurrieron. Queda ver qué pasa con más historia y en períodos posteriores.

---

---

## Diapositiva 18. Segundo estudio (Pergamino)

**Tiempo:** 1:41 | **Acumulado:** 18:53

[PUNTERO: esquema de los dos cortes.] El segundo estudio evalúa, en Pergamino, si un modelo simple le gana a la persistencia en períodos que no vio. El esquema muestra los dos cortes: con datos hasta 2022 se evalúa 2023, y con datos hasta 2023 se evalúan 2024 y 2025. El modelo es la regresión logística, elegida durante el desarrollo por simplicidad, porque ninguna familia superó claramente a las otras.

Con tres días de anticipación y 728 casos de 2024 y 2025, el MCC fue de 0,66 frente a 0,57 de la persistencia. Es una diferencia de unos 0,09, y [PUNTERO: primer recuadro.] el primer recuadro agrega cuánta confianza da. En 2024 y 2025 el intervalo del 95 %, que es el rango de valores compatibles con los datos, queda todo por encima del cero: hay evidencia favorable en ese período. En 2023 la diferencia fue parecida, pero el intervalo incluye el cero, y con esos datos no se puede establecer una diferencia concluyente. Eso no significa que no exista.

[PUNTERO: gráfico.] El modelo detectó 114 de los 128 casos positivos, frente a 83 de la persistencia, pero a cambio emitió 75 falsas alertas en lugar de 45. Como no se asignó costo a cada tipo de error, esta mejora no se traslada al riego, y es un resultado retrospectivo y exploratorio.

---

## Diapositiva 19. Tercer estudio (ensamble y horizonte)

**Tiempo:** 1:40 | **Acumulado:** 20:33

El tercer estudio responde dos preguntas: si combinar los tres modelos mejora la predicción y qué pasa cuando se pide anticipar más días. Se evaluó en Pergamino sobre 2023.

[PUNTERO: gráfico de la izquierda.] El gráfico de la izquierda muestra el MCC según los días de anticipación. A más días, todos los modelos empeoran. Y el ensamble no alcanzó el mayor MCC. El primer recuadro agrega que los intervalos de su diferencia con la persistencia incluyen el cero: con estos datos no se puede establecer una diferencia concluyente.

[PUNTERO: gráfico de la derecha.] El gráfico de la derecha muestra los errores a 3 días. El ensamble omitió 7 casos, frente a 31 de la persistencia, pero emitió 52 falsas alertas, frente a 28. Detecta más, a costa de avisar de más. [PAUSA]

[PUNTERO: segundo recuadro.] El segundo recuadro pide leer con cuidado los números del modelo. En 31 ocasiones el ensamble dio un valor muy alto, entre 0,9 y 1, con un promedio de 0,915. Pero la baja humedad ocurrió en el 64,5 % de esos casos, unos dos de cada tres. El modelo parecía más seguro de lo que acertaba. Por eso esos valores no se leen como porcentajes de riesgo.

Como 2023 ya se había usado en análisis previos, este estudio es exploratorio. Falta el cuarto: ¿ayuda la corrección humana?

---

## Diapositiva 20. Cuarto estudio (retroalimentación humana)

**Tiempo:** 1:19 | **Acumulado:** 21:52

El cuarto estudio pregunta si usar correcciones humanas mejora al modelo. Se comparó el modelo reajustado con las correcciones contra el mismo modelo reajustado sin ellas, sobre 362 casos de Pergamino de 2022 y con 5 repeticiones. Para ver qué pasa si hay errores humanos, se alteró a propósito el 10 % de las etiquetas.

[PUNTERO: gráfico.] El gráfico muestra, en cada repetición, la diferencia de MCC con correcciones menos sin ellas. Tres fueron positivas y muy pequeñas, y dos negativas. No hubo una mejora uniforme.

También se hizo una prueba con una persona. Un operador revisó 20 registros y aceptó los 20, y no identificó ninguna de las 4 etiquetas invertidas a propósito. [PUNTERO: 20 de 20 y 0 de 4.] Debe leerse con cautela: el operador estaba vinculado con el desarrollo y tenía a la vista la observación posterior y el umbral.

Queda una reflexión: incorporar a una persona no garantiza que su información sea correcta. La corrección humana es una fuente más y puede contener errores, y su calidad merece investigarse.

---

---

---

---

## Diapositiva 21. Resultados y limitaciones

**Tiempo:** 1:24 | **Acumulado:** 23:16

Es momento de volver a la pregunta que quedó abierta al comienzo: ¿integrar estos componentes mejora la detección temprana bajo escasez, ruido y variabilidad de datos? La evidencia no respaldó la hipótesis en su formulación general. [PAUSA]

[PUNTERO: las tres franjas.] En verde, lo que se logró: implementar una arquitectura con factibilidad técnica y registrar la retroalimentación de forma trazable. En amarillo, resultados mixtos: sin mejoras uniformes con sintéticos y anomalías, un ensamble sin superioridad sistemática y, en Pergamino, más detección pero también más falsas alertas. Y en rojo, la hipótesis no quedó respaldada, también porque las correcciones no mostraron una mejora uniforme.

Eso no vuelve falsa la hipótesis en todo contexto: los datos y períodos estudiados no la sostienen.

[PUNTERO: panel de la derecha.] Los límites figuran en el panel de la derecha: fuentes satelitales y de reanálisis, cerca de una cuarta parte de los días de Melchor Romero con entradas completadas, correcciones simuladas con un solo operador, y ausencia de medición del ahorro de agua o del rendimiento. Entre lo que se logró y lo que no, hay algo que conviene ver funcionando.

---

---

## Diapositiva 22. Recorridos de demostración (video)

**Tiempo:** 0:43 + video 2:59 | **Acumulado:** 26:58

[VERIFICAR: que el video tenga audio y reproduzca sin cortes.] Para ver cómo quedaron integrados los componentes, se presenta un video de 3 minutos. Recorre los casos históricos de Pergamino y de Melchor Romero, con el reloj simulado, la predicción que permanece fija y la revisión humana registrada por separado, y un laboratorio con sensores simulados.

INICIAR EL VIDEO (2:59). No se habla durante la reproducción.

AL TERMINAR EL VIDEO: lo recorrido muestra una arquitectura funcional, que conserva la trazabilidad de las predicciones y de las intervenciones realizadas. Con eso a la vista, llega el momento de las conclusiones.

---

## Diapositiva 23. Conclusiones

**Tiempo:** 1:09 | **Acumulado:** 28:07

Tres ideas resumen el trabajo.

Primera: la factibilidad técnica no es mejora predictiva. Se implementó una arquitectura modular y trazable, pero no se demostró una mejora atribuible a la combinación de componentes, y la eficacia agronómica quedó fuera de lo evaluado.

Segunda: con datos limitados, importa no solo cuántos hay sino cómo se distribuyen en el tiempo. Es un indicio que merece investigarse, no una regla general.

Tercera: la anticipación debe leerse junto con los errores. En Pergamino hubo más detección que con la persistencia, a costa de más falsas alertas, y las salidas altas no son porcentajes de riesgo validados. [PAUSA]

Estas conclusiones valen para los datos y los períodos estudiados. No son un fracaso: la evaluación delimitó con evidencia dónde la hipótesis no se sostiene y qué habría que cambiar para volver a ponerla a prueba. De ahí sale el camino a seguir.

---

---

## Diapositiva 24. Trabajo futuro

**Tiempo:** 0:58 | **Acumulado:** 29:05

El trabajo es el punto de partida de una línea de investigación sobre arquitecturas de inteligencia artificial que se adapten a escenarios con información limitada, cambiante y con participación humana.

Para volver a contrastar la hipótesis con rigor, la diapositiva propone seis pasos: una campaña independiente con protocolo definido antes de ver los resultados, referencias agronómicas y especialistas, y medir la disponibilidad real de los datos y sus errores.

El cuarto paso, participantes ajenos al desarrollo, conecta con la calidad de la retroalimentación humana. Queda abierta una línea: definir con qué criterios se acepta, se rechaza o se revierte una actualización del modelo.

Los dos últimos son calibrar con datos separados y una prueba prospectiva. Con esto se cierra el recorrido.

---

---

## Diapositiva 25. Cierre

**Tiempo:** 0:36 | **Acumulado:** 29:41

Para terminar, quiero agradecer nuevamente a Camilo por el acompañamiento durante todo este proceso, a los integrantes del jurado por su tiempo y a todos los que me acompañaron en esta etapa de formación.

Fue una experiencia de mucho aprendizaje y el punto de partida de una línea de investigación que espero seguir profundizando. Incluso cuando la evidencia no confirma lo esperado, deja un camino más claro.

Muchas gracias. Quedo a disposición para las consultas.

---
