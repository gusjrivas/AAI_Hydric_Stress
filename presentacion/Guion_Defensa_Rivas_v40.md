# Guion de defensa v40

**3.423 palabras habladas.** Exposición: 24:00 sin el video (ritmo de referencia: 143 palabras por minuto). Con el video (4:00): 28:00. Máximo absoluto: 30:00.

**Novedades.** v40: la diapositiva 17 dice que Random Forest solo es la barra «Base» del gráfico. v39: se dice «Random Forest solo» en lugar de «base», y «persistencia» cuando corresponde. v38: la diapositiva 17 define la configuración base (Random Forest con los 199 ejemplos, sin sintéticos ni anomalías; no es la persistencia). Suma unos 20 segundos: el total pasa a unos 28:20. v37: la diapositiva 1 ya no plantea la pregunta, porque la diapositiva 2 la plantea; se evita decir lo mismo dos veces. v35: la diapositiva 17 define qué significa escasez en este trabajo (99 ejemplos en lugar de 199, distribuidos o recientes, y no días faltantes).

**Hilo conductor:** una pregunta que va creciendo. ¿Se puede anticipar el estrés hídrico? (2) ¿Y qué pasa si los datos son imperfectos? (2) ¿Qué herramientas hay y alguien las juntó? (3 y 4) ¿Qué aporta cada una y qué pasa al combinarlas? (4) Se define qué construir (5 a 7), cómo prepararlo (8), cómo modelarlo y medirlo (9), sobre qué arquitectura (10 a 15), y se evalúa en cuatro estudios (16 a 20). La respuesta se da en la 21, y el video (22) muestra lo que sí funcionó. Cada diapositiva termina con una frase que abre la siguiente: son las que empiezan con «Queda ver», «Falta» o «Con eso».

Cómo usarlo: no hace falta memorizarlo palabra por palabra. Importan la idea de cada párrafo, los números y el orden. En la diapositiva 22 no se habla durante el video.

## Mapa de tiempos

| N.º | Diapositiva | Tiempo | Acumulado |
|---|---|---|---|
| 1 | Portada | 0:37 | 0:37 |
| 2 | Contexto y motivación | 1:07 | 1:44 |
| 3 | Estado del arte | 0:51 | 2:35 |
| 4 | Síntesis y vacancia identificada | 0:49 | 3:24 |
| 5 | Objetivos y alcance del trabajo | 0:56 | 4:20 |
| 6 | Enfoque metodológico | 1:06 | 5:26 |
| 7 | Formulación del problema y fuentes de datos | 0:57 | 6:23 |
| 8 | Preparación y mecanismos de robustez | 0:52 | 7:15 |
| 9 | Diseño experimental y estrategia de modelado | 1:03 | 8:18 |
| 10 | Arquitectura de la solución | 0:50 | 9:08 |
| 11 | Registro de modelos y conservación de la información | 0:48 | 9:56 |
| 12 | Consulta del estado y tratamiento de incidencias | 0:39 | 10:35 |
| 13 | Reproducción histórica y disponibilidad temporal | 0:44 | 11:19 |
| 14 | Persistencia y trazabilidad del feedback | 0:44 | 12:03 |
| 15 | Integración del ensamble predictivo | 0:55 | 12:58 |
| 16 | Estrategia de evaluación | 0:43 | 13:41 |
| 17 | Evaluación de los mecanismos de robustez en Melchor Romero | 1:26 | 15:07 |
| 18 | Evaluación temporal en Pergamino | 1:45 | 16:52 |
| 19 | Evaluación del ensamble y del horizonte de anticipación | 1:24 | 18:16 |
| 20 | Evaluación de la retroalimentación y la recalibración | 1:20 | 19:36 |
| 21 | Alcance de la evidencia respecto de la hipótesis | 1:25 | 21:01 |
| 22 | Recorridos de demostración (video) | 0:30 + 4:00 video | 25:31 |
| 23 | Conclusiones generales | 1:04 | 26:35 |
| 24 | Trabajo futuro | 0:53 | 27:28 |
| 25 | Cierre | 0:32 | 28:00 |

**Puntos de control (con cronómetro):** la 5 termina a los 4:20, la 9 a los 8:18, la 15 a los 12:58, la 21 a los 21:01; el video arranca a los 21:31 y la exposición termina a los 28:00.

**Si te pasás de tiempo:** recortá en las diapositivas 7, 8 y 10. **Si te sobra:** pausá más en los gráficos (17 a 20).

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

### Diapositiva 1. Portada (0:37, acumulado 0:37)

> En pantalla: Portada: título, autor, director y jurados, ilustración de un campo cultivado

