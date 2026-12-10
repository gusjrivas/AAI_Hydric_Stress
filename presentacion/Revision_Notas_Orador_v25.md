# Revisión de las notas del orador contra las diapositivas (propuesta v25)

Las notas v24 se contrastaron diapositiva por diapositiva con el texto de la presentación y con la memoria. No se modificó ninguna diapositiva ni la presentación de Google: esto es una propuesta para revisar antes de cargarla.

## Hallazgos

| Diap. | Problema | Corrección propuesta |
|---|---|---|
| 1 | La nota adelanta «los cuatro mecanismos» y la respuesta central, pero la diapositiva solo muestra el título y todavía nadie sabe cuáles son. | Se quita el adelanto. Se anticipan los dos ejes del título y se pasa al problema. |
| 3 | La diapositiva muestra los cuatro componentes y dos frases (ninguna familia de algoritmos es solución general, ningún antecedente integró los cuatro). La nota no dice ninguna de las dos y habla de «líneas de investigación». | Se nombran los cuatro componentes en el orden de la diapositiva, se incorpora la frase de las familias (memoria, sección 1.2) y la del corpus relevado. |
| 4 | La respuesta central se adelantaba antes de mostrar los componentes. | Se adelanta aquí, con los cuatro componentes y la hipótesis ya en pantalla, con la fórmula de la memoria: la evidencia no respaldó la hipótesis en su formulación general. |
| 5 | La nota cierra con «los aportes son tres», que no figuran en la diapositiva y que la memoria no enumera como tres. | Se elimina. La nota sigue lo que se ve: objetivo general, objetivos específicos, fuera de alcance. |
| 6 | La diapositiva muestra tres bloques (insumos, contribución central, apoyo a la decisión) y «modular». La nota no los menciona. | Se describen los tres bloques de izquierda a derecha y la modularidad (memoria, sección 2.1). |
| 8 | Falta la imputación causal (solo entradas, hacia adelante) que sí figura en la diapositiva. | Se incorpora, y se ordena la nota como la diapositiva. |
| 9 | Falta Random Forest como predictor común y la lista de configuraciones del pie. | Se incorporan, con la razón (memoria, sección 2.4). |
| 10 | La diapositiva no tiene esquema, solo título (la arquitectura no se ve), pero la nota decía «que se ven de izquierda a derecha». | Se aclara que la arquitectura se describe de palabra y se anticipa brevemente lo que mostrará el video de demostración. |
| 12 | La frase de cierre de la diapositiva no se dice textualmente. | Se incorpora. |
| 14 | Falta el mensaje final de la diapositiva: las revisiones históricas no alimentan la recalibración. | Se incorpora. |
| 15 | El ejemplo del ensamble (0,6, 0,6 y 0,1) no está en la memoria. | Se reemplaza por el de la Tabla 3.5 de la memoria (0,51, 0,51 y 0,01, promedio 0,3433). |
| 17 | «Días completados» no coincide con la memoria ni con la diapositiva 21. Falta dar los valores que acompañan al gráfico. | Se unifica la redacción y se agregan los MCC de la base (−0,0135) y de la combinación (−0,0706), tomados de la Tabla 4.1. |
| 21 | La nota dice que el ensamble «no superó a las alternativas más simples», formulación que la memoria no usa. Falta la fila de Pergamino de la columna del medio. | Se usa «sin superioridad sistemática» y se agrega la fila de Pergamino. |
| 22 | «Paso a las conclusiones» rompe la voz impersonal. | «Se pasa a las conclusiones». |
| 23 | Repite el listado de «aportes» que no figura en la memoria. | Se usa la formulación de la memoria (sección 5.1). |
| Varias | Los horizontes se decían «tres días» sin dígitos, contra la convención dígito más letras. | Se corrigen en las diapositivas 5, 7, 15, 16, 18 y 19. |
| Varias | Se alternaban «cuatro mecanismos», «cuatro líneas» y «cuatro componentes». | Se usa «cuatro componentes» (como las diapositivas 3 y 4) y «mecanismos de robustez» solo para sintéticos y anomalías. |

