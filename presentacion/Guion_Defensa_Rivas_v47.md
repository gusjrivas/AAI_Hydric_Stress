# Guion de defensa v47 — ajustes tras el ensayo

**Estado:** borrador para leer. NO está cargado en las notas de Google Slides ni se modificó ninguna diapositiva.

## Qué mostró el ensayo

- Tiempo total medido: **30:58**. Máximo permitido: 30:00.
- El video dura **2:59** (no 4:00 como decían las notas). Hablado sin video: unos 27:59.
- Tu ritmo real ronda **125 palabras por minuto** (con cambios de diapositiva, pausas y puntero). Las notas anteriores suponían 140 a 150, por eso se pasó de largo.
- Se tomaron mal o no se tomaron las diapositivas 11 a 14 y la 20.
- Las más largas respecto de lo previsto: 9 (1:56), 19 (2:11), 7 (1:26), 2 (1:34), diapositivas 20 y 21 juntas (3:39).

## Feedback recibido y cómo se refleja

| Feedback | Qué se hizo |
|---|---|
| Diapositiva 9: «escasez distribuida o reciente, y ruido» (agregar la coma) | Es texto de la diapositiva (línea «Configuraciones»). **No se cambió** hasta que lo confirmes. |
| Pasar las diapositivas con el teclado | Recordatorio al inicio de la nota 1. |
| Practicar para no trabarte | Textos más cortos y frases más simples. |
| Ritmo, entonación, pausas, comas: suena «robótico» | Marcas **[PAUSA]** en los puntos clave y frases cortas. No se leen en voz alta. |
| No olvidar el puntero láser | Marcas **[PUNTERO: …]** donde hay esquema, gráfico o recuadro. No se leen en voz alta. |
| Video: revisar si está muteado, se escucha entrecortado | Recordatorio en la nota 1 y en la 22. Duración corregida a 2:59. |

## Cambios de contenido (solo recortes y ajustes de duración)

Resultados, cifras, intervalos y limitaciones **no se modificaron**. Se recortó: diapositivas 2 (frase sobre la gestión del riego), 3, 5, 7, 8, 9 (referencia y cierre), 10, 11, 12, 13, 14, 15, 17, 18, 19, 20 y 21.

## Tiempos (a 125 palabras por minuto)

Palabras habladas: **3287**. Total estimado: **29:44** con el video (2:59).

| Palabras por minuto | Hablado sin video | Total con video |
|---|---|---|
| 115 | 28:35 | 31:34 |
| 120 | 27:24 | 30:23 |
| 125 | 26:18 | 29:17 |
| 130 | 25:17 | 28:16 |
| 135 | 24:21 | 27:20 |
| 140 | 23:29 | 26:28 |
| 150 | 21:55 | 24:54 |

Con tu ritmo medido (unos 125) el total queda cerca del máximo de 30:00. Si pasás las diapositivas con teclado y te trabás menos, mejora. Si querés más margen, estos recortes opcionales **no están aplicados**:

| Opción | Dónde | Palabras | Segundos |
|---|---|---|---|
| A | Diapositiva 15: sacar el ejemplo 0,51 / 0,51 / 0,01 | 23 | 11 |
| B | Diapositiva 7: sacar la frase de las fuentes de datos | 34 | 16 |
| C | Diapositiva 10: sacar el párrafo de MLflow, PostgreSQL y MinIO | 30 | 14 |
| D | Diapositiva 14: sacar el último párrafo (aprendizaje autónomo) | 15 | 7 |
| E | Diapositiva 3: sacar el segundo párrafo (ninguna familia es solución general) | 35 | 17 |
| F | Diapositiva 24: sacar el tercer párrafo | 34 | 16 |

Las opciones A a D suman unos 48 segundos. Recomiendo A, B y C si hace falta.

## Cómo leer las notas

- `[PAUSA]`: respirar un segundo antes de la frase siguiente.
- `[PUNTERO: …]`: señalar con el puntero láser lo indicado.
- `[VERIFICAR …]` y `[RECORDAR …]`: recordatorios, no se dicen.
- Los tiempos son de referencia. Puntos de control: diapositiva 9 termina cerca de 9:02, la 16 cerca de 15:22, la 21 cerca de 23:08.