Buenas tardes. Antes de comenzar, quiero agradecer a los integrantes del jurado por su tiempo, a Camilo, mi director, por el acompañamiento durante todo el desarrollo del trabajo, y a quienes están presentes hoy.

El trabajo se titula «Arquitectura de inteligencia artificial para detección temprana de estrés hídrico en cultivos hortícolas bajo escenarios de escasez y variabilidad de datos».

### Diapositiva 2. Contexto y motivación (1:07, acumulado 1:44)

> En pantalla: Contexto y motivación | INTRODUCCIÓN GENERAL | Serie ideal | Serie real | Agua insuficiente para la planta | Riego por observación y experiencia | Faltantes, ruido, anomalías y pocos históricos | Disponer de mediciones no implica contar con información adecuada

Cuando una planta sufre por falta de agua, el daño puede empezar antes de que se note. El trabajo nace de una temática abordada en la cursada de Agricultura Digital, que despertó el interés por profundizar en ella. Una de sus problemáticas fue la gestión del riego: sin agua suficiente, se afectan el crecimiento, el rendimiento y la calidad.

En muchos casos, el riego se decide por experiencia y observación directa. El problema es el momento: cuando los síntomas se ven, el cultivo ya puede haber empezado a sufrir. De ahí surge una primera pregunta: ¿es posible anticipar esas condiciones con inteligencia artificial?

Y aparece una segunda, menos evidente: ¿qué ocurre cuando los datos no son los ideales? La diapositiva contrasta una serie ideal, continua y completa, con una real, con ruido, picos y tramos sin datos, que son las franjas sombreadas. Tener mediciones no equivale a tener información adecuada, y ese segundo escenario es el foco del trabajo.

### Diapositiva 3. Estado del arte (0:51, acumulado 2:35)

> En pantalla: Estado del arte | INTRODUCCIÓN GENERAL | Modelado predictivo | Detección de anomalías | Datos sintéticos | Retroalimentación humana | Ninguna familia de algoritmos es una solución general | En el corpus relevado, ningún antecedente integró los cuatro componentes

¿Qué herramientas ofrece la literatura para un problema así? La revisión de antecedentes ordenó cuatro componentes. El modelado predictivo anticipa condiciones futuras a partir de información histórica. La detección de anomalías identifica observaciones atípicas. Los datos sintéticos buscan compensar la falta de datos. Y la retroalimentación humana incorpora el conocimiento de un operador para revisar las predicciones.

Además, ninguna familia de algoritmos es una solución general: la técnica adecuada depende de la cantidad de observaciones, de la estructura temporal, de la calidad de las etiquetas y de lo que se desea predecir, y una mayor complejidad no garantiza mejores resultados.

Cada componente tiene su camino recorrido. Pero la franja inferior adelanta algo: ningún antecedente los integró. ¿Qué significa eso para este trabajo?

### Diapositiva 4. Síntesis y vacancia identificada (0:49, acumulado 3:24)

> En pantalla: Síntesis y vacancia identificada | INTRODUCCIÓN GENERAL | Modelado predictivo | Datos sintéticos | Detección de anomalías | Retroalimentación humana | No se identificó un enfoque que integrara los cuatro componentes | Estudiados por separado o en combinaciones parciales | Hipótesis: la combinación de los cuatro componentes puede mejorar la detección temprana frente a configuraciones de referencia, particularmente bajo escasez, ruido y variabilidad de datos

Significa que hay un espacio sin explorar. El recuadro central lo resume: los cuatro componentes se habían estudiado por separado o en combinaciones parciales, y no se identificó un enfoque que los integrara para abordar este problema. Ahí está la vacancia.

De ella surge la hipótesis de la parte inferior: la combinación de los cuatro componentes puede mejorar la detección temprana frente a configuraciones de referencia, particularmente bajo escasez, ruido y variabilidad de datos.

Pero integrar técnicas no garantiza un mejor resultado. La pregunta del trabajo es qué aporta cada componente y qué ocurre al combinarlos, y queda abierta hasta presentar los resultados. Para responderla, primero hay que fijar qué se va a construir y hasta dónde.

### Diapositiva 5. Objetivos y alcance del trabajo (0:56, acumulado 4:20)

> En pantalla: Círculos concéntricos (General, Específicos, Fuera del alcance) y, a la derecha, el objetivo general, los cuatro objetivos específicos y lo que queda fuera del alcance

Con esa hipótesis como punto de partida, el objetivo general fue diseñar, implementar y evaluar una arquitectura de inteligencia artificial que permita anticipar condiciones de baja humedad del suelo, como apoyo a la decisión. En el esquema, el objetivo general ocupa el centro y, por fuera, queda lo que no forma parte del alcance.

Los objetivos específicos fueron cuatro: preparar las series temporales, estimar la probabilidad de baja humedad a 3 días, comparar el efecto de los sintéticos y de las anomalías ante escasez y ruido, e integrar alertas, revisión humana y trazabilidad.