Limitación de esta revisión: no se pudieron ver las imágenes de las diapositivas (el servidor de miniaturas no está permitido). Se contrastó con todo el texto, y la diapositiva 22 (video) no tiene texto propio, así que su nota se mantuvo salvo el ajuste de voz.

## Notas propuestas (v25)

**Tiempos:** 26 min hablados (sin el video, unas 3.700 palabras a 142 palabras por minuto) más 3 min de video narrado en vivo (diapositiva 22), 29 min en total. Las condiciones son al menos 25 min hablados sin el video y entre 27 y 30 min en total.

| Ritmo real al hablar | Hablado sin video | Total con video |
|---|---|---|
| 150 palabras por minuto | 24,7 min (queda corto) | 27,7 min |
| 145 palabras por minuto | 25,5 min | 28,5 min |
| 142 palabras por minuto (referencia) | 26,0 min | 29,0 min |
| 140 palabras por minuto | 26,4 min | 29,4 min |
| 135 palabras por minuto | 27,4 min | 30,4 min (se pasa) |

El texto cumple ambas condiciones si el ritmo real queda entre 137 y 148 palabras por minuto. Conviene cronometrar un ensayo completo para confirmar el ritmo propio. Las diapositivas marcadas con asterisco cambiaron respecto de v24.


### Diapositiva 1 *

[55 s. Énfasis alto]

Buenos días. Antes de comenzar, se agradece a los integrantes del jurado por su tiempo, al director, Camilo Argoty, por su acompañamiento durante el desarrollo de este trabajo y a todos los presentes.

El trabajo se titula «Arquitectura de inteligencia artificial para detección temprana de estrés hídrico en cultivos hortícolas bajo escenarios de escasez y variabilidad de datos». Se planteó como una propuesta individual de investigación, que surge de una temática que se comenzó a estudiar durante la cursada de Agricultura Digital y sobre la cual resultó de interés seguir profundizando.

El título ya señala los dos ejes de lo que sigue: detectar a tiempo el estrés hídrico y hacerlo cuando los datos son escasos y variables. Se comienza por el problema que le dio origen.

### Diapositiva 2 *

[1 min 25 s. Énfasis alto]

Durante la cursada de Agricultura Digital se conocieron distintas problemáticas del sector agropecuario en las que la inteligencia artificial podía aportar herramientas para la toma de decisiones. Una de ellas, de particular interés, fue la gestión del riego en cultivos hortícolas.

Cuando una planta no dispone del agua que necesita, atraviesa una condición conocida como estrés hídrico, que puede afectar su crecimiento, su rendimiento y la calidad de la producción. En muchos contextos productivos, las decisiones de riego todavía se apoyan en la observación y en la experiencia del productor. El problema es que, cuando los síntomas son visibles, la planta ya puede haber comenzado a sufrir sus efectos. De ahí surgió la primera pregunta: si era posible anticiparlos con inteligencia artificial.

Pero apareció un segundo problema, más interesante para la inteligencia artificial: ¿qué ocurre cuando no se dispone de la cantidad y la calidad de datos necesarias? En un escenario ideal, como el de la serie de la izquierda, los datos son continuos, completos y consistentes. En uno real, como el de la derecha, hay datos faltantes, ruido, anomalías o períodos históricos muy limitados. Dicho de otro modo, disponer de mediciones no implica contar con información adecuada. Ahí se puso el foco de la investigación.

### Diapositiva 3 *

[1 min 10 s. Énfasis bajo]

Con esa inquietud se revisó el estado del arte, que se organizó en cuatro componentes, los que muestra la diapositiva: el modelado predictivo, la detección de anomalías, los datos sintéticos y la retroalimentación humana. El modelado predictivo permite anticipar condiciones futuras a partir de información histórica. La detección de anomalías y los datos sintéticos son posibles respuestas a los problemas de calidad y de disponibilidad de los datos. Y la retroalimentación humana incorpora conocimiento adicional al proceso predictivo.