---

## Diapositiva 1. Portada

**Tiempo:** 0:28 | **Acumulado:** 0:28

[RECORDAR: pasar las diapositivas con el teclado, usar el puntero láser y verificar antes que el video tenga audio.]

Buenas tardes. Antes de comenzar, quiero agradecer a los integrantes del jurado por su tiempo, a Camilo, mi director, por el acompañamiento durante todo el desarrollo del trabajo, y a quienes están presentes hoy.

El trabajo se titula «Arquitectura de inteligencia artificial para detección temprana de estrés hídrico en cultivos hortícolas bajo escenarios de escasez y variabilidad de datos».

---

## Diapositiva 2. Problema y motivación

**Tiempo:** 1:22 | **Acumulado:** 1:50

En esta sección voy a presentar el contexto y la motivación del trabajo: de dónde surge el problema y por qué interesa abordarlo. [PAUSA]

Cuando una planta sufre por falta de agua, el daño puede empezar antes de que se note. El trabajo nace de un tema que vimos en la cursada de Agricultura Digital y que despertó mi interés por profundizar en él, en particular en la gestión del riego.

En muchos casos, el riego se decide por experiencia y observación directa. El problema es el momento: cuando los síntomas se ven, el cultivo ya puede haber empezado a sufrir. De ahí surge una primera pregunta: ¿es posible anticipar esas condiciones con inteligencia artificial?

Y aparece una segunda, menos evidente: ¿qué ocurre cuando los datos no son los ideales? [PUNTERO: franjas sombreadas.] La diapositiva contrasta una serie ideal, continua y completa, con una real, con ruido, picos y tramos sin datos, que son las franjas sombreadas. Tener mediciones no equivale a tener información adecuada, y ese segundo escenario es el foco del trabajo.

---

## Diapositiva 3. Antecedentes

**Tiempo:** 0:52 | **Acumulado:** 2:42

Esta sección presenta la revisión de antecedentes relevados en la literatura para un problema como este. La revisión ordenó cuatro componentes. El modelado predictivo anticipa condiciones futuras a partir de información histórica. La detección de anomalías identifica observaciones atípicas. Los datos sintéticos buscan compensar la falta de datos. Y la retroalimentación humana incorpora el conocimiento de un operador para revisar las predicciones.

Además, ninguna familia de algoritmos es una solución general: la técnica adecuada depende de la cantidad de observaciones, de la estructura temporal, de la calidad de las etiquetas y de lo que se desea predecir.

Cada componente tiene su camino recorrido. [PAUSA] Pero ningún antecedente los integró. ¿Qué significa eso para este trabajo?

---

## Diapositiva 4. Hipótesis

**Tiempo:** 0:54 | **Acumulado:** 3:36

Significa que hay un espacio sin explorar. [PUNTERO: recuadro central.] El recuadro central lo resume: los cuatro componentes se habían estudiado por separado o en combinaciones parciales, y no se identificó un enfoque que los integrara para abordar este problema. Allí está la vacancia. [PAUSA]

De aquí surge la hipótesis: la combinación de los cuatro componentes puede mejorar la detección temprana frente a configuraciones de referencia, particularmente bajo escasez, ruido y variabilidad de datos.

Pero integrar técnicas no garantiza un mejor resultado. La pregunta del trabajo es qué aporta cada componente y qué ocurre al combinarlos, y queda abierta hasta presentar los resultados. Para responderla, primero hay que fijar qué se va a construir y hasta dónde.

---

## Diapositiva 5. Objetivos y alcance

**Tiempo:** 0:52 | **Acumulado:** 4:28

Con esa hipótesis como punto de partida, el objetivo general fue diseñar, implementar y evaluar una arquitectura de inteligencia artificial que permita anticipar condiciones de baja humedad del suelo, como apoyo a la decisión.

Los objetivos específicos fueron cuatro: preparar las series temporales, estimar la probabilidad de baja humedad a 3 días, comparar el efecto de los sintéticos y de las anomalías, e integrar alertas, revisión humana y trazabilidad.

