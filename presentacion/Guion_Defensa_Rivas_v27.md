# Guion de defensa v27 (texto hablado)

Tiempos: 25:00 de exposición + 4:00 de video = 29:00 en total. 3.390 palabras habladas.

Los valores exactos de cada diapositiva están en `Guion_Defensa_Rivas_v27.docx`.


---


## Diapositiva 1. Portada

*0:40 · acumulado 0:40*

Buenos días a todos. Quiero agradecer a los integrantes del jurado por su tiempo, a Camilo, mi director, por acompañarme durante todo el desarrollo, y a quienes están presentes hoy.

El trabajo se titula «Arquitectura de inteligencia artificial para detección temprana de estrés hídrico en cultivos hortícolas bajo escenarios de escasez y variabilidad de datos». Lo planteé como una propuesta individual de investigación, a partir de una temática que empezamos a estudiar en la cursada de Agricultura Digital y en la que me interesó seguir profundizando.

Voy a empezar por el problema que lo motivó.


## Diapositiva 2. Contexto y motivación

*1:30 · acumulado 2:10*

En la cursada de Agricultura Digital conocimos problemáticas del sector agropecuario en las que la inteligencia artificial podía ayudar a decidir mejor. Una me interesó en particular: la gestión del riego en cultivos hortícolas.

Cuando una planta no tiene el agua que necesita, entra en estrés hídrico, y eso afecta su crecimiento, su rendimiento y la calidad de la producción. En muchos contextos el riego todavía se decide por observación y experiencia, y ahí está la dificultad: cuando los síntomas se ven, la planta ya puede haber empezado a sufrir. De ahí surgió mi primera pregunta: ¿era posible anticiparse a esas situaciones con inteligencia artificial?

Después apareció un segundo problema, que desde la inteligencia artificial me resultó más interesante: ¿qué pasa cuando no tenemos los datos que necesitamos? Basta mirar las dos series de la diapositiva. La ideal es continua, completa y consistente. La real tiene datos faltantes, ruido, anomalías o muy pocos históricos. Disponer de mediciones no es lo mismo que contar con información adecuada.

Ahí puse el foco. Más que resolver un caso puntual de riego, me interesaba estudiar cómo se comporta una arquitectura de inteligencia artificial cuando la información no es ideal. Por eso el trabajo no desarrolla sensores ni automatiza el riego.


## Diapositiva 3. Estado del arte

*1:00 · acumulado 3:10*

Con esa inquietud revisé el estado del arte, que me permitió ordenar el problema en cuatro componentes, los que ven en la diapositiva: el modelado predictivo, la detección de anomalías, los datos sintéticos y la retroalimentación humana. El modelado predictivo anticipa condiciones futuras a partir de información histórica. Las anomalías y los datos sintéticos son respuestas posibles a los problemas de calidad y disponibilidad de datos. Y la retroalimentación humana incorpora conocimiento adicional.

La revisión dejó otra enseñanza: ninguna familia de algoritmos resulta una solución general. La técnica adecuada depende de cuántas observaciones hay, de su estructura temporal, de la calidad de las etiquetas y de lo que se quiere predecir, y no necesariamente gana el modelo más complejo. Cada componente tiene antecedentes propios. Y me pregunté si alguien los había juntado.


## Diapositiva 4. Síntesis y vacancia identificada

*0:55 · acumulado 4:05*

En el corpus que analicé, no encontré a nadie que lo hubiera hecho: los cuatro componentes se habían estudiado por separado o en combinaciones parciales, y no identifiqué un enfoque que los integrara para abordar el problema planteado. Esa es la vacancia.

De ahí surgió la hipótesis, que ven abajo: la combinación de los cuatro componentes puede mejorar la detección temprana frente a configuraciones de referencia, particularmente bajo escasez, ruido y variabilidad de datos.