Quedan fuera los sensores físicos, el control automático del riego y la validación agronómica en campo. El sistema aporta información para una decisión, no reemplaza a quien debe tomarla. Con el alcance claro, queda ver cómo se llevó adelante.

### Diapositiva 6. Enfoque metodológico (1:06, acumulado 5:26)

> En pantalla: Enfoque metodológico | INTRODUCCIÓN ESPECÍFICA | Fuentes y sensores / insumos | Mecanismos de IA / contribución central | Alerta trazable / apoyo a la decisión | Investigación aplicada cuantitativa | CRISP-DM adaptado | Estrategia incremental y modular | Unidad de evidencia: ejecución reconstruible | Línea base científica y técnica | Funcionamiento y desempeño por separado

El esquema superior ordena el recorrido: las fuentes y los sensores son los insumos, los mecanismos de inteligencia artificial son la contribución central y la alerta trazable es el apoyo a la decisión.

Debajo figuran los rasgos metodológicos: una investigación aplicada y cuantitativa, con una adaptación de CRISP-DM y una estrategia incremental y modular que permite activar o desactivar componentes para atribuir las diferencias a mecanismos concretos. La unidad de evidencia es una ejecución reconstruible, con una línea base científica y otra técnica.

La última tarjeta resume la distinción que atraviesa toda la exposición. La factibilidad técnica es lograr que los componentes se integren y funcionen. El desempeño predictivo, demostrar que esa integración mejora las predicciones. La eficacia agronómica, determinar si reduce el consumo de agua o mejora el rendimiento. El trabajo evalúa las dos primeras. La tercera queda fuera de su alcance. Y para evaluar las dos primeras, hay que formular el problema con precisión.

### Diapositiva 7. Formulación del problema y fuentes de datos (0:57, acumulado 6:23)

> En pantalla: Formulación del problema y fuentes de datos | INTRODUCCIÓN ESPECÍFICA | t | t + 1 | t + 2 | t + 3 | Información hasta t | Posterior a t: no se usa | Predicción en t / probabilidad para t + 3 | Observación en t + 3 / humedad < percentil 20 del entrenamiento | Melchor Romero / ESA CCI y NASA POWER | Pergamino / ERA5-Land y NASA POWER | Sin sensores / satélite y reanálisis

El problema se formuló como una clasificación binaria sobre series temporales, como muestra la línea de tiempo. En un día t, solo se dispone de información hasta t, y lo posterior no se utiliza. Con esa información se estima la probabilidad de que, en t más 3, la humedad del suelo esté por debajo del percentil 20 calculado con los datos de entrenamiento.

Ese percentil es una definición operativa y reproducible de baja humedad, no un diagnóstico agronómico de estrés hídrico. Y no debe confundirse con el umbral de 0,5, que convierte la probabilidad en alerta.

Los datos son de Melchor Romero, con humedad de ESA CCI, y de Pergamino, con ERA5-Land, ambas con variables de NASA POWER: estimaciones satelitales y de reanálisis, sin sensores propios. Falta prepararlos sin que el modelo vea el futuro.

### Diapositiva 8. Preparación y mecanismos de robustez (0:52, acumulado 7:15)

> En pantalla: Preparación y mecanismos de robustez | INTRODUCCIÓN ESPECÍFICA | Ingesta de datos | ESA CCI: humedad del suelo / NASA POWER: variables meteorológicas | Preparación temporal | Grilla diaria por localización / Retardos de 1, 2 y 3 días / Medias móviles causales de 3 y 7 días | Robustez | Isolation Forest: anomalías sin etiquetas / Sintéticos: solo del entrenamiento | Imputación causal: solo entradas, hacia adelante | Percentil y parámetros solo con el entrenamiento, y el objetivo no se imputa

La prioridad antes de modelar fue evitar la fuga de información: que el modelo acceda, sin querer, a datos del futuro. El esquema recorre tres bloques: ingesta, preparación temporal y robustez.

La preparación arma una grilla diaria por localización, con retardos de 1, 2 y 3 días y medias móviles de 3 y 7 días, calculadas solo con datos pasados. La imputación es causal: solo se completan las entradas, hacia adelante, y la variable objetivo nunca se imputa. En la robustez, Isolation Forest detecta anomalías sin etiquetas y los sintéticos se generan solo con el entrenamiento. El percentil y los parámetros de preparación también se calculan solo con el entrenamiento.

Con los datos listos, la pregunta es qué modelos usar y cómo juzgarlos.

### Diapositiva 9. Diseño experimental y estrategia de modelado (1:03, acumulado 8:18)