Quedan fuera los sensores físicos, el control automático del riego y la validación agronómica en campo. El sistema aporta información para una decisión, no reemplaza a quien debe tomarla. Con el alcance claro, queda ver cómo se llevó adelante.

---

## Diapositiva 6. Enfoque metodológico

**Tiempo:** 1:04 | **Acumulado:** 5:32

El esquema superior ordena el recorrido: las fuentes y los sensores son los insumos, los mecanismos de inteligencia artificial son la contribución central y la alerta trazable es el apoyo a la decisión.

La investigación es aplicada y cuantitativa, con una adaptación de CRISP-DM y una estrategia incremental y modular, que permite activar o desactivar componentes para atribuir las diferencias a mecanismos concretos.

[PUNTERO: última tarjeta.] La última tarjeta resume la distinción que atraviesa toda la exposición. La factibilidad técnica es lograr que los componentes se integren y funcionen. El desempeño predictivo, demostrar que esa integración mejora las predicciones. La eficacia agronómica, determinar si reduce el consumo de agua o mejora el rendimiento. El trabajo evalúa las dos primeras. La tercera queda fuera de su alcance. Y para evaluar las dos primeras, hay que formular el problema.

---

## Diapositiva 7. Formulación del problema

**Tiempo:** 1:06 | **Acumulado:** 6:38

El problema se formuló como una clasificación binaria sobre series temporales, como muestra la línea de tiempo. En un día t, solo se dispone de información hasta t, y lo posterior no se utiliza. Con esa información se estima la probabilidad de que, dentro de 3 días, la humedad del suelo quede dentro del 20 % más seco de los valores del período de entrenamiento. Ese límite se llama percentil 20.

El percentil es una definición operativa y reproducible de baja humedad, no un diagnóstico agronómico de estrés hídrico. Y no debe confundirse con el umbral de 0,5, que convierte la probabilidad en alerta.

Los datos provienen de Melchor Romero y de Pergamino, con fuentes satelitales y de reanálisis como ESA CCI, ERA5-Land y NASA POWER, sin sensores propios. Falta prepararlos sin que el modelo vea el futuro.

---

## Diapositiva 8. Preparación de datos

**Tiempo:** 0:55 | **Acumulado:** 7:33

La prioridad antes de modelar fue evitar la fuga de información: que el modelo acceda, sin querer, a datos del futuro. El esquema recorre tres bloques: ingesta, preparación temporal y robustez.

Cada día de cada localización se describe con lo que pasó 1, 2 y 3 días antes y con los promedios de los últimos 3 y 7 días, siempre con datos pasados. Si falta un dato de entrada, se completa con el último valor conocido. Lo que se quiere predecir nunca se completa. En la robustez, Isolation Forest detecta anomalías sin etiquetas y los sintéticos se generan solo con el entrenamiento.

Con los datos listos, la pregunta es qué modelos usar y cómo juzgarlos.

---

## Diapositiva 9. Diseño experimental y estrategia de modelado

**Tiempo:** 1:41 | **Acumulado:** 9:14

El diseño se resume en un motor, una decisión y un juez.

El motor son tres modelos con estrategias de aprendizaje distintas: la regresión logística, una referencia lineal e interpretable, Random Forest, que combina muchos árboles y representa relaciones no lineales, e Hist Gradient Boosting, que aprende en forma secuencial con árboles. Y sobre ellos, un ensamble por Soft Voting. En Melchor Romero se usó Random Forest como predictor común, para atribuir las diferencias a los mecanismos y no al algoritmo.

La decisión es el umbral de 0,5: por debajo no hay alerta y por encima sí. El juez es la métrica: el coeficiente de correlación de Matthews, MCC. Resume en un solo número los aciertos y los dos tipos de error, las falsas alertas y los casos omitidos. Vale 1 si todo es perfecto y cerca de 0 si el modelo no distingue nada.

