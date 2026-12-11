# Guion de defensa v31 (concordado con lo que muestra cada diapositiva)

**3.563 palabras habladas.** Exposición: 25:00 sin el video. Con el video (4:00): 29:00 en total. Ritmo de unas 143 palabras por minuto.

Cómo usarlo: no hace falta memorizarlo palabra por palabra. Importan la idea de cada párrafo, los números y el orden. Los textos entre corchetes son indicaciones y no se leen. En cada diapositiva figura, en cursiva, lo que se ve en pantalla, para chequear que lo que se dice coincide con lo que se muestra.

**Nota:** no pude abrir las imágenes de las diapositivas, solo su texto y sus descripciones. Por eso, de los gráficos de las diapositivas 17 a 20 y del esquema de la 10 conviene mirar la pantalla una vez antes de exponer.

## Mapa de tiempos

| Diap. | Título | Tiempo | Acumulado hablado | Acumulado con video |
|---|---|---|---|---|
| 1 | Portada | 0:37 | 0:37 | 0:37 |
| 2 | Contexto y motivación | 1:12 | 1:49 | 1:49 |
| 3 | Estado del arte | 0:48 | 2:37 | 2:37 |
| 4 | Síntesis y vacancia identificada | 0:45 | 3:22 | 3:22 |
| 5 | Objetivos y alcance del trabajo | 0:49 | 4:11 | 4:11 |
| 6 | Enfoque metodológico | 1:17 | 5:28 | 5:28 |
| 7 | Formulación del problema y fuentes de datos | 1:06 | 6:34 | 6:34 |
| 8 | Preparación y mecanismos de robustez | 0:57 | 7:31 | 7:31 |
| 9 | Diseño experimental y estrategia de modelado | 1:20 | 8:51 | 8:51 |
| 10 | Arquitectura de la solución | 0:56 | 9:47 | 9:47 |
| 11 | Registro de modelos y conservación de la información | 0:50 | 10:37 | 10:37 |
| 12 | Consulta del estado y tratamiento de incidencias | 0:43 | 11:20 | 11:20 |
| 13 | Reproducción histórica y disponibilidad temporal | 0:47 | 12:07 | 12:07 |
| 14 | Persistencia y trazabilidad del feedback | 0:45 | 12:52 | 12:52 |
| 15 | Integración del ensamble predictivo | 0:58 | 13:50 | 13:50 |
| 16 | Estrategia de evaluación | 0:50 | 14:40 | 14:40 |
| 17 | Evaluación de los mecanismos de robustez en Melchor Romero | 1:08 | 15:48 | 15:48 |
| 18 | Evaluación temporal en Pergamino | 1:55 | 17:43 | 17:43 |
| 19 | Evaluación del ensamble y del horizonte de anticipación | 1:18 | 19:01 | 19:01 |
| 20 | Evaluación de la retroalimentación y la recalibración | 1:28 | 20:29 | 20:29 |
| 21 | Alcance de la evidencia respecto de la hipótesis | 1:28 | 21:57 | 21:57 |
| 22 | Recorridos de demostración (video) | 0:30 | 22:27 | 26:27 |
| 23 | Conclusiones generales | 1:12 | 23:39 | 27:39 |
| 24 | Trabajo futuro | 0:49 | 24:28 | 28:28 |
| 25 | Cierre | 0:32 | 25:00 | 29:00 |

**Puntos de control (con cronómetro):** la diapositiva 5 termina a los 4:11, la 9 a los 8:51, la 15 a los 13:50, la 17 a los 15:48, la 21 a los 21:57 y la 22, antes del video, a los 22:27.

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

### Diapositiva 1. Portada

*0:37. Acumulado 0:37*

> En pantalla: Arquitectura de inteligencia artificial para detección temprana de estrés hídrico en cultivos hortícolas bajo escenarios de escasez y variabilidad de datos | Esp. Lic. Gustavo Julián Rivas / Maestría en Inteligencia Artificial | Director: Dr. Lic. Camilo Enrique Argoty Pulido (FIUBA) / Jurados: / Dr. Lic. Esteban Mocskos (UBA) / Mg. Ing. Abelardo Pallich (UTN-FRBA) / Mg. Ing. Augusto Collado (UTN-FRBA) | Ciudad de Bu

Buenas tardes. Antes de comenzar, quiero agradecer a los integrantes del jurado por su tiempo, a Camilo, mi director, por el acompañamiento durante todo el desarrollo del trabajo, y a quienes están presentes hoy.

El trabajo se titula «Arquitectura de inteligencia artificial para detección temprana de estrés hídrico en cultivos hortícolas bajo escenarios de escasez y variabilidad de datos». Gira en torno a una pregunta: qué ocurre con una alerta temprana cuando los datos son escasos o imperfectos. El recorrido arranca con el problema que la motivó.