> En pantalla: Diseño experimental y estrategia de modelado | INTRODUCCIÓN ESPECÍFICA | Motor / modelos | Decisión / umbral de 0,5 | Juez / métrica | Regresión logística | Random Forest (predictor común) | Hist Gradient Boosting | Ensamble Soft Voting | 0 | 0,5 | 1 | sin alerta | alerta | De probabilidad a clase | MCC | Coeficiente de correlación de Matthews | Complementan: precisión, exhaustividad, F1, ROC y AP | Referencia: persistencia | Configuraciones: base, sintéticos, anomalías, ambos, escasez distribuida o reciente y ruid

El diseño se resume en un motor, una decisión y un juez.

El motor son tres modelos con estrategias de aprendizaje distintas: la regresión logística, una referencia lineal e interpretable, Random Forest, que combina muchos árboles y representa relaciones no lineales, e Hist Gradient Boosting, que aprende en forma secuencial con árboles. Y sobre ellos, un ensamble por Soft Voting. En Melchor Romero, Random Forest fue el predictor común, para atribuir las diferencias a los mecanismos de robustez y no al algoritmo.

La decisión es el umbral de 0,5: por debajo no hay alerta y por encima sí. El juez es la métrica: el coeficiente de correlación de Matthews, MCC, porque considera los cuatro componentes de la matriz de confusión, y se complementa con precisión, exhaustividad, F1, ROC y AP. La referencia es la persistencia, que supone que la condición actual se mantiene.

Queda ver sobre qué arquitectura corre todo.

### Diapositiva 10. Arquitectura de la solución (0:50, acumulado 9:08)

> En pantalla: Esquema: Usuario, Interfaz web (React, TypeScript y Vite; consulta y revisión), HTTP/JSON, Servicio de aplicación (FastAPI y Python: Ingesta, Calidad, Predicción, Human feedback), API, MLflow (registro de modelos), PostgreSQL (metadatos), MinIO (artefactos), Datos locales (Parquet, observaciones). Todo dentro de Docker Compose, «Prototipo local de demostración»

La arquitectura se lee de izquierda a derecha, dentro de Docker Compose, como un prototipo local de demostración. El usuario consulta y revisa las alertas en una interfaz web, hecha con React, TypeScript y Vite, que por HTTP y JSON se comunica con el servicio de aplicación, desarrollado con FastAPI y Python, con cuatro módulos: ingesta, calidad, predicción y retroalimentación humana.

Ese servicio se conecta por API con MLflow, que registra los modelos, apoyado en PostgreSQL para los metadatos y en MinIO para los artefactos. Debajo, los datos locales en Parquet.

Los componentes están desacoplados, para cambiar un predictor o sumar un mecanismo sin reconstruir el resto. Pero una arquitectura que actualiza modelos necesita recordar qué hizo cada uno.

### Diapositiva 11. Registro de modelos y conservación de la información (0:48, acumulado 9:56)

> En pantalla: Registro de modelos y conservación de la información | DISEÑO E IMPLEMENTACIÓN | MLflow / registro de versiones | PostgreSQL / información descriptiva | MinIO / archivos de los modelos | Parquet / series de observaciones | Modelo V1 / base | Modelo V2 / actualización | Revisiones humanas aplicadas | Alertas emitidas / permanecen ligadas a V1 | Datos de la recalibración / huella del contenido registrada | El linaje documenta la actualización, pero no demuestra una mejora de desempeño

Cuando los modelos pueden actualizarse, no alcanza con conocer la última versión: hay que saber qué versión produjo cada predicción. MLflow registra los modelos y sus versiones, y los demás componentes guardan los metadatos, los archivos y las series.

Como muestra el esquema, si una alerta fue emitida por el modelo V1 y luego, tras las revisiones humanas aplicadas, una recalibración dio origen a V2, esa alerta sigue ligada a V1, y los datos de la recalibración se identifican con una huella de su contenido. Pero, como dice la última línea, el linaje documenta la actualización, no demuestra una mejora de desempeño. Eso exige una evaluación independiente. Queda otro caso: cuando no se puede predecir.

### Diapositiva 12. Consulta del estado y tratamiento de incidencias (0:39, acumulado 10:35)

> En pantalla: Flujo: Solicitud de pronóstico, ¿Historial suficiente?, ¿Contrato de uso compatible?, Inferencia con el predictor activo, Alerta trazable (probabilidad, fecha y modelo). Si la respuesta es No: «No se emite alerta: error con la causa» y «Se bloquea la inferencia». Abajo: «Una alerta negativa es una clasificación del modelo. Un error de procesamiento no significa ausencia de riesgo»