Lo complementan otras métricas. La precisión indica qué proporción de las alertas emitidas fue acertada. La exhaustividad, qué proporción de los casos positivos se detectó. F1 resume ambas en un solo número. Y el ROC y la precisión promedio, AP, miran qué tan bien el modelo ordena los casos, a través de distintos umbrales y no solo con el 0,5. La referencia es la persistencia.

---

## Diapositiva 10. Arquitectura de la solución

**Tiempo:** 0:48 | **Acumulado:** 10:02

[PUNTERO: recorrer el esquema de izquierda a derecha.] La arquitectura se lee de izquierda a derecha, dentro de Docker Compose, como un prototipo local de demostración. El usuario consulta y revisa las alertas en una interfaz web, que se comunica con el servicio de aplicación, con cuatro módulos: ingesta, calidad, predicción y retroalimentación humana.

Ese servicio se conecta por API con MLflow, que registra los modelos, apoyado en PostgreSQL para los metadatos y en MinIO para los artefactos. Debajo, los datos locales en Parquet.

Los componentes están desacoplados, para cambiar un predictor sin reconstruir el resto. Pero una arquitectura que actualiza modelos necesita recordar qué hizo cada uno.

---

## Diapositiva 11. Versionado y trazabilidad

**Tiempo:** 0:44 | **Acumulado:** 10:46

Cuando los modelos pueden actualizarse, no alcanza con conocer la última versión: hay que saber qué versión produjo cada predicción. MLflow registra los modelos y sus versiones.

[PUNTERO: V1 y V2 en el esquema.] Como muestra el esquema, si una alerta fue emitida por el modelo V1 y luego, tras las revisiones humanas aplicadas, una recalibración dio origen a V2, esa alerta sigue ligada a V1. Pero, como aclara la propia diapositiva, el registro de versiones documenta la actualización, no demuestra una mejora de desempeño. Eso exige una evaluación independiente. Queda otro caso: cuando no se puede predecir.

---

## Diapositiva 12. Cuando no se puede predecir

**Tiempo:** 0:46 | **Acumulado:** 11:32

¿Qué ocurre cuando no se dan las condiciones para predecir? Ante una solicitud de pronóstico, el flujo plantea dos preguntas: si hay historial suficiente y si el predictor admite lo que se le pide, es decir, las variables de entrada y el horizonte para los que fue ajustado. Si ambas son afirmativas, se ejecuta la inferencia y se emite una alerta trazable, con probabilidad, fecha y modelo. Si no, se bloquea la inferencia y se informa la causa.

Una alerta negativa es una clasificación del modelo. Un error de procesamiento no significa ausencia de riesgo.

---

## Diapositiva 13. Reproducción histórica

**Tiempo:** 0:43 | **Acumulado:** 12:15

¿Cómo mostrar el comportamiento de la arquitectura sin sensores transmitiendo en tiempo real? Con una reproducción histórica que usa un reloj simulado. Antes del origen, es decir, de la fecha de emisión, la predicción no está disponible. Desde el origen, se muestra la clase predicha. Y recién cuando el reloj llega a la fecha objetivo se revela lo observado, si existe.

La predicción archivada permanece fija, sin reentrenar ni volver a ejecutar el modelo, y se conserva la procedencia de cada dato. Falta el último componente: la retroalimentación humana.

---

## Diapositiva 14. Retroalimentación humana

**Tiempo:** 0:47 | **Acumulado:** 13:02

La retroalimentación humana se implementó en dos circuitos que conviene no mezclar.

El primero es la reproducción histórica, demostrativa: cuando la observación está disponible, el operador revisa la predicción archivada, y su evaluación queda vinculada a la predicción sin modificar ningún modelo. Estas revisiones no alimentan la recalibración.

El segundo es el circuito de la aplicación, donde sí ocurre la recalibración: cuando una alerta rechazada tiene una etiqueta corregida, una operación explícita ajusta una copia del modelo y registra una nueva versión.

No se implementó aprendizaje autónomo, porque no puede asumirse que toda corrección humana sea correcta.

---

## Diapositiva 15. Ensamble

**Tiempo:** 0:50 | **Acumulado:** 13:52