### Diapositiva 2. Contexto y motivación

*1:12. Acumulado 1:49*

> En pantalla: Contexto y motivación | INTRODUCCIÓN GENERAL | Serie ideal | Serie real | Agua insuficiente para la planta | Riego por observación y experiencia | Faltantes, ruido, anomalías y pocos históricos | Disponer de mediciones no implica contar con información adecuada

Cuando una planta sufre por falta de agua, el daño puede empezar antes de que se note. El trabajo nace de una temática abordada en la cursada de Agricultura Digital, que despertó el interés por profundizar en ella. Una de sus problemáticas fue la gestión del riego: cuando el agua es insuficiente, se afectan el crecimiento, el rendimiento y la calidad del cultivo.

En muchos casos, la decisión de regar se apoya en la experiencia y en la observación directa. El problema es el momento, porque cuando los síntomas se ven, el cultivo ya puede haber empezado a sufrir. De ahí surge una primera pregunta: ¿es posible anticipar esas condiciones con inteligencia artificial?

Y aparece una segunda, menos evidente: ¿qué ocurre cuando los datos no son los ideales? La diapositiva contrasta dos series. Una ideal, continua y completa. Otra real, con faltantes, ruido, anomalías o pocos históricos. Disponer de mediciones no equivale a contar con información adecuada.

Sobre ese segundo escenario, el de los datos imperfectos, se puso el foco del trabajo.

### Diapositiva 3. Estado del arte

*0:48. Acumulado 2:37*

> En pantalla: Estado del arte | INTRODUCCIÓN GENERAL | Modelado predictivo | Detección de anomalías | Datos sintéticos | Retroalimentación humana | Ninguna familia de algoritmos es una solución general | En el corpus relevado, ningún antecedente integró los cuatro componentes

Para abordar ese problema, la revisión de antecedentes ordenó cuatro componentes. El modelado predictivo anticipa condiciones futuras a partir de información histórica. La detección de anomalías identifica observaciones atípicas. Los datos sintéticos buscan compensar la disponibilidad limitada de información. Y la retroalimentación humana incorpora el conocimiento de un operador para revisar las predicciones.

Los antecedentes coinciden en algo: ninguna familia de algoritmos es una solución general. La técnica adecuada depende de la cantidad de observaciones, de la estructura temporal, de la calidad de las etiquetas y de lo que se desea predecir. Y una mayor complejidad no garantiza mejores resultados.

Cada componente tiene antecedentes propios. La pregunta es qué ocurre cuando se los considera juntos.

### Diapositiva 4. Síntesis y vacancia identificada

*0:45. Acumulado 3:22*

> En pantalla: Síntesis y vacancia identificada | INTRODUCCIÓN GENERAL | Modelado predictivo | Datos sintéticos | Detección de anomalías | Retroalimentación humana | No se identificó un enfoque que integrara los cuatro componentes | Estudiados por separado o en combinaciones parciales | Hipótesis: la combinación de los cuatro componentes puede mejorar la detección temprana frente a configuraciones de referencia, particularmente baj

En el corpus analizado, esos cuatro componentes se habían estudiado por separado o en combinaciones parciales, y no se identificó un enfoque que los integrara para abordar este problema. Ahí está la vacancia.

De ella surge la hipótesis que figura en la parte inferior: la combinación de los cuatro componentes puede mejorar la detección temprana frente a configuraciones de referencia, particularmente bajo escasez, ruido y variabilidad de datos.

Pero integrar técnicas no garantiza, por sí solo, un mejor resultado. Por eso el trabajo se orientó a una pregunta más fina: qué aporta cada componente y qué ocurre al combinarlos. Esa pregunta queda abierta hasta presentar los resultados.

### Diapositiva 5. Objetivos y alcance del trabajo

*0:49. Acumulado 4:11*

> En pantalla: Objetivos y alcance del trabajo | INTRODUCCIÓN GENERAL | General | Específicos | Fuera del alcance | Objetivo general | Arquitectura de IA para anticipar baja humedad del suelo, como apoyo a la decisión | Objetivos específicos | Preparar series temporales / Estimar la probabilidad de baja humedad a 3 días / Comparar sintéticos y anomalías ante escasez y ruido / Integrar alertas, revisión y trazabilidad | Fuera del al

Con esa hipótesis como punto de partida, el objetivo general fue diseñar, implementar y evaluar una arquitectura de inteligencia artificial que permita anticipar condiciones de baja humedad del suelo, como apoyo a la decisión.

Los objetivos específicos fueron cuatro: preparar las series temporales, estimar la probabilidad de baja humedad a 3 días, comparar el efecto de los datos sintéticos y de las anomalías ante escasez y ruido, e integrar las alertas con la revisión humana y la trazabilidad.