Los antecedentes muestran que la técnica adecuada depende del número de observaciones, de la estructura temporal, de la calidad de las etiquetas y de lo que se desea predecir. Por eso, ninguna familia de algoritmos es una solución general. Por ejemplo, DeepQC automatiza el control de calidad de series de humedad del suelo, y HILAD propone un ciclo entre persona y modelo para detectar anomalías, aunque su dominio no es la agricultura.

Y en el corpus relevado, no se identificó un antecedente que integrara los cuatro componentes.

### Diapositiva 4 *

[1 min. Énfasis alto]

Al analizar en conjunto los antecedentes, se observó que los cuatro componentes habían sido estudiados por separado o en combinaciones parciales. No se identificó un enfoque que los integrara para abordar conjuntamente el problema planteado. Esa es la vacancia.

De ahí surge la hipótesis, que figura en la parte inferior: la combinación de los cuatro componentes puede mejorar la detección temprana frente a configuraciones de referencia, particularmente bajo escasez, ruido y variabilidad de datos.

La pregunta que orientó el trabajo fue si integrar los cuatro componentes realmente aporta una mejora, y qué aporta cada uno por separado y combinado. Conviene adelantar desde ahora la respuesta central: la evidencia no respaldó la hipótesis en su formulación general. Y eso también es un resultado: lo que se puede aprender está en las razones, y en cómo se llegó a esa conclusión.

### Diapositiva 5 *

[45 s. Énfasis alto]

Sobre la base de esa hipótesis se definió el objetivo general: diseñar, implementar y evaluar una arquitectura de inteligencia artificial que permita anticipar condiciones de baja humedad del suelo, como apoyo a la toma de decisiones.

Los objetivos específicos fueron preparar las series temporales, estimar la probabilidad de baja humedad a 3 (tres) días, comparar los datos sintéticos y las anomalías ante escasez y ruido, e integrar las alertas, la revisión humana y la trazabilidad.

El alcance es un prototipo funcional evaluado con series públicas. Quedan fuera los sensores físicos, el control automático del riego y la validación agronómica en campo.

### Diapositiva 6 *

[1 min 10 s. Énfasis medio]

Definido el problema, se explica cómo se abordó. Se trató de una investigación aplicada, de carácter cuantitativo, organizada con una adaptación de CRISP-DM y una estrategia incremental y modular. La diapositiva lo resume de izquierda a derecha: las fuentes y los sensores son insumos, los mecanismos de inteligencia artificial son la contribución central, y la alerta trazable es el apoyo a la decisión. La modularidad permitió activar o desactivar componentes y atribuir las diferencias observadas a mecanismos concretos.

Hubo una decisión metodológica central: desde el comienzo se distinguieron dos cosas. Una es el funcionamiento, es decir, demostrar que los componentes se integran y funcionan. Otra, muy distinta, es el desempeño predictivo, es decir, demostrar que esa integración mejora los resultados.

Para sostener la segunda, la unidad de evidencia fue una ejecución reconstruible, y se mantuvieron dos líneas base: una científica, que preserva los resultados con los que se contrasta la hipótesis, y una técnica, que permitió evolucionar la infraestructura sin alterarlos.

### Diapositiva 7 *

[1 min 5 s. Énfasis medio]

El problema se formuló como una tarea de clasificación binaria sobre series temporales. En el esquema de la diapositiva, en un día determinado, denominado t, solo se cuenta con información hasta esa fecha, y lo posterior a t no se usa. Lo que se estima es la probabilidad de que, 3 (tres) días después, la humedad del suelo esté por debajo del percentil 20 (veinte) calculado con los datos de entrenamiento.

Este percentil no es un diagnóstico agronómico de estrés hídrico: es una definición operativa y reproducible de baja humedad del suelo. Y no debe confundirse con el umbral de 0,5 (cero coma cinco), que se usa después para convertir una probabilidad en alerta o no alerta.