¿Qué ocurre cuando no se dan las condiciones para predecir? Ante una solicitud de pronóstico, el flujo plantea dos preguntas: si hay historial suficiente y si el contrato de uso del predictor es compatible. Si ambas son afirmativas, se ejecuta la inferencia y se emite una alerta trazable, con probabilidad, fecha y modelo. Si no, se bloquea la inferencia y se informa la causa.

Una alerta negativa es una clasificación del modelo. Un error de procesamiento no significa ausencia de riesgo. Queda por ver cómo mostrar todo esto sin sensores en tiempo real.

### Diapositiva 13. Reproducción histórica y disponibilidad temporal (0:44, acumulado 11:19)

> En pantalla: Reproducción histórica y disponibilidad temporal | DISEÑO E IMPLEMENTACIÓN | Reloj simulado | Antes del origen / No disponible | Desde el origen / Clase predicha | Fecha objetivo / Se revela lo observado, si existe | La predicción archivada permanece fija: no se reentrena ni se vuelve a ejecutar el modelo | Procedencia de cada fecha | Medida | Imputada | Sin dato en la fuente | No determinado

¿Cómo mostrar el comportamiento de la arquitectura sin sensores transmitiendo en tiempo real? Con una reproducción histórica que usa un reloj simulado. Antes del origen, es decir, de la fecha de emisión, la predicción no está disponible. Desde el origen, se muestra la clase predicha. Y recién cuando el reloj llega a la fecha objetivo se revela lo observado, si existe. Así se reproduce algo propio del problema: al predecir, todavía no se conoce el resultado.

La predicción archivada permanece fija, sin reentrenar ni volver a ejecutar el modelo, y se conserva la procedencia de cada dato. Falta el componente más delicado: la participación humana.

### Diapositiva 14. Persistencia y trazabilidad del feedback (0:44, acumulado 12:03)

> En pantalla: Dos circuitos: Reproducción histórica (demostrativa): predicción archivada, observación disponible, revisión separada. Aplicación base (recalibración): alerta rechazada, recalibración explícita, nueva versión vinculada. Abajo: «Las revisiones de las reproducciones históricas no alimentan la recalibración, y no hay aprendizaje continuo autónomo»

La retroalimentación humana se implementó en dos circuitos que conviene no mezclar.

El primero es la reproducción histórica, demostrativa: cuando la observación está disponible, el operador revisa la predicción archivada, y su evaluación queda vinculada a la predicción sin modificar ningún modelo. Estas revisiones no alimentan la recalibración.

El segundo es la aplicación base, donde sí ocurre la recalibración: cuando una alerta rechazada tiene una etiqueta corregida, una operación explícita ajusta una copia del modelo y registra una nueva versión.

No se implementó aprendizaje autónomo, porque no puede asumirse que toda corrección humana sea correcta. Esa decisión de diseño cobra relevancia en la evaluación.

### Diapositiva 15. Integración del ensamble predictivo (0:55, acumulado 12:58)

> En pantalla: Integración del ensamble predictivo | DISEÑO E IMPLEMENTACIÓN | Regresión logística | Calibrador | Random Forest | Calibrador | Hist Gradient Boosting | Calibrador | Promedio / pesos de un tercio | Alerta / promedio ≥ 0,5 | Dos votos positivos no implican alerta: importa la magnitud | Componente faltante: horizonte no disponible | Pergamino: 9 modelos y 9 calibradores

El último componente es el ensamble. Cada modelo produce una probabilidad que pasa por su calibrador, y las tres se promedian con un peso de un tercio cada una. Si el promedio es mayor o igual que 0,5, se emite la alerta, y si falta un componente, ese horizonte se informa como no disponible.

Se eligió Soft Voting, y no votación por mayoría, para conservar la magnitud de las probabilidades. Por ejemplo, con salidas de 0,51, 0,51 y 0,01, dos modelos votan positivo, pero el promedio es 0,34 y no se emite alerta. Para Pergamino se prepararon 9 modelos y 9 calibradores, uno por cada familia y horizonte de 1, 2 y 3 días.

Falta saber si el ensamble aporta capacidad predictiva, y eso es lo que se evalúa a continuación.

### Diapositiva 16. Estrategia de evaluación (0:43, acumulado 13:41)

> En pantalla: Estrategia de evaluación | ENSAYOS Y RESULTADOS | 1 | Melchor Romero | Sintéticos, anomalías, escasez y ruido | 2 | Pergamino | Períodos temporalmente posteriores | 3 | Ensamble | Combinar modelos y ampliar el horizonte de uno a tres días | 4 | Retroalimentación | Efecto de las correcciones y conservación trazable | Positivo: humedad < percentil 20 del entrenamiento | Métrica principal: MCC | Referencia: persistencia