La pregunta que guió el trabajo fue entonces: ¿integrarlos realmente mejora la detección temprana? Y, para responderla, ¿qué aporta cada componente por separado y qué ocurre cuando se los combina? No me interesaba sumar técnicas por sumarlas, sino medir su aporte. A esa pregunta vuelvo al final.


## Diapositiva 5. Objetivos y alcance del trabajo

*0:45 · acumulado 4:50*

Sobre esa hipótesis definí el objetivo general: diseñar, implementar y evaluar una arquitectura de inteligencia artificial que permita anticipar condiciones de baja humedad del suelo, como apoyo a la toma de decisiones. Insisto en lo de apoyo: el sistema no decide el riego.

Los objetivos específicos fueron preparar las series temporales, estimar la probabilidad de baja humedad a 3 días, comparar el efecto de los datos sintéticos y de las anomalías ante escasez y ruido, e integrar las alertas con la revisión humana y la trazabilidad.

Quedan fuera los sensores físicos, el control automático del riego y la validación agronómica en campo.


## Diapositiva 6. Enfoque metodológico

*1:10 · acumulado 6:00*

En lo metodológico, fue una investigación aplicada, cuantitativa, organizada con una adaptación de CRISP-DM y una estrategia incremental y modular. La elegí porque al comienzo había bastante incertidumbre sobre los datos y los resultados posibles, y porque la modularidad me permitía activar o desactivar componentes y atribuir las diferencias a mecanismos concretos. En la diapositiva, las fuentes y los sensores son insumos, los mecanismos de inteligencia artificial son la contribución central, y la alerta trazable es el apoyo a la decisión.

Hay una decisión que condiciona todo lo que sigue: desde el comienzo separé tres cosas. La factibilidad técnica, es decir, que los componentes se integren y funcionen. El desempeño predictivo, que esa integración mejore los resultados. Y la eficacia agronómica, si todo esto ayuda a ahorrar agua o a mejorar el rendimiento, que este trabajo no evalúa. La unidad de evidencia fue una ejecución reconstruible, con una línea base científica y otra técnica.


## Diapositiva 7. Formulación del problema y fuentes de datos

*1:05 · acumulado 7:05*

Para poder medir algo, primero había que formular el problema con precisión. Lo traduje a una clasificación binaria sobre series temporales. En un día t solo cuento con información hasta esa fecha, y lo posterior a t no se usa. Lo que estimo es la probabilidad de que, 3 días después, la humedad del suelo esté por debajo del percentil 20 calculado con los datos de entrenamiento.

Aclaro algo: ese percentil no es un diagnóstico agronómico de estrés hídrico, es una definición operativa y reproducible de baja humedad. Y no hay que confundirlo con el umbral de 0,5, que uso después para convertir una probabilidad en alerta.

Trabajé con dos localizaciones de la provincia de Buenos Aires. En Melchor Romero, la humedad viene de ESA CCI, y en Pergamino, de ERA5-Land, ambas con variables meteorológicas de NASA POWER. Son estimaciones satelitales y de reanálisis, no sensores propios.


## Diapositiva 8. Preparación y mecanismos de robustez

*1:00 · acumulado 8:05*

Antes de modelar hubo que preparar los datos, con una prioridad: evitar la fuga de información, es decir, que el modelo vea el futuro sin querer.

Organicé las observaciones en una grilla diaria por localización y construí variables nuevas: retardos de 1, 2 y 3 días, y medias móviles causales de 3 y 7 días, calculadas solo con datos pasados. Los faltantes de las entradas se completan solo hacia adelante, con la última observación previa válida.

Para la robustez incorporé Isolation Forest, que detecta anomalías sin etiquetas, y datos sintéticos generados solo a partir del entrenamiento. Una observación marcada como anómala no se toma automáticamente como error.

Por último, el percentil umbral y los parámetros de preparación se calculan solo con el entrenamiento, y la variable objetivo nunca se imputa.


## Diapositiva 9. Diseño experimental y estrategia de modelado

*1:05 · acumulado 9:10*