También importa lo que el trabajo no pretende. Quedan fuera del alcance los sensores físicos, el control automático del riego y la validación agronómica en campo. El sistema aporta información para una decisión. No reemplaza a quien debe tomarla.

### Diapositiva 6. Enfoque metodológico

*1:17. Acumulado 5:28*

> En pantalla: Enfoque metodológico | INTRODUCCIÓN ESPECÍFICA | Fuentes y sensores / insumos | Mecanismos de IA / contribución central | Alerta trazable / apoyo a la decisión | Investigación aplicada cuantitativa | CRISP-DM adaptado | Estrategia incremental y modular | Unidad de evidencia: ejecución reconstruible | Línea base científica y técnica | Funcionamiento y desempeño por separado

¿Cómo se organizó la investigación? Se trata de una investigación aplicada y cuantitativa, con una adaptación de CRISP-DM y una estrategia incremental y modular. La elección responde a la incertidumbre inicial sobre los datos y los resultados posibles. Además, la modularidad permite activar o desactivar componentes, de modo que las diferencias puedan atribuirse a mecanismos concretos. En el esquema, las fuentes y los sensores son insumos, los mecanismos de inteligencia artificial son la contribución central y las alertas trazables son el apoyo a la decisión.

La parte inferior del esquema dice que la unidad de evidencia es una ejecución reconstruible, con una línea base científica y otra técnica. Y hay una distinción que atraviesa toda la exposición, la que la diapositiva resume como funcionamiento y desempeño por separado. La factibilidad técnica consiste en lograr que los componentes se integren y funcionen. El desempeño predictivo, en demostrar que esa integración mejora las predicciones. La eficacia agronómica, en determinar si esas predicciones reducen el consumo de agua o mejoran el rendimiento.

El trabajo evalúa las dos primeras. La tercera queda fuera de su alcance.

### Diapositiva 7. Formulación del problema y fuentes de datos

*1:06. Acumulado 6:34*

> En pantalla: Formulación del problema y fuentes de datos | INTRODUCCIÓN ESPECÍFICA | t | t + 1 | t + 2 | t + 3 | Información hasta t | Posterior a t: no se usa | Predicción en t / probabilidad para t + 3 | Observación en t + 3 / humedad < percentil 20 del entrenamiento | Melchor Romero / ESA CCI y NASA POWER | Pergamino / ERA5-Land y NASA POWER | Sin sensores / satélite y reanálisis

Para evaluar con precisión, el problema se formuló como una clasificación binaria sobre series temporales, como muestra la línea de tiempo. En un día t, solo se dispone de información hasta t, y lo posterior no se utiliza. Con esa información se emite la predicción, que estima la probabilidad de que, en t más 3, la humedad del suelo esté por debajo del percentil 20 calculado con los datos de entrenamiento.

Ese percentil es una definición operativa y reproducible de baja humedad, no un diagnóstico agronómico de estrés hídrico. Tampoco debe confundirse con el umbral de decisión de 0,5, que convierte la probabilidad en una alerta.

Los datos corresponden a dos localizaciones de la provincia de Buenos Aires. En Melchor Romero, la humedad proviene de ESA CCI y, en Pergamino, de ERA5-Land, ambas con variables meteorológicas de NASA POWER. Son estimaciones satelitales y de reanálisis, sin sensores propios, y esa limitación acompaña la lectura de los resultados.

### Diapositiva 8. Preparación y mecanismos de robustez

*0:57. Acumulado 7:31*

> En pantalla: Preparación y mecanismos de robustez | INTRODUCCIÓN ESPECÍFICA | Ingesta de datos | ESA CCI: humedad del suelo / NASA POWER: variables meteorológicas | Preparación temporal | Grilla diaria por localización / Retardos de 1, 2 y 3 días / Medias móviles causales de 3 y 7 días | Robustez | Isolation Forest: anomalías sin etiquetas / Sintéticos: solo del entrenamiento | Imputación causal: solo entradas, hacia adelante | P

Antes de modelar, la prioridad fue evitar la fuga de información: que el modelo acceda, sin querer, a datos del futuro. El esquema recorre tres bloques: ingesta, preparación temporal y robustez.

Las observaciones se organizaron en una grilla diaria por localización, con variables derivadas: retardos de 1, 2 y 3 días, y medias móviles de 3 y 7 días calculadas solo con datos pasados. La imputación es causal: solo se completan las entradas, hacia adelante, con la última observación válida, y la variable objetivo nunca se imputa.

Para la robustez se incorporaron dos mecanismos. Isolation Forest detecta anomalías sin necesidad de etiquetas, y los datos sintéticos se generan solo a partir del entrenamiento. Una observación anómala no se considera automáticamente un error.