Se trabajó con dos localizaciones de la provincia de Buenos Aires. En Melchor Romero, la humedad proviene de ESA CCI, y en Pergamino, de ERA5-Land, ambas con variables de NASA POWER. Son estimaciones satelitales y de reanálisis, no sensores instalados en el lugar.

### Diapositiva 8 *

[1 min. Énfasis alto]

Antes de modelar, hubo que preparar los datos con una prioridad: evitar que el modelo vea el futuro sin querer, es decir, la fuga de información.

Primero, las observaciones se organizaron en una grilla diaria por localización y se construyeron variables nuevas: retardos de 1 (uno), 2 (dos) y 3 (tres) días, y medias móviles causales de 3 (tres) y 7 (siete) días, calculadas solo con datos pasados. Segundo, para la robustez se incorporó Isolation Forest, que detecta anomalías sin necesitar etiquetas, y una observación marcada como anómala no se toma automáticamente como error. Los datos sintéticos se generaron solo a partir del entrenamiento.

Tercero, los controles contra la fuga: las entradas faltantes se completan solo hacia adelante, con la última observación previa válida, el percentil umbral y los parámetros de preparación se calcularon solo con el entrenamiento, y la variable objetivo nunca se imputó.

### Diapositiva 9 *

[1 min 5 s. Énfasis medio]

Esta diapositiva se lee como un motor, una decisión y un juez. El motor son los modelos: regresión logística, Random Forest e Hist Gradient Boosting, y un ensamble Soft Voting que los combina. En Melchor Romero se utilizó Random Forest como predictor común a todas las configuraciones, para atribuir las diferencias a los mecanismos y no al modelo. Esas configuraciones figuran al pie: la base, con sintéticos, con anomalías, ambos, escasez distribuida o reciente, y ruido.

La decisión es el umbral de 0,5 (cero coma cinco): por debajo no hay alerta, y por encima sí.

El juez es la métrica. Se eligió como principal el coeficiente de correlación de Matthews, o MCC, porque considera los cuatro componentes de la matriz de confusión, acompañado de precisión, exhaustividad, F1, ROC y AP. Y como referencia se utilizó la persistencia, que supone que la condición observada hoy se mantendrá en el horizonte futuro.

### Diapositiva 10 *

[1 min 20 s. Énfasis bajo]

Con esta diapositiva comienza el diseño y la implementación. La diapositiva no lleva esquema: la arquitectura se describe de palabra y se verá funcionando en el video de demostración, más adelante.

Tiene tres partes. La primera es la interfaz web, hecha con React y TypeScript, donde se consultan las observaciones y se revisan las alertas. La segunda es el servicio de aplicación, con FastAPI, que reúne en una misma aplicación los módulos de ingesta, calidad, predicción y retroalimentación humana. La tercera es el almacenamiento: las observaciones y las revisiones se guardan en archivos locales, y MLflow lleva el registro de modelos, con PostgreSQL para la información descriptiva y MinIO para los archivos.

Todo corre con Docker Compose, en un entorno pensado para una demostración local y no para producción. Con este diseño, los componentes se mantienen desacoplados: puede modificarse un predictor o evaluarse un mecanismo de datos sintéticos sin reconstruir el resto.

En el video se verá la interfaz con recorridos históricos por sitio y un laboratorio de sensores simulados. Al elegir una fecha, el servicio recupera predicciones ya almacenadas, sin ejecutar nuevamente los modelos.

### Diapositiva 11

[50 s. Énfasis bajo]

Una pregunta guía esta diapositiva: si el modelo se actualiza, ¿cómo se sabe con qué versión se emitió cada alerta y con qué datos se actualizó? Para responderla, MLflow registra los modelos y sus versiones, PostgreSQL la información descriptiva, MinIO los archivos de los modelos, y las series de observaciones se conservan en archivos Parquet.