El diseño tiene un motor, una decisión y un juez. El motor son los modelos, y elegí tres que representan estrategias de aprendizaje distintas. La regresión logística es una referencia lineal e interpretable. Random Forest combina árboles y representa relaciones no lineales. Hist Gradient Boosting aprende en forma secuencial con árboles. Sobre ellos armé un ensamble Soft Voting. En Melchor Romero usé Random Forest como predictor común a todas las configuraciones, para atribuir las diferencias a los mecanismos y no al modelo.

La decisión es el umbral de 0,5: por debajo no hay alerta, por encima sí.

El juez es la métrica. Elegí como principal el coeficiente de correlación de Matthews, el MCC, porque considera los cuatro componentes de la matriz de confusión, y lo acompaño con métricas complementarias. Y como referencia, la persistencia: si hoy observo una condición, supongo que se mantiene.


## Diapositiva 10. Arquitectura de la solución

*1:05 · acumulado 10:15*

Con esta diapositiva paso al diseño y la implementación. Para explicar la arquitectura me resulta más claro seguir el recorrido de la información. Están las fuentes, de donde salen las observaciones de humedad y las variables meteorológicas. Esa información se prepara y se transforma en las entradas de los modelos, y ahí entran los mecanismos para los problemas de calidad y disponibilidad de datos.

En términos de componentes son tres partes: una interfaz web con React y TypeScript, para el operador, un servicio de aplicación con FastAPI, que reúne ingesta, calidad, predicción y retroalimentación humana, y el almacenamiento, con archivos locales y MLflow, apoyado en PostgreSQL y MinIO. Todo corre con Docker Compose, pensado para una demostración local y no para producción.

Busqué que los componentes quedaran desacoplados, para cambiar un predictor o evaluar un mecanismo sintético sin reconstruir el resto. Más adelante la van a ver funcionando en el video.


## Diapositiva 11. Registro de modelos y conservación de la información

*0:50 · acumulado 11:05*

A la trazabilidad le presté especial atención. Si hago experimentos con distintos modelos y después los actualizo, necesito saber qué modelo produjo cada resultado. Por eso MLflow registra modelos y versiones, PostgreSQL la información descriptiva, MinIO los archivos de los modelos, y las series se conservan en archivos Parquet.

Veamos un caso. Si una alerta la emitió una primera versión y después hubo una recalibración, esa alerta sigue ligada a la versión V1, aunque exista una V2, y los datos de la recalibración se identifican con una huella de su contenido. Pero poder reconstruir una actualización no significa que haya mejorado el modelo. Eso requiere una evaluación independiente.


## Diapositiva 12. Consulta del estado y tratamiento de incidencias

*0:35 · acumulado 11:40*

Otro punto fue cómo debe comportarse el sistema cuando no están dadas las condiciones para predecir. Ante un pedido de pronóstico, verifica que haya historial suficiente y que las entradas respeten el contrato de uso del predictor. Si se cumple, emite una alerta trazable. Si no, bloquea la inferencia e informa la causa.

Me parece importante la distinción con la que cierra la diapositiva: una alerta negativa es una clasificación del modelo, mientras que un error de procesamiento no significa ausencia de riesgo.


## Diapositiva 13. Reproducción histórica y disponibilidad temporal

*0:45 · acumulado 12:25*

¿Cómo mostrar el comportamiento del sistema sin sensores en vivo? Desarrollé una reproducción histórica, con un reloj simulado. Antes de la fecha de emisión, la predicción no está disponible. Desde esa fecha se muestra la predicción registrada. Y recién cuando el reloj llega a la fecha objetivo se revela lo observado, si existe. Así se representa algo propio del problema: al predecir, todavía no se conoce el resultado.

Mover el reloj no reentrena ni vuelve a ejecutar el modelo, porque la predicción archivada queda fija. También se conserva la procedencia de cada dato: medido, imputado, sin dato en la fuente o no determinado.


## Diapositiva 14. Persistencia y trazabilidad del feedback