Y el percentil y los parámetros de preparación se calculan exclusivamente con el entrenamiento.

### Diapositiva 9. Diseño experimental y estrategia de modelado

*1:20. Acumulado 8:51*

> En pantalla: Diseño experimental y estrategia de modelado | INTRODUCCIÓN ESPECÍFICA | Motor / modelos | Decisión / umbral de 0,5 | Juez / métrica | Regresión logística | Random Forest (predictor común) | Hist Gradient Boosting | Ensamble Soft Voting | 0 | 0,5 | 1 | sin alerta | alerta | De probabilidad a clase | MCC | Coeficiente de correlación de Matthews | Complementan: precisión, exhaustividad, F1, ROC y AP | Referencia: persi

El diseño se resume en tres elementos: un motor, una decisión y un juez. El motor son los modelos.

Se eligieron tres modelos que representan estrategias de aprendizaje distintas. La regresión logística es una referencia lineal e interpretable. Random Forest combina muchos árboles y puede representar relaciones no lineales. Hist Gradient Boosting aprende en forma secuencial con árboles. Sobre ellos se construyó además un ensamble por Soft Voting. En Melchor Romero, Random Forest fue el predictor común a todas las configuraciones, para que las diferencias se atribuyan a los mecanismos de robustez y no al algoritmo.

La decisión es el umbral de 0,5: por debajo no hay alerta y por encima sí. El juez es la métrica. La principal es el coeficiente de correlación de Matthews, el MCC, porque considera los cuatro componentes de la matriz de confusión, y se complementa con precisión, exhaustividad, F1, ROC y AP.

La referencia es la persistencia, que supone que la condición actual se mantiene. Es simple, pero sirve para saber si la complejidad adicional aporta capacidad predictiva. Las configuraciones evaluadas figuran al pie: base, sintéticos, anomalías, ambos, escasez distribuida o reciente, y ruido.

### Diapositiva 10. Arquitectura de la solución

*0:56. Acumulado 9:47*

> En pantalla: sin texto legible en la diapositiva (solo título y etiqueta de sección)

Sobre esa base se diseñó la arquitectura, que se entiende mejor siguiendo el recorrido de la información. Las fuentes aportan las observaciones de humedad y las variables meteorológicas. Esa información se prepara, pasa por los controles de calidad, se transforma en las entradas de los modelos y termina en las alertas que se presentan al operador.

Tecnológicamente son tres partes: una interfaz web con React y TypeScript, un servicio de aplicación con FastAPI que reúne ingesta, calidad, predicción y retroalimentación humana, y una capa de almacenamiento y trazabilidad con MLflow, PostgreSQL y MinIO. Todo se integra con Docker Compose, en un entorno local reproducible pensado para evaluación y demostración.

El criterio fue mantener los componentes desacoplados, para cambiar un predictor o sumar un mecanismo sin reconstruir el resto. Más adelante se los verá funcionando.

### Diapositiva 11. Registro de modelos y conservación de la información

*0:50. Acumulado 10:37*

> En pantalla: Registro de modelos y conservación de la información | DISEÑO E IMPLEMENTACIÓN | MLflow / registro de versiones | PostgreSQL / información descriptiva | MinIO / archivos de los modelos | Parquet / series de observaciones | Modelo V1 / base | Modelo V2 / actualización | Revisiones humanas aplicadas | Alertas emitidas / permanecen ligadas a V1 | Datos de la recalibración / huella del contenido registrada | El linaje do

La trazabilidad es un aspecto central. Cuando los modelos pueden actualizarse, no alcanza con conocer la última versión: hay que saber qué versión produjo cada predicción. MLflow registra los modelos y sus versiones, PostgreSQL conserva la información descriptiva, MinIO almacena los archivos de los modelos y las series se guardan en Parquet.

Un ejemplo, como lo muestra el esquema. Si una alerta fue emitida por el modelo V1 y luego una recalibración dio origen a V2, esa alerta sigue ligada a V1, y los datos de la recalibración se identifican con una huella de su contenido. Así se puede reconstruir cada actualización.

Pero reconstruir una actualización no demuestra que el modelo haya mejorado. Eso exige una evaluación independiente.

### Diapositiva 12. Consulta del estado y tratamiento de incidencias

*0:43. Acumulado 11:20*

> En pantalla: Consulta del estado y tratamiento de incidencias | DISEÑO E IMPLEMENTACIÓN | Solicitud de pronóstico | ¿Historial suficiente? | ¿Contrato de uso compatible? | Inferencia con el predictor activo | Alerta trazable: probabilidad, fecha y modelo | No se emite alerta: error con la causa | Se bloquea la inferencia | No | No | Sí | Sí | Una alerta negativa es una clasificación del modelo. Un error de procesamiento no signif