La relación entre versiones se denomina linaje. Los datos de una recalibración se identifican con una huella calculada a partir del contenido, que registra su procedencia. Y las alertas ya emitidas siguen ligadas a la versión V1 con la que se generaron, aunque exista una V2.

Ahora bien, poder reconstruir una actualización no significa que haya mejorado el modelo: eso requiere una evaluación independiente.

### Diapositiva 12 *

[40 s. Énfasis bajo]

Esta diapositiva muestra qué ocurre cuando se pide un pronóstico. Antes de ejecutar el modelo, se verifica que exista suficiente información histórica y que las entradas respeten el contrato de uso del predictor. Si se cumplen ambas condiciones, se emite una alerta trazable. Si no, se bloquea la inferencia y se informa la causa.

La diapositiva lo resume en su última frase: una alerta negativa es una clasificación del modelo, y un error de procesamiento no significa ausencia de riesgo. En el primer caso hay un resultado. En el segundo, no hay información suficiente para obtenerlo.

### Diapositiva 13

[45 s. Énfasis bajo]

Para mostrar el comportamiento de la arquitectura sin sensores en vivo, se desarrolló una reproducción histórica con un reloj simulado. Antes de la fecha de emisión, la predicción no está disponible. Desde esa fecha se muestra la predicción registrada. Y recién cuando el reloj llega a la fecha objetivo, se revela lo que realmente ocurrió, si existe.

Así se reproduce una característica del problema: al predecir, todavía no se conoce el resultado. Mover el reloj no reentrena ni vuelve a ejecutar el modelo, y la predicción archivada queda fija. También se conserva la procedencia de cada dato: medido, imputado, sin dato en la fuente o no determinado.

### Diapositiva 14 *

[55 s. Énfasis medio]

Esta diapositiva muestra cómo se guarda la retroalimentación humana, en dos circuitos que conviene no mezclar.

El primero es la reproducción histórica, de carácter demostrativo. Cuando está disponible la observación real, el operador puede revisar la predicción archivada y registrar su evaluación. Esa revisión queda vinculada con la predicción y no modifica ningún modelo. Si el dato de la fecha objetivo falta o está imputado, la revisión se bloquea.

El segundo es la aplicación base, donde ocurre la recalibración. Cuando una alerta rechazada tiene una etiqueta corregida, una operación explícita ajusta una copia del modelo y registra una nueva versión. Las revisiones de la reproducción histórica no alimentan la recalibración, y no hay aprendizaje continuo autónomo, porque no puede asumirse que toda corrección humana sea correcta ni que incorporarla mejore automáticamente el modelo.

### Diapositiva 15 *

[1 min 10 s. Énfasis medio]

El último componente es el ensamble de tres modelos. Cada uno genera una probabilidad, que pasa por su calibrador, y las tres se promedian con peso de un tercio cada una. Si el promedio es mayor o igual que 0,5 (cero coma cinco), se emite la alerta. Si falta un componente, ese horizonte se informa como no disponible.

Se eligió Soft Voting y no votación por mayoría para conservar la magnitud de las probabilidades. Por ejemplo, con salidas de 0,51 (cero coma cincuenta y uno), 0,51 y 0,01 (cero coma cero uno), el promedio es 0,3433 (cero coma tres mil cuatrocientos treinta y tres): dos de tres modelos votan positivo, pero el ensamble no emite alerta. Y a la inversa, una sola salida suficientemente elevada puede llevar el promedio por encima del umbral. Son ejemplos ilustrativos, no resultados.

Para Pergamino se prepararon 9 (nueve) modelos y 9 (nueve) calibradores, que cubren los horizontes de 1 (uno), 2 (dos) y 3 (tres) días.

### Diapositiva 16 *

[1 min 15 s. Énfasis alto]