*0:50 · acumulado 13:15*

Llegamos a la retroalimentación humana. Mi idea inicial fue evaluar si el conocimiento de un operador, al revisar las alertas, podía mejorar el predictor. Implementé dos circuitos que conviene no mezclar.

El primero es la reproducción histórica, demostrativa: cuando está disponible la observación real, el operador revisa la predicción archivada y registra su evaluación. Esa revisión queda vinculada a la predicción y no modifica ningún modelo.

El segundo es la aplicación base, donde ocurre la recalibración: cuando una alerta rechazada tiene una etiqueta corregida, una operación explícita ajusta una copia del modelo y registra una nueva versión. Decidí no implementar aprendizaje autónomo, porque no puedo asumir que toda corrección humana sea correcta. Esa duda vuelve más adelante.


## Diapositiva 15. Integración del ensamble predictivo

*0:55 · acumulado 14:10*

El último componente es el ensamble de los tres modelos. Cada uno produce una probabilidad, que pasa por su calibrador, y las tres se promedian con un peso de un tercio cada una. Si el promedio es mayor o igual que 0,5, se emite la alerta. Si falta un componente, ese horizonte se informa como no disponible.

Elegí Soft Voting y no votación por mayoría porque quería conservar la magnitud de las probabilidades. Con salidas de 0,51, 0,51 y 0,01, el promedio es 0,34: dos modelos votan positivo, pero el ensamble no emite alerta. Para Pergamino preparé 9 modelos y 9 calibradores, por los horizontes de 1, 2 y 3 días. Lo que quedaba por saber era si esta combinación aportaba algo.


## Diapositiva 16. Estrategia de evaluación

*0:55 · acumulado 15:05*

Hasta acá conté qué construí. Ahora llego a la parte central, la evaluación, que organicé en cuatro estudios, cada uno con una pregunta. En Melchor Romero, qué efecto tienen los datos sintéticos, las anomalías, la escasez y el ruido. En Pergamino, cómo se comportan los modelos en períodos posteriores a los de entrenamiento. Tercero, si combinar modelos y ampliar el horizonte de 1 a 3 días ayuda. Y cuarto, qué efecto tienen las correcciones humanas.

En todos, positivo es humedad por debajo del percentil 20 del entrenamiento, la métrica principal es el MCC y la referencia es la persistencia. Y distingo entre evidencia, lo que los datos sostienen, y pista, lo que sugiere seguir investigando pero no alcanza para afirmar.


## Diapositiva 17. Evaluación de los mecanismos de robustez en Melchor Romero

*1:05 · acumulado 16:10*

Primer estudio, Melchor Romero: ¿los datos sintéticos y las anomalías mejoran la predicción? Evalué 8 configuraciones con 5 semillas sobre 67 casos comunes de 2024, 39 positivos. El gráfico muestra el MCC medio de 6 de ellas.

No hubo mejoras uniformes. La base quedó cerca de cero, apenas por debajo. Con sintéticos y con anomalías, valores algo superiores, y al combinar ambos el resultado fue más bajo que el de la base.

Un resultado me llamó la atención: con selecciones de igual tamaño pero distribuidas distinto en el tiempo, la escasez reciente alcanzó un MCC de 0,14 y la distribuida, un valor negativo de aproximadamente menos 0,04. Es una pista, no una conclusión: una sola localidad, un solo año, sin intervalo de incertidumbre, y con cerca de una cuarta parte de los días sin observación original. Sugiere que importa no solo cuántos datos hay, sino cuándo ocurrieron.


## Diapositiva 18. Evaluación temporal en Pergamino

*1:50 · acumulado 18:00*

Segundo estudio, Pergamino: ¿cómo se comportan los modelos en períodos que no vieron? Hice dos cortes: con datos hasta 2022 evalué 2023, y con datos hasta 2023 evalué 2024 y 2025. Usé la regresión logística, que elegí en el desarrollo, con datos de 2015 a 2022: ninguna familia mostró una superioridad estable y, con el margen práctico de 0,05 definido de antemano, apliqué el desempate previsto, la más simple.