Hasta aquí se describió lo construido. La evaluación se organizó en cuatro estudios, cada uno con su pregunta. En Melchor Romero, qué efecto tienen los datos sintéticos, las anomalías, la escasez y el ruido. En Pergamino, cómo se comportan los modelos en períodos posteriores. Tercero, si combinar modelos y ampliar el horizonte ayuda. Y cuarto, qué efecto tienen las correcciones humanas.

En todos, positivo significa humedad por debajo del percentil 20 del entrenamiento, la métrica principal es el MCC y la referencia es la persistencia. Y se distingue entre evidencia, lo que los datos sostienen, e indicio, lo que solo sugiere seguir investigando.

### Diapositiva 17. Evaluación de los mecanismos de robustez en Melchor Romero (1:26, acumulado 15:07)

> En pantalla: Gráfico de barras del MCC en seis configuraciones: Base −0,014, Con datos sintéticos 0,058, Con detección de anomalías 0,011, Con ambos componentes −0,071, Mitad del entrenamiento distribuida −0,038, Mitad más reciente del entrenamiento 0,142. Recuadros: «Sintéticos y anomalías: sin mejoras uniformes» y «MCC 0,142 frente a −0,038»

El primer estudio parte de una pregunta concreta: ¿los datos sintéticos y las anomalías mejoran las predicciones cuando hay escasez? Aquí escasez significa menos ejemplos para entrenar: 99 en lugar de 199, y no días faltantes en el calendario. Esos 99 se eligieron de dos maneras, distribuidos a lo largo de todo el período de entrenamiento o concentrados en su tramo más reciente.

Para medir el aporte de cada componente hace falta un punto de comparación: Random Forest solo, entrenado con los 199 ejemplos completos, sin datos sintéticos y sin detección de anomalías. En el gráfico es la barra que dice Base. No es la persistencia, que es otra referencia y se usa en Pergamino. Se compararon 8 configuraciones con 5 semillas sobre 67 casos comunes de 2024, y el gráfico muestra el MCC medio de 6 de ellas.

No hubo mejoras uniformes. Random Forest solo, la barra Base, quedó cerca de cero. Con sintéticos y con anomalías por separado, los valores fueron algo superiores. Al combinarlos, el resultado fue más bajo que el de Random Forest solo.

Llaman la atención las dos barras inferiores. Con los mismos 99 ejemplos, la mitad más reciente del entrenamiento alcanzó un MCC de 0,14, y la mitad distribuida, de aproximadamente menos 0,04. Es un indicio, no una conclusión: una sola localidad, un solo año, sin intervalo de incertidumbre y con cerca de una cuarta parte de los días sin observación original. Sugiere que importa no solo cuántos datos hay, sino cuándo ocurrieron. Queda ver qué pasa con más historia y en períodos posteriores.

### Diapositiva 18. Evaluación temporal en Pergamino (1:45, acumulado 16:52)

> En pantalla: Arriba, dos cortes: ajuste hasta 2022 y evaluación 2023, ajuste hasta 2023 y evaluación 2024–2025. Gráfico (3 días, 2024–2025, 728 casos): casos positivos detectados de 128, regresión logística 114 y persistencia 83, y falsas alertas 75 y 45. Recuadros: «MCC 0,66 frente a 0,57. Intervalo sin cero en 2024–2025 y con cero en 2023» y «Más detección, más falsas alertas. No se asignó costo a cada error. Resultado retrospectivo y exploratorio»

El segundo estudio, en Pergamino, evaluó cómo se comportan los modelos en períodos que no vieron. Hay dos cortes: con datos hasta 2022 se evalúa 2023, y con datos hasta 2023 se evalúan 2024 y 2025. Con un margen práctico de 0,05 definido de antemano, ninguna familia mostró superioridad estable y se eligió por simplicidad la regresión logística, que se comparó con la persistencia.

Los intervalos son del 95 % para la diferencia de MCC respecto de la persistencia. Si incluyen el cero, con estos datos no puede establecerse una diferencia concluyente, y eso no equivale a afirmar que la diferencia no exista. Si no lo incluyen, hay evidencia favorable en ese período, sin que eso implique utilidad práctica.

En 2024 y 2025, a 3 días, sobre 728 casos, el MCC fue de 0,66 frente a 0,57 de la persistencia. La diferencia, de unos 0,09, tiene un intervalo de aproximadamente 0,02 a 0,18, que no incluye el cero. En 2023 la diferencia fue similar, pero su intervalo, de aproximadamente menos 0,01 a 0,21, sí lo incluye: ese resultado no es concluyente.

Y el gráfico muestra la contrapartida. A la izquierda, el modelo detectó 114 de los 128 casos positivos, frente a 83 de la persistencia. A la derecha, emitió 75 falsas alertas en lugar de 45. No se asignó costo a cada tipo de error, de modo que esta mejora no se traslada al riego. Es un análisis retrospectivo y exploratorio. Queda ver si combinar los tres modelos mejora este resultado.