Hasta acá se describió qué se construyó. Ahora se evalúa si funciona mejor, que es la parte central del trabajo. La evaluación se organizó en cuatro estudios, cada uno con una pregunta. En Melchor Romero, qué efecto tienen los datos sintéticos, las anomalías, la escasez y el ruido. En Pergamino, cómo se comportan los modelos en períodos posteriores a los de entrenamiento. Tercero, si combinar modelos y ampliar el horizonte de 1 (uno) a 3 (tres) días ayuda. Y cuarto, qué efecto tienen las correcciones humanas y cómo se conservan de forma trazable.

Las reglas son las mismas en todos: positivo es humedad por debajo del percentil 20 (veinte) del entrenamiento, la métrica principal es el MCC y la referencia es la persistencia. Además, una prueba integrada con 15 (quince) pronósticos de Pergamino verificó el funcionamiento, no el desempeño.

En cada estudio se distingue entre evidencia, que es lo que se sostiene con los datos evaluados, y pista, que es lo que sugiere seguir investigando pero no alcanza para afirmar. Los análisis de Pergamino son retrospectivos y exploratorios.

### Diapositiva 17 *

[1 min 20 s. Énfasis alto]

Primer estudio, Melchor Romero: ¿los datos sintéticos y las anomalías mejoran la predicción? Se evaluaron 8 (ocho) configuraciones con 5 (cinco) semillas, sobre 67 (sesenta y siete) casos comunes de 2024, de los cuales 39 (treinta y nueve) fueron positivos. En el gráfico, que muestra los valores medios de MCC de 6 (seis) configuraciones, estos mecanismos no produjeron mejoras uniformes: la base obtuvo un MCC de −0,0135 (menos cero coma cero ciento treinta y cinco) y al combinar sintéticos y anomalías el valor fue −0,0706 (menos cero coma cero setecientos seis), por debajo de la base.

Hubo un resultado que llamó la atención. Con selecciones de igual tamaño, pero distribuidas de manera distinta en el tiempo, la escasez reciente alcanzó un MCC de 0,142 (cero coma ciento cuarenta y dos), y la escasez distribuida, un valor negativo de 0,038 (cero coma cero treinta y ocho).

Esto es una pista, no una conclusión: corresponde a una sola localidad y un solo año, sin intervalo de incertidumbre, y y con cerca de una cuarta parte de los días sin observación original, cuyas entradas se completaron. Sugiere que importa no solo cuántos datos hay, sino cuándo ocurrieron.

### Diapositiva 18 *

[2 min. Énfasis alto]

Segundo estudio, Pergamino: ¿cómo se comportan los modelos en períodos que no vieron? Hubo dos cortes. Con datos hasta 2022 se evaluó 2023, y con datos hasta 2023 se evaluaron 2024 y 2025.

Antes de ver los números, una aclaración sobre los intervalos. Indican cuánto podría variar una diferencia si el cálculo se repitiera con otros bloques de días, como una balanza con margen de error. Si incluyen el cero, la ventaja puede deberse al azar. Si no lo incluyen, se mantuvo en la gran mayoría de las repeticiones, aunque eso no demuestra utilidad práctica.

En 2024 y 2025, a 3 (tres) días, sobre 728 (setecientos veintiocho) casos, la regresión logística alcanzó un MCC de 0,66 (cero coma sesenta y seis), frente a 0,57 (cero coma cincuenta y siete) de la persistencia, con una diferencia de MCC de 0,0913 (cero coma cero novecientos trece) y un intervalo de 0,0227 a 0,1784, que no incluyó el cero. En 2023, sobre 362 (trescientos sesenta y dos) casos, con 96 (noventa y seis) positivos, la diferencia fue de 0,0866 (cero coma cero ochocientos sesenta y seis) y su intervalo, de −0,0146 a 0,2092, sí incluyó el cero. Por eso el resultado no debe generalizarse a cualquier período.