El último componente es el ensamble. Cada modelo produce una probabilidad, que se ajusta para que se parezca a lo que realmente ocurre, y las tres se promedian con un peso de un tercio cada una. Si el promedio es mayor o igual que 0,5, se emite la alerta.

Se eligió Soft Voting, y no votación por mayoría, para conservar la magnitud de las probabilidades. Por ejemplo, con salidas de 0,51, 0,51 y 0,01, dos modelos votan positivo, pero el promedio es 0,34 y no se emite alerta.

Falta saber si el ensamble aporta capacidad predictiva, y eso es lo que se evalúa a continuación.

---

## Diapositiva 16. Estrategia de evaluación (cuatro estudios)

**Tiempo:** 1:42 | **Acumulado:** 15:34

Hasta aquí se describió lo construido. Ahora, cómo se evaluó. Hay cuatro estudios, y en cada uno conviene tener claras tres cosas: qué se pregunta, con qué modelo y contra qué se compara.

El primero, en Melchor Romero: ¿ayudan los datos sintéticos y las anomalías cuando hay pocos datos? Se usa Random Forest y se compara contra Random Forest solo, sin esos agregados.

El segundo, en Pergamino: ¿cómo se comporta un modelo en períodos que no vio? Se usa la regresión logística y se compara contra la persistencia.

El tercero, también en Pergamino: ¿ayuda combinar los tres modelos? Se usa el ensamble y se compara contra cada modelo y contra la persistencia.

El cuarto: ¿mejoran las correcciones humanas al modelo? Se usa Random Forest y se compara contra el mismo modelo sin correcciones. [PAUSA]

La idea es simple. Cuando se mide el efecto de un agregado, se compara contra el mismo modelo sin él. Cuando se mide si el modelo sirve, se compara contra la persistencia, la regla que supone que la condición actual se mantiene.

En todos, positivo significa humedad por debajo del percentil 20 del entrenamiento y la métrica principal es el MCC. Y se distingue entre evidencia, lo que los datos sostienen, e indicio, lo que solo sugiere seguir investigando.

---

## Diapositiva 17. Primer estudio (Melchor Romero)

**Tiempo:** 1:31 | **Acumulado:** 17:05

El primer estudio pregunta si los datos sintéticos y las anomalías mejoran las predicciones cuando hay escasez. Aquí escasez significa menos ejemplos para entrenar: 99 en lugar de 199, y no días faltantes en el calendario. Esos 99 se eligieron de dos maneras: los más recientes del entrenamiento, o distribuidos en todo el período.

[PUNTERO: barra Base.] El punto de comparación es Random Forest solo, con los 199 ejemplos completos, sin datos sintéticos ni detección de anomalías. En el gráfico es la barra que dice Base. Se probaron 8 configuraciones, y el gráfico muestra 6, sobre 67 casos de 2024.

No hubo mejoras uniformes: los sintéticos y las anomalías por separado quedaron algo por encima de Random Forest solo y, combinados, por debajo.

[PUNTERO: las dos barras inferiores.] Lo más marcado está en las dos barras inferiores. Con los mismos 99 ejemplos, los más recientes alcanzaron un MCC de 0,14, y los distribuidos, de menos 0,04. Es un indicio, no una conclusión: una sola localidad, un solo año y sin una medida de la incertidumbre. Sugiere que importa no solo cuántos datos hay, sino cuándo ocurrieron. Queda ver qué pasa con más historia y en períodos posteriores.

---

## Diapositiva 18. Segundo estudio (Pergamino)

**Tiempo:** 1:41 | **Acumulado:** 18:46

[PUNTERO: esquema de los dos cortes.] El segundo estudio evalúa, en Pergamino, si un modelo simple le gana a la persistencia en períodos que no vio. El esquema muestra los dos cortes: con datos hasta 2022 se evalúa 2023, y con datos hasta 2023 se evalúan 2024 y 2025. El modelo es la regresión logística, elegida durante el desarrollo por simplicidad, porque ninguna familia superó claramente a las otras.