¿Qué ocurre cuando no se dan las condiciones para predecir? Ante una solicitud de pronóstico, el flujo de la diapositiva plantea dos preguntas: si hay historial suficiente y si el contrato de uso del predictor es compatible. Si ambas respuestas son afirmativas, se ejecuta la inferencia y se emite una alerta trazable, con su probabilidad, su fecha y el modelo. Si alguna es negativa, se bloquea la inferencia y se informa la causa.

La distinción es importante. Una alerta negativa es una clasificación del modelo. Un error de procesamiento no significa ausencia de riesgo. Así se evita confundir un silencio con una tranquilidad.

### Diapositiva 13. Reproducción histórica y disponibilidad temporal

*0:47. Acumulado 12:07*

> En pantalla: Reproducción histórica y disponibilidad temporal | DISEÑO E IMPLEMENTACIÓN | Reloj simulado | Antes del origen / No disponible | Desde el origen / Clase predicha | Fecha objetivo / Se revela lo observado, si existe | La predicción archivada permanece fija: no se reentrena ni se vuelve a ejecutar el modelo | Procedencia de cada fecha | Medida | Imputada | Sin dato en la fuente | No determinado

¿Cómo mostrar el comportamiento de la arquitectura sin sensores transmitiendo en tiempo real? Con una reproducción histórica que usa un reloj simulado. Antes del origen, es decir, de la fecha de emisión, la predicción no está disponible. Desde el origen, se muestra la clase predicha. Y recién cuando el reloj llega a la fecha objetivo se revela lo observado, si existe. Así se reproduce algo propio del problema: al predecir, todavía no se conoce el resultado.

Avanzar el reloj no reentrena ni vuelve a ejecutar el modelo, porque la predicción archivada permanece fija. Además, se conserva la procedencia de cada dato: medido, imputado, sin dato en la fuente o no determinado.

### Diapositiva 14. Persistencia y trazabilidad del feedback

*0:45. Acumulado 12:52*

> En pantalla: Persistencia y trazabilidad del feedback | DISEÑO E IMPLEMENTACIÓN | Reproducción histórica (demostrativa) | Predicción archivada / fecha de emisión y fecha objetivo | Observación disponible / registrada, no imputada, con procedencia | Revisión separada / vinculada con la predicción, sin modificar modelos | Aplicación base (recalibración) | Alerta rechazada / con etiqueta corregida | Recalibración explícita / ajusta 

La retroalimentación humana se implementó en dos circuitos que conviene no mezclar.

El primero es la reproducción histórica, de carácter demostrativo. Cuando la observación está disponible, el operador revisa la predicción archivada y registra su evaluación, que queda vinculada a la predicción sin modificar ningún modelo. Estas revisiones no alimentan la recalibración.

El segundo es la aplicación base, donde sí ocurre la recalibración: cuando una alerta rechazada tiene una etiqueta corregida, una operación explícita ajusta una copia del modelo y registra una nueva versión.

No se implementó aprendizaje autónomo, porque no puede asumirse que toda corrección humana sea correcta. Esa decisión de diseño cobra relevancia en la evaluación.

### Diapositiva 15. Integración del ensamble predictivo

*0:58. Acumulado 13:50*

> En pantalla: Integración del ensamble predictivo | DISEÑO E IMPLEMENTACIÓN | Regresión logística | Calibrador | Random Forest | Calibrador | Hist Gradient Boosting | Calibrador | Promedio / pesos de un tercio | Alerta / promedio ≥ 0,5 | Dos votos positivos no implican alerta: importa la magnitud | Componente faltante: horizonte no disponible | Pergamino: 9 modelos y 9 calibradores

El último componente es el ensamble de los tres modelos. Cada uno produce una probabilidad que pasa por su propio calibrador, y las tres se promedian con un peso de un tercio cada una. Si el promedio es mayor o igual que 0,5, se emite la alerta, y si falta algún componente, ese horizonte se informa como no disponible.

Se eligió Soft Voting y no votación por mayoría para conservar la magnitud de las probabilidades. Un caso lo ilustra: con salidas de 0,51, 0,51 y 0,01, dos modelos votan positivo, pero el promedio es 0,34 y no se emite alerta. Para Pergamino se prepararon 9 modelos y 9 calibradores, por las tres familias de algoritmos y los horizontes de 1, 2 y 3 días.

Con esto, la integración técnica queda resuelta. Falta saber si aporta capacidad predictiva.

### Diapositiva 16. Estrategia de evaluación

*0:50. Acumulado 14:40*