Además, el modelo identificó 114 (ciento catorce) de los 128 (ciento veintiocho) casos positivos, frente a 83 (ochenta y tres) de la persistencia, pero con 75 (setenta y cinco) falsas alertas frente a 45 (cuarenta y cinco). No se evaluó qué es más costoso, una alerta innecesaria o un riesgo no detectado, por lo que esta mejora no puede trasladarse a decisiones de riego. Todo esto es retrospectivo y exploratorio, y cabe aclarar que algunos controles metodológicos se formalizaron después de ejecutar los experimentos.

### Diapositiva 19 *

[1 min 20 s. Énfasis alto]

Tercer estudio: el ensamble y el horizonte, evaluado en Pergamino sobre 2023. La expectativa era una mayor robustez, pero los resultados no mostraron una superioridad sistemática: el ensamble no alcanzó el mayor MCC en ningún horizonte, y los intervalos de la diferencia con la persistencia incluyeron el cero, de modo que su ventaja puede deberse al azar.

Sí se observó un intercambio entre detección y falsas alertas. A 3 (tres) días, el ensamble omitió 7 (siete) casos positivos frente a 31 (treinta y uno) de la persistencia, con 52 (cincuenta y dos) falsas alertas frente a 28 (veintiocho).

Un segundo punto es cómo leer las salidas del ensamble. A 3 (tres) días, otras 31 (treinta y una) predicciones tuvieron salidas entre 0,9 y 1 (cero coma nueve y uno), con una media de 0,915 (cero coma novecientos quince). Sin embargo, la condición positiva se presentó solo en una proporción de 0,645 (cero coma seiscientos cuarenta y cinco). Las salidas altas sobreestimaron la frecuencia observada, por lo que no se interpretaron como porcentajes de riesgo validados. Además, 2023 ya había intervenido en análisis previos, por lo que este estudio es exploratorio.

### Diapositiva 20

[1 min 10 s. Énfasis medio]

Cuarto estudio: la retroalimentación humana. ¿Mejora el modelo si se usan correcciones para reajustarlo? Se compararon tres condiciones: sin información adicional, reajustado con datos nuevos pero sin correcciones, y reajustado con las mismas correcciones, con un 10 % (diez por ciento) de etiquetas corrompidas de forma controlada. Se evaluaron 362 (trescientos sesenta y dos) casos de Pergamino de 2022. De las 5 (cinco) semillas, tres dieron diferencias positivas y dos negativas: no hubo una mejora uniforme.

También se hizo una prueba con una persona. Un operador revisó 20 (veinte) registros, los aceptó todos y no identificó ninguna de las 4 (cuatro) etiquetas invertidas deliberadamente. Hay que leerlo con cuidado: el operador estaba vinculado con el desarrollo y tenía a la vista la observación posterior y el umbral. Es una advertencia sobre el diseño de la prueba, no una conclusión sobre las personas. Lo que sí muestra es que una revisión puede registrarse junto con su predicción, y que incorporar a una persona no garantiza que su información sea correcta.

### Diapositiva 21 *

[1 min 15 s. Énfasis alto]

Con los cuatro estudios completos, se retoma la hipótesis: ¿la integración de los cuatro componentes mejoró la detección temprana? La respuesta directa es que la evidencia no respaldó la hipótesis en su formulación general.

La diapositiva ordena la evidencia en tres columnas. Lo que se logró: una arquitectura implementada, con factibilidad técnica, y la retroalimentación registrada de forma trazable. Resultados mixtos o condicionados: los datos sintéticos y las anomalías no mejoraron de forma uniforme y, combinados, quedaron por debajo de la base, el ensamble no mostró superioridad sistemática, y en Pergamino hubo más detección, pero también más falsas alertas. Y la hipótesis no respaldada, en su formulación general: las correcciones tampoco mostraron mejora uniforme. Esto no significa que la hipótesis sea falsa en todo contexto, sino que los datos y los períodos estudiados no la respaldaron.

Las limitaciones son importantes: fuentes satelitales y de reanálisis en lugar de sensores propios, un umbral relativo que no es un diagnóstico, cerca de una cuarta parte de las entradas completadas en Melchor Romero, correcciones simuladas con un solo operador, y sin medir ahorro de agua ni rendimiento.