### Diapositiva 19. Evaluación del ensamble y del horizonte de anticipación (1:24, acumulado 18:16)

> En pantalla: Izquierda: líneas del MCC según horizonte (1, 2 y 3 días, Pergamino 2023) para ensamble, persistencia, regresión logística e HistGradientBoosting. Derecha: a tres días, omisiones (ensamble 7, persistencia 31) y falsas alertas (52 y 28). Abajo: «El ensamble no alcanzó el mayor MCC, y sus intervalos frente a la persistencia incluyen el cero» y «A 3 días, 31 salidas del ensamble entre 0,9 y 1,0: media 0,915 y proporción observada 0,645»

El tercer estudio evaluó el ensamble y el horizonte de anticipación, en Pergamino sobre 2023. En el gráfico de la izquierda, el MCC baja en todos los modelos al pasar de 1 a 3 días, y el ensamble no es el más alto en ningún horizonte. Se esperaba más robustez al combinar modelos, pero no hay superioridad sistemática, y los intervalos de su diferencia con la persistencia incluyen el cero en los tres: no permiten establecer una diferencia concluyente.

En el gráfico de la derecha, a 3 días, el ensamble omitió 7 casos positivos frente a 31 de la persistencia, pero emitió 52 falsas alertas frente a 28.

El recuadro naranja plantea cómo leer las salidas del modelo. Con probabilidades bien calibradas, salidas cercanas a 0,9 deberían acertar en nueve de cada diez casos. Pero en las 31 predicciones con salidas entre 0,9 y 1, la media fue de 0,915 y la proporción de casos positivos observados fue de 0,645. Las salidas altas sobreestimaron la frecuencia observada, y por eso no se interpretan como porcentajes de riesgo validados.

Por último, 2023 ya había intervenido en análisis previos: el estudio es exploratorio. Falta el cuarto estudio: ¿ayuda la corrección humana?

### Diapositiva 20. Evaluación de la retroalimentación y la recalibración (1:20, acumulado 19:36)

> En pantalla: Gráfico (Pergamino 2022, 362 casos, diferencia de MCC por semilla, con correcciones menos sin ellas): semilla 0 −0,034, semilla 1 0,008, semilla 2 0,007, semilla 3 0,004, semilla 4 −0,001. «Tres diferencias positivas y dos negativas: sin mejora uniforme». Recuadros: «20 de 20 registros aceptados por el único operador» y «0 de 4 etiquetas invertidas identificadas»

El cuarto estudio evaluó si usar correcciones humanas para reajustar el modelo lo mejora. Se compararon tres condiciones: sin información adicional, reajustado con datos nuevos, y reajustado con esos datos más las correcciones, con un 10 % de etiquetas alteradas de forma controlada. Se evaluaron 362 casos de Pergamino de 2022, con 5 semillas. El gráfico muestra, por semilla, la diferencia de MCC con y sin correcciones: tres positivas, de entre 0,004 y 0,008, y dos negativas, la mayor la de la semilla 0, de menos 0,034. No hubo una mejora uniforme.

También se hizo una prueba con una persona. Un operador revisó 20 registros. Aceptó los 20 y no identificó ninguna de las 4 etiquetas invertidas deliberadamente: son las dos cifras que se ven en la diapositiva, 20 de 20 y 0 de 4. Debe leerse con cautela: el operador estaba vinculado con el desarrollo y tenía a la vista la observación posterior y el umbral.

Aun así, deja una reflexión: incorporar a una persona no garantiza que su información sea correcta. La corrección humana es una fuente más y puede contener errores, y su calidad merece investigarse.

### Diapositiva 21. Alcance de la evidencia respecto de la hipótesis (1:25, acumulado 21:01)

> En pantalla: Tres franjas: verde «Se logró», amarilla «Resultados mixtos o condicionados» y roja «Hipótesis no respaldada». A la derecha, panel de Limitaciones (satélite y reanálisis, umbral relativo, ~25 % de entradas completadas, correcciones simuladas y un solo operador, sin ahorro de agua ni rendimiento)

Es momento de volver a la pregunta que quedó abierta al comienzo: ¿integrar estos componentes mejora la detección temprana bajo escasez, ruido y variabilidad de datos? La evidencia no respaldó la hipótesis en su formulación general.

La diapositiva ordena lo hallado en tres franjas. En verde, lo que se logró: implementar una arquitectura con factibilidad técnica y registrar la retroalimentación de forma trazable. En amarillo, resultados mixtos o condicionados: sintéticos y anomalías sin mejoras uniformes y, combinados, por debajo de Random Forest solo, un ensamble sin superioridad sistemática y, en Pergamino, más detección pero también más falsas alertas. Y en rojo, la hipótesis no quedó respaldada en su formulación general, también porque las correcciones no mostraron una mejora uniforme.