Con tres días de anticipación y 728 casos de 2024 y 2025, el MCC fue de 0,66 frente a 0,57 de la persistencia. Es una diferencia de unos 0,09, y [PUNTERO: primer recuadro.] el primer recuadro agrega cuánta confianza da. En 2024 y 2025 el intervalo del 95 %, que es el rango de valores compatibles con los datos, queda todo por encima del cero: hay evidencia favorable en ese período. En 2023 la diferencia fue parecida, pero el intervalo incluye el cero, y con esos datos no se puede establecer una diferencia concluyente. Eso no significa que no exista.

[PUNTERO: gráfico.] El modelo detectó 114 de los 128 casos positivos, frente a 83 de la persistencia, pero a cambio emitió 75 falsas alertas en lugar de 45. Como no se asignó costo a cada tipo de error, esta mejora no se traslada al riego, y es un resultado retrospectivo y exploratorio.

---

## Diapositiva 19. Tercer estudio (ensamble y horizonte)

**Tiempo:** 1:40 | **Acumulado:** 20:26

El tercer estudio responde dos preguntas: si combinar los tres modelos mejora la predicción y qué pasa cuando se pide anticipar más días. Se evaluó en Pergamino sobre 2023.

[PUNTERO: gráfico de la izquierda.] El gráfico de la izquierda muestra el MCC según los días de anticipación. A más días, todos los modelos empeoran. Y el ensamble no alcanzó el mayor MCC. El primer recuadro agrega que los intervalos de su diferencia con la persistencia incluyen el cero: con estos datos no se puede establecer una diferencia concluyente.

[PUNTERO: gráfico de la derecha.] El gráfico de la derecha muestra los errores a 3 días. El ensamble omitió 7 casos, frente a 31 de la persistencia, pero emitió 52 falsas alertas, frente a 28. Detecta más, a costa de avisar de más. [PAUSA]

[PUNTERO: segundo recuadro.] El segundo recuadro pide leer con cuidado los números del modelo. En 31 ocasiones el ensamble dio un valor muy alto, entre 0,9 y 1, con un promedio de 0,915. Pero la baja humedad ocurrió en el 64,5 % de esos casos, unos dos de cada tres. El modelo parecía más seguro de lo que acertaba. Por eso esos valores no se leen como porcentajes de riesgo.

Como 2023 ya se había usado en análisis previos, este estudio es exploratorio. Falta el cuarto: ¿ayuda la corrección humana?

---

## Diapositiva 20. Cuarto estudio (retroalimentación humana)

**Tiempo:** 1:26 | **Acumulado:** 21:52

El cuarto estudio pregunta si usar correcciones humanas mejora al modelo. Se comparó el modelo reajustado con las correcciones contra el mismo modelo reajustado sin ellas, sobre 362 casos de Pergamino de 2022 y con 5 repeticiones. Para ver qué pasa si hay errores humanos, se alteró a propósito el 10 % de las etiquetas.

[PUNTERO: gráfico.] El gráfico muestra, en cada repetición, la diferencia de MCC con correcciones menos sin ellas. Tres fueron positivas y muy pequeñas, y dos negativas. No hubo una mejora uniforme.

También se hizo una prueba con una persona. Un operador revisó 20 registros y aceptó los 20, y no identificó ninguna de las 4 etiquetas invertidas a propósito: [PUNTERO: 20 de 20 y 0 de 4.] son las dos cifras de la diapositiva, 20 de 20 y 0 de 4. Debe leerse con cautela: el operador estaba vinculado con el desarrollo y tenía a la vista la observación posterior y el umbral.

Aun así, deja una reflexión: incorporar a una persona no garantiza que su información sea correcta. La corrección humana es una fuente más y puede contener errores, y su calidad merece investigarse.

---

## Diapositiva 21. Resultados y limitaciones

**Tiempo:** 1:28 | **Acumulado:** 23:20

Es momento de volver a la pregunta que quedó abierta al comienzo: ¿integrar estos componentes mejora la detección temprana bajo escasez, ruido y variabilidad de datos? La evidencia no respaldó la hipótesis en su formulación general. [PAUSA]