> En pantalla: Estrategia de evaluación | ENSAYOS Y RESULTADOS | 1 | Melchor Romero | Sintéticos, anomalías, escasez y ruido | 2 | Pergamino | Períodos temporalmente posteriores | 3 | Ensamble | Combinar modelos y ampliar el horizonte de uno a tres días | 4 | Retroalimentación | Efecto de las correcciones y conservación trazable | Positivo: humedad < percentil 20 del entrenamiento | Métrica principal: MCC | Referencia: persistencia

Hasta aquí se describió lo construido. Desde esta diapositiva empieza la evaluación, organizada en cuatro estudios, cada uno con su pregunta. En Melchor Romero, qué efecto tienen los datos sintéticos, las anomalías, la escasez y el ruido. En Pergamino, cómo se comportan los modelos en períodos posteriores a los de entrenamiento. Tercero, si combinar modelos y ampliar el horizonte de 1 a 3 días ayuda. Y cuarto, qué efecto tienen las correcciones humanas.

En todos, positivo significa humedad por debajo del percentil 20 del entrenamiento, la métrica principal es el MCC y la referencia es la persistencia. Y se distingue entre evidencia, lo que los datos sostienen, e indicio, lo que sugiere seguir investigando pero no alcanza para afirmar.

### Diapositiva 17. Evaluación de los mecanismos de robustez en Melchor Romero

*1:08. Acumulado 15:48*

> En pantalla: Evaluación de los mecanismos de robustez en Melchor Romero | ENSAYOS Y RESULTADOS | MCC en seis de las ocho configuraciones (media de 5 semillas) | Sintéticos y anomalías: sin mejoras uniformes | MCC 0,142 frente a −0,038

El primer estudio parte de una pregunta concreta: ¿los datos sintéticos y las anomalías mejoran las predicciones cuando hay escasez? Se compararon 8 configuraciones con 5 semillas sobre 67 casos comunes de 2024, y el gráfico muestra el MCC medio de 6 de ellas.

No hubo mejoras uniformes. La configuración base quedó cerca de cero, apenas por debajo. Con sintéticos y con anomalías por separado, los valores fueron algo superiores. Al combinarlos, el resultado fue más bajo que el de la base.

Un resultado llamó la atención. Con selecciones de igual tamaño pero distribuidas distinto en el tiempo, la escasez reciente alcanzó un MCC de 0,14, y la distribuida, de aproximadamente menos 0,04. Es un indicio, no una conclusión: corresponde a una sola localidad y un solo año, sin intervalo de incertidumbre, y con cerca de una cuarta parte de los días sin observación original. Aun así, sugiere algo que merece atención: importa no solo cuántos datos hay, sino cuándo ocurrieron.

### Diapositiva 18. Evaluación temporal en Pergamino

*1:55. Acumulado 17:43*

> En pantalla: Evaluación temporal en Pergamino | ENSAYOS Y RESULTADOS | Ajuste hasta 2022 | Evaluación 2023 | Ajuste hasta 2023 | Evaluación 2024–2025 | A 3 días, 2024–2025, 728 casos: regresión logística frente a persistencia | MCC 0,66 frente a 0,57 / Intervalo sin cero en 2024–2025 y con cero en 2023 | Más detección, más falsas alertas / no se asignó costo a cada error. Resultado retrospectivo y exploratorio

El segundo estudio, en Pergamino, evaluó cómo se comportan los modelos en períodos que no vieron. Se hicieron dos cortes: con datos hasta 2022 se evaluó 2023, y con datos hasta 2023 se evaluaron 2024 y 2025. En el desarrollo, ninguna de las tres familias mostró una superioridad estable. Con el margen práctico de 0,05 definido de antemano, se aplicó el criterio previsto de elegir la más simple, la regresión logística, y se la comparó con la persistencia.

Antes de los números, una aclaración sobre los intervalos. Son intervalos del 95 % para la diferencia de MCC respecto de la persistencia, calculados por remuestreo de bloques de 30 días. Si incluyen el cero, con estos datos no puede establecerse una diferencia concluyente, y eso no equivale a afirmar que la diferencia no exista. Si no lo incluyen, hay evidencia favorable en esa serie y en ese período, aunque eso no implica utilidad práctica.

Los resultados. En 2024 y 2025, a 3 días, sobre 728 casos, el MCC fue de 0,66 frente a 0,57 de la persistencia. La diferencia, de unos 0,09, tiene un intervalo de aproximadamente 0,02 a 0,18, que no incluye el cero. En 2023 la diferencia fue similar, pero su intervalo, de aproximadamente menos 0,01 a 0,21, sí lo incluye: ese resultado no es concluyente.

Y hay una contrapartida. El modelo detectó 114 de los 128 casos positivos, frente a 83 de la persistencia, pero con 75 falsas alertas en lugar de 45. No se asignó costo a cada tipo de error, de modo que esta mejora no se traslada al riego. Es un análisis retrospectivo y exploratorio.