Antes de los números, una aclaración sobre los intervalos. Son intervalos del 95 % para la diferencia de MCC con la persistencia, calculados por remuestreo de bloques de 30 días. Si incluyen el cero, con estos datos no puedo establecer una diferencia concluyente: no quiere decir que no exista, ni que lo observado sea azar. Si no lo incluyen, hay evidencia favorable en esa serie y ese período, aunque eso no implica utilidad práctica.

En 2024 y 2025, a 3 días, sobre 728 casos, el MCC fue de 0,66 frente a 0,57 de la persistencia. La diferencia fue de unos 0,09 y su intervalo, de aproximadamente 0,02 a 0,18, no incluyó el cero. En 2023 la diferencia también fue de unos 0,09, pero el intervalo, de aproximadamente menos 0,01 a 0,21, sí lo incluyó. Por eso no generalizo el resultado.

Además, el modelo detectó 114 de los 128 casos positivos, frente a 83 de la persistencia, con 75 falsas alertas frente a 45. No evalué qué es más costoso, una alerta innecesaria o un riesgo no detectado, así que no traslado esta mejora al riego. Es un análisis retrospectivo y exploratorio, y algunos controles se formalizaron después de ejecutar los experimentos.


## Diapositiva 19. Evaluación del ensamble y del horizonte de anticipación

*1:15 · acumulado 19:15*

Tercer estudio: el ensamble y el horizonte, en Pergamino sobre 2023. Esperaba que combinar modelos diera más robustez, pero no apareció una superioridad sistemática. El ensamble no alcanzó el mayor MCC en ningún horizonte, y los intervalos de su diferencia con la persistencia incluyeron el cero en los tres, es decir, sin una diferencia concluyente, con el criterio que expliqué antes.

Lo que sí hay es un intercambio entre detección y falsas alertas. A 3 días, el ensamble omitió 7 casos positivos frente a 31 de la persistencia, pero emitió 52 falsas alertas frente a 28.

Queda un segundo punto: cómo leer sus salidas. A 3 días hubo 31 predicciones con salidas entre 0,9 y 1, con una media de aproximadamente 0,92. Sin embargo, la condición positiva ocurrió en cerca de 0,65 de esos casos. Las salidas altas sobreestimaron la frecuencia observada, y por eso no las interpreto como porcentajes de riesgo validados. Además, 2023 ya había intervenido en análisis previos, así que este estudio es exploratorio.


## Diapositiva 20. Evaluación de la retroalimentación y la recalibración

*1:20 · acumulado 20:35*

Cuarto estudio: la retroalimentación humana. La pregunta fue si usar correcciones para reajustar el modelo lo mejora. Comparé tres condiciones: sin información adicional, reajustado con datos nuevos pero sin correcciones, y reajustado con las mismas correcciones, con un 10 % de etiquetas corrompidas de forma controlada. Evalué 362 casos de Pergamino de 2022, con 5 semillas. El gráfico muestra la diferencia de MCC por semilla: tres positivas, dos negativas, todas pequeñas. No hubo mejora uniforme.

También hice una prueba con una persona. Un operador revisó 20 registros, los aceptó todos y no identificó ninguna de las 4 etiquetas invertidas deliberadamente. Hay que leerlo con cuidado: estaba vinculado con el desarrollo y tenía a la vista la observación posterior y el umbral. Es una advertencia sobre el diseño de la prueba, no una conclusión sobre las personas.

Aun así me deja una reflexión: sumar una persona no garantiza que su información sea correcta. La corrección humana es una fuente más de información, y también puede tener errores. Creo que su calidad es una de las líneas que más vale la pena investigar.


## Diapositiva 21. Alcance de la evidencia respecto de la hipótesis

*1:25 · acumulado 22:00*