[PUNTERO: las tres franjas.] La diapositiva ordena lo hallado en tres franjas. En verde, lo que se logró: implementar una arquitectura con factibilidad técnica y registrar la retroalimentación de forma trazable. En amarillo, resultados mixtos: sin mejoras uniformes con sintéticos y anomalías, un ensamble sin superioridad sistemática y, en Pergamino, más detección pero también más falsas alertas. Y en rojo, la hipótesis no quedó respaldada, también porque las correcciones no mostraron una mejora uniforme.

Eso no vuelve falsa la hipótesis en todo contexto: los datos y períodos estudiados no la sostienen.

[PUNTERO: panel de la derecha.] Los límites figuran en el panel de la derecha: fuentes satelitales y de reanálisis, cerca de una cuarta parte de los días de Melchor Romero con entradas completadas, correcciones simuladas con un solo operador, y ausencia de medición del ahorro de agua o del rendimiento. Entre lo que se logró y lo que no, hay algo que conviene ver funcionando.

---

## Diapositiva 22. Recorridos de demostración (video)

**Tiempo:** 0:36 + video 2:59 | **Acumulado:** 26:55

[VERIFICAR: que el video tenga audio y reproduzca sin cortes.] Para ver cómo quedaron integrados los componentes, se presenta un video de 3 minutos. Recorre los casos históricos de Pergamino y de Melchor Romero, con el reloj simulado, la predicción que permanece fija y la revisión humana registrada por separado, y un laboratorio con sensores simulados.

INICIAR EL VIDEO (2:59). No se habla durante la reproducción.

AL TERMINAR EL VIDEO: lo recorrido muestra una arquitectura funcional, que conserva la trazabilidad de las predicciones y de las intervenciones realizadas. Con eso a la vista, llega el momento de las conclusiones.

---

## Diapositiva 23. Conclusiones

**Tiempo:** 1:13 | **Acumulado:** 28:08

Tres ideas resumen el trabajo.

Primera: la factibilidad técnica no es mejora predictiva. Se implementó una arquitectura modular y trazable, pero no se demostró una mejora atribuible a la combinación de componentes, y la eficacia agronómica quedó fuera de lo evaluado.

Segunda: con datos limitados, importa no solo cuántos hay sino cómo se distribuyen en el tiempo. Es un indicio que merece investigarse, no una regla general.

Tercera: la anticipación debe leerse junto con los errores. En Pergamino hubo más detección que con la persistencia, a costa de más falsas alertas, y las salidas altas no son porcentajes de riesgo validados. [PAUSA]

Estas conclusiones valen para los datos y los períodos estudiados. No son un fracaso: la propuesta se sometió a una evaluación experimental que delimitó con evidencia dónde la hipótesis no se sostiene y qué habría que cambiar para volver a ponerla a prueba. Y de ahí sale el camino a seguir.

---

## Diapositiva 24. Trabajo futuro

**Tiempo:** 1:00 | **Acumulado:** 29:08

El trabajo es el punto de partida de una línea de investigación sobre arquitecturas de inteligencia artificial que se adapten a escenarios con información limitada, cambiante y con participación humana.

Para volver a contrastar la hipótesis con rigor, la diapositiva propone seis pasos: una campaña independiente con protocolo definido antes de ver los resultados, referencias agronómicas y especialistas, y medir la disponibilidad real de los datos y sus errores.

El cuarto paso, participantes ajenos al desarrollo, conecta con la calidad de la retroalimentación humana. Queda abierta una línea: definir con qué criterios se acepta, se rechaza o se revierte una actualización del modelo.

Los dos últimos son calibrar y fijar umbrales con datos separados, y una prueba prospectiva. Con esto se cierra el recorrido.

---

## Diapositiva 25. Cierre

**Tiempo:** 0:36 | **Acumulado:** 29:44

Para terminar, quiero agradecer nuevamente a Camilo por el acompañamiento durante todo este proceso, a los integrantes del jurado por su tiempo y a todos los que me acompañaron en esta etapa de formación.

Fue una experiencia de mucho aprendizaje y el punto de partida de una línea de investigación que espero seguir profundizando. Incluso cuando la evidencia no confirma lo esperado, deja un camino más claro.

Muchas gracias. Quedo a disposición para las consultas.

---