### Diapositiva 19. Evaluación del ensamble y del horizonte de anticipación

*1:18. Acumulado 19:01*

> En pantalla: Evaluación del ensamble y del horizonte de anticipación | ENSAYOS Y RESULTADOS | MCC según horizonte (Pergamino 2023) | A tres días: omisiones y falsas alertas | El ensamble no alcanzó el mayor MCC, y sus intervalos frente a la persistencia incluyen el cero | A 3 días, 31 salidas del ensamble entre 0,9 y 1,0: media 0,915 y proporción observada 0,645

El tercer estudio evaluó el ensamble y el horizonte de anticipación, en Pergamino sobre 2023. La expectativa era que combinar modelos aportara robustez. No apareció una superioridad sistemática: el ensamble no alcanzó el mayor MCC en ningún horizonte, y los intervalos de su diferencia con la persistencia incluyen el cero en los tres, es decir, no permiten establecer una diferencia concluyente.

Lo que sí aparece es un intercambio entre detección y falsas alertas. A 3 días, el ensamble omitió 7 casos positivos frente a 31 de la persistencia, pero emitió 52 falsas alertas frente a 28.

Queda un punto delicado: cómo leer las salidas del modelo. Si las probabilidades estuvieran bien calibradas, a salidas cercanas a 0,9 les corresponderían aciertos en nueve de cada diez casos. Pero en las 31 predicciones con salidas entre 0,9 y 1, la media fue de 0,915 y la proporción de casos positivos observados fue de 0,645. Las salidas altas sobreestimaron la frecuencia observada, y por eso no se interpretan como porcentajes de riesgo validados.

Por último, 2023 ya había intervenido en análisis previos, de modo que este estudio es exploratorio.

### Diapositiva 20. Evaluación de la retroalimentación y la recalibración

*1:28. Acumulado 20:29*

> En pantalla: Evaluación de la retroalimentación y la recalibración | ENSAYOS Y RESULTADOS | Pergamino 2022, 362 casos. Diferencia de MCC por semilla, con correcciones menos sin ellas | Tres diferencias positivas y dos negativas: sin mejora uniforme | 20 de 20 / registros aceptados por el único operador | 0 de 4 / etiquetas invertidas identificadas

El cuarto estudio evaluó si usar correcciones humanas para reajustar el modelo lo mejora. Se compararon tres condiciones: sin información adicional, reajustado con datos nuevos pero sin correcciones, y reajustado con esos mismos datos más las correcciones, con un 10 % de etiquetas alteradas de forma controlada. Se evaluaron 362 casos de Pergamino de 2022, con 5 semillas. El gráfico muestra, para cada semilla, la diferencia de MCC entre reajustar con correcciones y hacerlo sin ellas: tres positivas y dos negativas, todas pequeñas. No hubo una mejora uniforme.

También se hizo una prueba con una persona. Un operador revisó 20 registros. Aceptó los 20 y no identificó ninguna de las 4 etiquetas invertidas deliberadamente: son las dos cifras que se ven en la diapositiva, 20 de 20 y 0 de 4. Debe leerse con cautela: el operador estaba vinculado con el desarrollo y tenía a la vista la observación posterior y el umbral. Es una advertencia sobre el diseño de la prueba, no una conclusión sobre las personas.

Aun así, deja una reflexión. Incorporar a una persona no garantiza que su información sea correcta. La corrección humana es una fuente más de información y, como cualquier otra, puede contener errores. Su calidad es una línea que merece investigarse.

### Diapositiva 21. Alcance de la evidencia respecto de la hipótesis

*1:28. Acumulado 21:57*

> En pantalla: Alcance de la evidencia respecto de la hipótesis | ENSAYOS Y RESULTADOS | Se logró / Arquitectura implementada: factibilidad técnica / Retroalimentación registrada de forma trazable | Resultados mixtos o condicionados / Sintéticos y anomalías sin mejoras uniformes, y combinados quedan por debajo de la base / Ensamble: sin superioridad sistemática / Pergamino: más detección, más falsas alertas | Hipótesis no respaldad

Con los cuatro estudios presentados, se retoma la pregunta del comienzo: ¿integrar estos componentes mejora la detección temprana bajo escasez, ruido y variabilidad de datos? La evidencia no respaldó la hipótesis en su formulación general.

La diapositiva ordena lo hallado en tres columnas. En la primera, lo que se logró: implementar una arquitectura con factibilidad técnica y registrar la retroalimentación de forma trazable. En la segunda, resultados mixtos o condicionados. Los datos sintéticos y las anomalías no mostraron mejoras uniformes y, combinados, quedaron por debajo de la base. El ensamble no tuvo una superioridad sistemática. En Pergamino, hubo más detección, pero también más falsas alertas. Y en la tercera, la hipótesis no quedó respaldada en su formulación general, también porque las correcciones no mostraron una mejora uniforme.