Con los cuatro estudios completos, retomo la pregunta del principio: ¿integrar los componentes mejora la detección temprana bajo escasez, ruido y variabilidad de datos? La evidencia no respaldó la hipótesis en su formulación general.

La diapositiva ordena lo hallado en tres columnas. Lo que se logró: una arquitectura implementada, con factibilidad técnica, y la retroalimentación registrada de forma trazable. Resultados mixtos o condicionados: sintéticos y anomalías sin mejoras uniformes y, combinados, por debajo de la base. El ensamble sin superioridad sistemática, y en Pergamino más detección, pero también más falsas alertas. Y la hipótesis no respaldada en su formulación general, porque además las correcciones no mostraron mejora uniforme.

Esto no significa que la hipótesis sea falsa en todo contexto, sino que los datos y los períodos que estudié no la sostienen. Y hay limitaciones importantes: satélite y reanálisis en lugar de sensores propios, un umbral relativo que no es un diagnóstico, cerca de una cuarta parte de los días de Melchor Romero con entradas completadas, correcciones simuladas con un solo operador, y sin medir ahorro de agua ni rendimiento. Por eso no puedo hablar de eficacia agronómica.


## Diapositiva 22. Recorridos de demostración

*0:30 hablado + 4:00 video · acumulado 26:30*

Antes de las conclusiones, un video de 4 minutos para que vean cómo quedaron integrados los componentes. Muestra los recorridos históricos de Pergamino y de Melchor Romero, con el reloj simulado, la predicción que permanece fija y la revisión humana registrada por separado, y un laboratorio con sensores simulados. Lo dejo correr sin comentarios.

[Durante el video no se habla.]

Eso era lo que quería mostrar: una arquitectura que funciona y conserva la trazabilidad. Ahora sí, las conclusiones.


## Diapositiva 23. Conclusiones generales

*1:10 · acumulado 27:40*

Cierro con tres mensajes. Primero: que una arquitectura funcione no es lo mismo que mejore la predicción. Implementé una arquitectura trazable, pero no se demostró una mejora atribuible a la combinación de los componentes, y la eficacia agronómica queda fuera de lo evaluado.

Segundo: cuando los datos son limitados, importa no solo cuántos hay sino cómo se distribuyen en el tiempo. Es una pista, no una regla general.

Tercero: la anticipación hay que leerla junto con los errores de clasificación y la interpretación de las salidas. En Pergamino, de forma retrospectiva, hubo más detección que con la persistencia a costa de más falsas alertas, y las salidas altas no son porcentajes de riesgo.

Estas conclusiones valen para los datos y períodos estudiados. No las presento como un fracaso: sometí una expectativa a una evaluación experimental, y el resultado delimita con evidencia dónde la hipótesis no se sostiene y qué habría que cambiar para volver a probarla.


## Diapositiva 24. Trabajo futuro

*0:55 · acumulado 28:35*

Para mí, este trabajo es el punto de partida de una línea de investigación que quiero seguir profundizando: arquitecturas de inteligencia artificial que se adapten a escenarios donde la información es limitada, cambia con el tiempo y requiere participación humana.

Para volver a contrastar la hipótesis con más rigor haría falta una campaña independiente, con protocolo fijado antes de mirar los resultados, referencias agronómicas y especialistas, medir la disponibilidad real de los datos y sus errores, calibrar con datos separados, y una prueba prospectiva.

Y hay un punto que me interesa en particular: la calidad de la retroalimentación humana. Habría que estudiarla con participantes ajenos al desarrollo, y definir con qué criterios se acepta o se revierte una actualización del modelo.


## Diapositiva 25. Cierre

*0:25 · acumulado 29:00*

Para terminar, quiero agradecer otra vez a Camilo por el acompañamiento durante este proceso, a los integrantes del jurado por su tiempo, y a todos los que me acompañaron en esta etapa de formación. Fue una experiencia de mucho aprendizaje y espero seguir profundizando en esta línea.

Muchas gracias. Quedo a disposición para las consultas.