Eso no vuelve falsa la hipótesis en todo contexto: los datos y períodos estudiados no la sostienen.

Los límites figuran en el panel de la derecha: fuentes satelitales y de reanálisis, un umbral relativo que no es un diagnóstico, cerca de una cuarta parte de los días de Melchor Romero con entradas completadas, correcciones simuladas con un solo operador, y ausencia de medición del ahorro de agua o del rendimiento. Entre lo que se logró y lo que no, hay algo que conviene ver funcionando.

### Diapositiva 22. Recorridos de demostración (video) (0:30 + 4:00 de video, acumulado 25:31)

> En pantalla: Video de demostración (la diapositiva muestra el fotograma de portada)

Para ver cómo quedaron integrados los componentes, se presenta un video de 4 minutos. Recorre los casos históricos de Pergamino y de Melchor Romero, con el reloj simulado, la predicción que permanece fija y la revisión humana registrada por separado, y un laboratorio con sensores simulados.

[INICIAR EL VIDEO. No se habla durante la reproducción, 4:00.]

[AL TERMINAR EL VIDEO] Lo recorrido muestra una arquitectura funcional, que conserva la trazabilidad de las predicciones y de las intervenciones realizadas. Con eso a la vista, quedan las conclusiones.

### Diapositiva 23. Conclusiones generales (1:04, acumulado 26:35)

> En pantalla: Conclusiones generales | CONCLUSIONES | 1 | Factibilidad técnica no es mejora predictiva / Se implementó una arquitectura trazable, pero ni el ensamble ni la retroalimentación mostraron una mejora uniforme | 2 | La distribución temporal de los datos importa / Melchor Romero: selección reciente más favorable que una distribuida de igual tamaño | 3 | Anticipación retrospectiva, con más falsas alertas / Pergamino: más detección que la persistencia, y las salidas altas no son un riesgo validado | Conclusiones acotadas 

Tres ideas resumen el trabajo.

Primera: la factibilidad técnica no es mejora predictiva. Se implementó una arquitectura modular y trazable, pero no se demostró una mejora atribuible a la combinación de componentes, y la eficacia agronómica quedó fuera de lo evaluado.

Segunda: con datos limitados, importa no solo cuántos hay sino cómo se distribuyen en el tiempo. Es un indicio que merece investigarse, no una regla general.

Tercera: la anticipación debe leerse junto con los errores. En Pergamino hubo más detección que con la persistencia, a costa de más falsas alertas, y las salidas altas no son porcentajes de riesgo validados.

Estas conclusiones valen para los datos y los períodos estudiados. No son un fracaso: la propuesta se sometió a una evaluación experimental que delimitó con evidencia dónde la hipótesis no se sostiene y qué habría que cambiar para volver a ponerla a prueba. Y de ahí sale el camino a seguir.

### Diapositiva 24. Trabajo futuro (0:53, acumulado 27:28)

> En pantalla: Trabajo futuro | CONCLUSIONES | Punto de partida de una línea de investigación que continúa | Para volver a contrastar la hipótesis | Campaña independiente con protocolo previo | Referencias agronómicas y especialistas | Disponibilidad real y errores de medición | Participantes ajenos al desarrollo | Calibración y umbrales con datos separados | Prueba prospectiva

El trabajo es el punto de partida de una línea de investigación sobre arquitecturas de inteligencia artificial que se adapten a escenarios con información limitada, cambiante y con participación humana.

Para volver a contrastar la hipótesis con rigor, la diapositiva propone seis pasos: una campaña independiente con protocolo definido antes de ver los resultados, referencias agronómicas y especialistas, y medir la disponibilidad real de los datos y sus errores.

El cuarto paso es el que más interesa: participantes ajenos al desarrollo. Lleva a la calidad de la retroalimentación humana y a definir con qué criterios se acepta, se rechaza o se revierte una actualización del modelo.

Los dos últimos son calibrar y fijar umbrales con datos separados, y una prueba prospectiva. Con esto se cierra el recorrido.

### Diapositiva 25. Cierre (0:32, acumulado 28:00)

> En pantalla: «¡Muchas gracias!», autor y logo de FIUBA

Para terminar, quiero agradecer nuevamente a Camilo por el acompañamiento durante todo este proceso, a los integrantes del jurado por su tiempo y a todos los que me acompañaron en esta etapa de formación.

Fue una experiencia de mucho aprendizaje y el punto de partida de una línea de investigación que espero seguir profundizando. Incluso cuando la evidencia no confirma lo esperado, deja un camino más claro.

Muchas gracias. Quedo a disposición para las consultas.