Esto no significa que la hipótesis sea falsa en todo contexto. Significa que los datos y los períodos estudiados no la sostienen.

Y esa lectura tiene sus límites, que corresponde decir con claridad: fuentes satelitales y de reanálisis en lugar de sensores propios, un umbral relativo que no es un diagnóstico, cerca de una cuarta parte de los días de Melchor Romero con entradas completadas, correcciones simuladas con un solo operador, y ausencia de medición del ahorro de agua o del rendimiento.

### Diapositiva 22. Recorridos de demostración (video)

*0:30 hablado + 4:00 de video. Acumulado hablado 22:27, con video 26:27*

> En pantalla: video de demostración

Para ver cómo quedaron integrados los componentes, se presenta un video de 4 minutos. Recorre los casos históricos de Pergamino y de Melchor Romero, con el reloj simulado, la predicción que permanece fija y la revisión humana registrada por separado, y un laboratorio con sensores simulados.

[INICIAR EL VIDEO. No se habla durante la reproducción, 4:00.]

[AL TERMINAR EL VIDEO] Lo recorrido muestra una arquitectura funcional, que conserva la trazabilidad de las predicciones y de las intervenciones realizadas. Con eso a la vista, quedan las conclusiones.

### Diapositiva 23. Conclusiones generales

*1:12. Acumulado 23:39*

> En pantalla: Conclusiones generales | CONCLUSIONES | 1 | Factibilidad técnica no es mejora predictiva / Se implementó una arquitectura trazable, pero ni el ensamble ni la retroalimentación mostraron una mejora uniforme | 2 | La distribución temporal de los datos importa / Melchor Romero: selección reciente más favorable que una distribuida de igual tamaño | 3 | Anticipación retrospectiva, con más falsas alertas / Pergamino: más d

Tres ideas resumen el trabajo.

Primera: la factibilidad técnica no es mejora predictiva. Que una arquitectura funcione no es lo mismo que mejore la predicción. Se implementó una arquitectura modular y trazable, pero la evidencia no permitió demostrar una mejora atribuible a la combinación de componentes, y la eficacia agronómica quedó fuera de lo evaluado.

Segunda: cuando los datos son limitados, importa no solo cuántos hay sino cómo se distribuyen en el tiempo. Es un indicio que merece investigarse, no una regla general.

Tercera: la anticipación debe leerse junto con los errores de clasificación y con la interpretación de las salidas. En Pergamino, de forma retrospectiva, hubo más detección que con la persistencia a costa de más falsas alertas, y las salidas altas no son porcentajes de riesgo validados.

Estas conclusiones valen para los datos y los períodos estudiados. No son un fracaso: la propuesta se sometió a una evaluación experimental que delimitó con evidencia dónde la hipótesis no se sostiene y qué habría que cambiar para volver a ponerla a prueba.

### Diapositiva 24. Trabajo futuro

*0:49. Acumulado 24:28*

> En pantalla: Trabajo futuro | CONCLUSIONES | Punto de partida de una línea de investigación que continúa | Para volver a contrastar la hipótesis | Campaña independiente con protocolo previo | Referencias agronómicas y especialistas | Disponibilidad real y errores de medición | Participantes ajenos al desarrollo | Calibración y umbrales con datos separados | Prueba prospectiva

El trabajo es el punto de partida de una línea de investigación sobre arquitecturas de inteligencia artificial capaces de adaptarse a escenarios donde la información es limitada, cambia con el tiempo y requiere participación humana.

Para volver a contrastar la hipótesis con mayor rigor haría falta una campaña independiente, con un protocolo definido antes de ver los resultados, referencias agronómicas y especialistas del dominio. También, medir la disponibilidad real de los datos y sus errores, calibrar con datos separados y realizar una prueba prospectiva.

Un punto particularmente interesante es la calidad de la retroalimentación humana: estudiarla con participantes ajenos al desarrollo y definir con qué criterios se acepta, se rechaza o se revierte una actualización del modelo.

### Diapositiva 25. Cierre

*0:32. Acumulado 25:00*

> En pantalla: ¡Muchas gracias! | Esp. Lic. Gustavo Julián Rivas, Maestría en Inteligencia Artificial | 25

Para terminar, quiero agradecer nuevamente a Camilo por el acompañamiento durante todo este proceso, a los integrantes del jurado por su tiempo y a todos los que me acompañaron en esta etapa de formación.

Fue una experiencia de mucho aprendizaje y el punto de partida de una línea de investigación que espero seguir profundizando. Incluso cuando la evidencia no confirma lo esperado, deja un camino más claro.

Muchas gracias. Quedo a disposición para las consultas.