### Diapositiva 22 *

[3 min, video narrado en vivo]

[VIDEO DE DEMOSTRACIÓN, tres minutos, narrado en vivo sobre las imágenes.] Antes de pasar a las conclusiones, se preparó un breve video para mostrar que la arquitectura funciona, algo que es independiente de si mejora o no la predicción. La interfaz organiza la demostración en recorridos históricos por sitio y un laboratorio de sensores simulados. Los modelos se aplicaron a los datos históricos y sus resultados se almacenaron antes de iniciar la navegación: al seleccionar una fecha, el servicio recupera las predicciones correspondientes sin ejecutar nuevamente los modelos.

En el recorrido de Pergamino se selecciona una fecha de emisión y se consultan las predicciones del ensamble a uno, dos y tres días, con la decisión conjunta, las salidas individuales y el grado de acuerdo. Se avanza el reloj simulado: la predicción permanece fija y la observación posterior se habilita al alcanzar la fecha objetivo. Se registra una revisión, que queda separada y vinculada con la predicción original y no modifica los modelos ni los calibradores del ensamble. El recorrido de Melchor Romero utiliza el mismo conjunto consolidado de observaciones que la evaluación histórica, con predicciones preparadas para una demostración diferente.

El laboratorio de sensores utiliza observaciones sintéticas, sin sensor físico conectado: una lectura fuera de rango puede motivar una incidencia de calidad sin constituir una alerta de baja humedad.

PLAN B si el video no reproduce: describir el recorrido del ensamble apoyándose en la diapositiva 15.

Con esto concluye la demostración y se pasa a las conclusiones.

### Diapositiva 23 *

[1 min 5 s. Énfasis alto]

Para cerrar, se destacan tres mensajes.

Primero: que una arquitectura funcione no es lo mismo que mejore la predicción. Se implementó una arquitectura trazable, pero no se demostró una mejora atribuible a la combinación de los cuatro componentes.

Segundo: cuando los datos son limitados, importa no solo cuántos hay sino cómo se distribuyen en el tiempo. Es una pista, no una regla general.

Tercero: la capacidad de anticipación debe leerse junto con los errores de clasificación y con la interpretación de las salidas. En Pergamino se observó, de forma retrospectiva, una mayor detección de casos de baja humedad que con la persistencia, a costa de más falsas alertas, y las salidas altas no son porcentajes de riesgo.

Estas conclusiones valen para los datos y períodos estudiados. El trabajo permitió materializar la propuesta, contrastar sus mecanismos e identificar aportes y limitaciones. Que no todos los resultados fueran los esperados es justamente la razón de someter las expectativas a una evaluación experimental.

### Diapositiva 24

[1 min. Énfasis medio]

Este trabajo constituye el punto de partida de una línea de investigación que se espera continuar profundizando. En particular, interesa seguir estudiando arquitecturas de inteligencia artificial que puedan adaptarse a escenarios donde la información es limitada, cambia con el tiempo y requiere participación humana.

Para volver a contrastar la hipótesis con más rigor harían falta varias líneas. Una campaña independiente, con protocolo fijado antes de mirar los resultados. Referencias agronómicas y especialistas, para saber si el umbral de humedad tiene sentido en el cultivo. La medición de la disponibilidad real de los datos y de sus errores. Participantes ajenos al desarrollo en el estudio de retroalimentación. La calibración y la selección de umbrales con datos separados. Y una prueba prospectiva, que permitiría medir la demora de los datos, la estabilidad del servicio y si las alertas se usan de verdad.

### Diapositiva 25

[20 s. Énfasis bajo]

Para finalizar, se agradece nuevamente al director, Camilo Argoty, por el acompañamiento durante este proceso, a los integrantes del jurado por su tiempo y a quienes acompañaron esta etapa de formación. Fue una experiencia de mucho aprendizaje.

Muchas gracias. Quedo a disposición para las consultas.
