# Preguntas probables del jurado y respuestas modelo

Defensa: «Arquitectura de inteligencia artificial para detección temprana de estrés hídrico en cultivos hortícolas bajo escenarios de escasez y variabilidad de datos».

Cada respuesta dura unos 25 a 40 segundos hablados. Las cifras salen de la memoria técnica. Las frases marcadas como **Cuidado** indican dónde conviene no afirmar de más.

## Reglas para cualquier pregunta

1. **Decir qué se midió y contra qué.** Un agregado (sintéticos, anomalías, correcciones) se compara contra el mismo modelo sin él. Un modelo se compara contra la persistencia.
2. **Hablar de indicios y no de conclusiones.** Una localidad, un año y cinco repeticiones no permiten generalizar.
3. **Intervalo que incluye el cero** significa «no se puede establecer una diferencia concluyente». No significa que no exista ni que sea casualidad.
4. **Tres cosas que no se mezclan:** factibilidad técnica (demostrada), desempeño predictivo (exploratorio) y eficacia agronómica (no evaluada).
5. **La hipótesis no fue refutada.** Con estos datos no pudo respaldarse en su formulación general, y tampoco pudo descartarse.
6. **Si no se sabe algo:** decir que no fue evaluado en el trabajo y que queda como trabajo futuro. No inventar.

## Cifras de referencia

| Tema | Valor |
|---|---|
| Primer estudio, Melchor Romero | 199 ejemplos de entrenamiento, escasez de 99, 8 configuraciones, 5 repeticiones, 67 casos de 2024 |
| MCC de Random Forest solo (barra Base) | −0,0135 |
| MCC de la persistencia en Melchor Romero | 0,0083 (F1 0,6000) |
| Escasez reciente / distribuida | 0,1417 / −0,0376 |
| Elección del modelo, Pergamino (MCC) | promedio de los tres 0,7080, regresión logística 0,6980, Random Forest 0,6954, Hist Gradient Boosting 0,6858. Margen práctico de 0,05, fijado antes de mirar resultados |
| 2024–2025, 728 casos | MCC 0,66 contra 0,57 de la persistencia, diferencia 0,0913, intervalo 0,0227 a 0,1784 |
| 2023, 362 casos | diferencia 0,0866, intervalo −0,0146 a 0,2092 |
| Detecciones a 3 días | 114 de 128 contra 83, falsas alertas 75 contra 45 |
| Ensamble a 3 días | omisiones 7 contra 31, falsas alertas 52 contra 28 |
| Salidas altas del ensamble | 31 casos entre 0,9 y 1, media 0,915, ocurrencia 0,645 |
| Correcciones humanas | 362 casos de 2022, 10 % de etiquetas alteradas, 5 repeticiones, diferencias −0,0339 / +0,0084 / +0,0071 / +0,0044 / −0,0013 |
| Prueba con operador vinculado al desarrollo | aceptó 20 de 20, no identificó 0 de 4 etiquetas invertidas |

---

## 1. ¿Por qué no usó la persistencia como referencia en todos los estudios?

**Contexto (diapositiva 16).** Los estudios 1 y 4 usan otra referencia. El jurado quiere saber si fue una decisión o una omisión.

**Respuesta.**
Porque cada estudio responde una pregunta distinta, y la referencia tiene que cambiar solo lo que se quiere medir. En el primer estudio la pregunta es si los datos sintéticos y las anomalías aportan algo. Para eso se compara Random Forest con esos agregados contra Random Forest solo, para que cualquier diferencia se atribuya al agregado y no al algoritmo. En el segundo y el tercero la pregunta es si el modelo sirve, y ahí la referencia natural es la persistencia, la regla simple de que la condición actual se mantiene. La persistencia también se calculó en el primer estudio y dio un MCC de 0,0083, cerca de cero, pero no era el punto de comparación de esa pregunta.

**Idea para recordar.** Un agregado se compara contra el mismo modelo sin él. Un modelo se compara contra la persistencia.

---

## 2. Si el intervalo incluye el cero, ¿la diferencia se debe al azar?

**Contexto (diapositiva 18).** En 2023 el intervalo incluye el cero y en 2024–2025 no.

**Respuesta.**
No. Que el intervalo incluya el cero significa que, con esos datos, no se puede establecer una diferencia concluyente. No significa que la diferencia no exista ni que sea casualidad. En 2023 la diferencia fue de unos 0,09, casi igual que en 2024 y 2025. Lo que cambia es el intervalo: en 2023, con 362 casos, va de menos 0,01 a 0,21 e incluye el cero. En 2024 y 2025, con 728 casos, va de 0,02 a 0,18 y queda todo por encima del cero. Por eso en ese período hay evidencia favorable, sin que eso implique utilidad práctica.

**Cuidado.** No decir «se debe al azar», ni «no hay diferencia».

---

## 3. Las familias de modelos dieron valores parecidos. ¿Por qué eligió la regresión logística?

**Contexto (diapositivas 9 y 18).** El jurado puede preguntar por qué no se usó Random Forest en Pergamino, si fue el del primer estudio.

**Respuesta.**
Porque ninguna familia superó claramente a las otras. Antes de mirar los resultados se había fijado un margen práctico de 0,05 en el MCC para considerar una diferencia relevante, y también que, si ninguna lo superaba, se elegiría la de menor complejidad. Los valores fueron 0,6980 para la regresión logística, 0,6954 para Random Forest y 0,6858 para Hist Gradient Boosting, todos dentro de ese margen. Por eso se eligió la regresión logística, que además es la más simple e interpretable. En Melchor Romero se usó Random Forest para atribuir las diferencias a los mecanismos y no al algoritmo.

---

## 4. La hipótesis no quedó respaldada. ¿Qué aporta el trabajo?

**Contexto (diapositivas 21 y 23).** Es la pregunta más importante de la defensa. Hay que responderla sin sonar a fracaso ni a justificación.

**Respuesta.**
La hipótesis no pudo respaldarse en su formulación general, pero tampoco puede decirse que haya sido refutada: con los datos disponibles no se puede garantizar ni descartar. El trabajo aporta una arquitectura que integra los cuatro componentes y una evaluación trazable y reproducible de cada uno. Mostró que es técnicamente factible, dio indicios de desempeño predictivo en algunos escenarios, como la regresión logística frente a la persistencia en 2024–2025 y la importancia de cuándo ocurrieron los datos, y dejó claro qué no se pudo demostrar. Queda como trabajo futuro repetir la evaluación con datos de una instalación real y con evaluadores agronómicos ajenos al desarrollo. Un resultado que no respalda la hipótesis en general es un resultado válido.

**Cuidado.** No decir «fracasó», «falló» ni «se refutó».

---

## 5. ¿Cómo sabe que la corrección humana es confiable?

**Contexto (diapositivas 12, 20 y 24).** El jurado puede notar que el operador fue el propio autor.

**Respuesta.**
No se asume que lo sea. La retroalimentación humana la realizó una persona vinculada al desarrollo, sin evaluador externo con conocimiento agronómico, y las correcciones fueron simuladas: se alteró el 10 % de las etiquetas en 362 casos de 2022, con cinco repeticiones. Las diferencias fueron muy pequeñas, tres positivas y dos negativas, así que no hubo una mejora uniforme. En una prueba breve el operador aceptó 20 de 20 sugerencias y no identificó ninguna de cuatro etiquetas invertidas. Por eso el sistema no aprende de forma autónoma: cada recalibración es explícita y queda registrada, y los rechazos de alertas quedan trazados para validarlos después. Incorporar cualquier fuente, también la humana, puede introducir errores. Definir con qué criterios se acepta, se rechaza o se revierte una corrección queda como línea futura.

---

## 6. ¿Cómo garantizó que no hubiera fuga de datos?

**Contexto (diapositivas 7, 8 y 17 a 20).** Es la pregunta metodológica clásica.

**Respuesta.**
Se respetó la causalidad temporal. Los modelos se entrenan solo con datos hasta una fecha t y no ven nada posterior. Después se predice una fecha objetivo y se contrasta lo que predijo el modelo con la observación real. Las variables de cada día se construyen solo con datos del pasado. Los valores faltantes de entrada se completan con el último valor conocido, y la variable objetivo nunca se completa. El percentil 20, los parámetros de preparación y los datos sintéticos se calculan solo con el entrenamiento. La evaluación es temporal y no mezcla períodos.

---

## 7. ¿Por qué el MCC y no la exactitud?

**Contexto (diapositiva 9).** Quien no conoce el MCC puede preguntar por qué se eligió.

**Respuesta.**
Porque los casos de baja humedad son los menos frecuentes, y con la exactitud un modelo que casi nunca avisa podría parecer acertar casi siempre. El MCC usa los cuatro resultados, verdaderos y falsos positivos y negativos, y resume en un solo número cuánto coincide lo predicho con lo observado: vale 1 si coincide todo, 0 si no hay relación y menos 1 si hay desacuerdo total. Además, una falsa alerta y un caso omitido pueden costar distinto, y el MCC no deja que un modelo se vea bien ignorando uno de los dos. Igual se lo acompañó con precisión, exhaustividad, F1, ROC y AP, que miran aspectos complementarios.

**Definiciones rápidas si piden detalle.**
- **Precisión:** qué proporción de las alertas emitidas fue acertada.
- **Exhaustividad:** qué proporción de los casos positivos se detectó.
- **F1:** resume precisión y exhaustividad en un solo número.
- **ROC y AP (precisión promedio):** miran cómo se ordenan los casos a través de distintos umbrales, no solo con el 0,5.

**Cuidado.** El ejemplo del modelo que «casi nunca avisa» ilustra la idea. No es un dato de la memoria.

---

## 8. Con una sola localidad y un solo año, ¿cuánto se puede concluir de 0,14 contra menos 0,04?

**Contexto (diapositiva 17).** Se comparan dos formas de elegir los 99 ejemplos del entrenamiento.

**Respuesta.**
Muestra que, con la misma cantidad de ejemplos, importa cuándo ocurrieron: los más recientes dieron un MCC de 0,14 y los distribuidos a lo largo del período, de menos 0,04. Es un indicio y no una conclusión, porque es una sola localidad, un solo año, 67 casos de 2024 y no se calculó una medida de la incertidumbre. Lo que sugiere es que conviene estudiar qué datos se usan, no solo cuántos.

**Cuidado.** No decir «mientras más cercanos los datos, mejor la predicción» como regla general. La memoria aclara que no se interpretó como evidencia de que reducir el entrenamiento mejore el desempeño en general.

---

## 9. No usó sensores propios ni validación en campo. ¿Qué limita eso?

**Contexto (diapositivas 5 y 21).** Es la limitación central del alcance.

**Respuesta.**
Limita el alcance de las conclusiones. Con fuentes satelitales y de reanálisis, sin sensores propios ni validación en campo, el trabajo muestra que la arquitectura es técnicamente factible y da un desempeño predictivo exploratorio. No muestra eficacia agronómica: no se midió ahorro de agua ni rendimiento. Por eso los resultados se leen como indicios y no como conclusiones generales. El paso siguiente, que queda como trabajo futuro, es aplicar la misma arquitectura con datos de una instalación real y con evaluadores agronómicos ajenos al desarrollo.

**Otros límites declarados en la diapositiva 21.** Cerca de una cuarta parte de los días de Melchor Romero tenía entradas completadas. Las correcciones fueron simuladas, con un solo operador vinculado al desarrollo.

---

## 10. ¿Predecir que la humedad quede bajo el percentil 20 equivale a diagnosticar estrés hídrico?

**Contexto (diapositivas 5 y 7).** El título habla de estrés hídrico, pero lo que se predice es otra cosa.

**Respuesta.**
No. La condición que se predice es que la humedad del suelo quede en el 20 % más bajo de los valores del período de entrenamiento. Es un umbral relativo, no un diagnóstico del estado del cultivo. Se usó como condición asociada a un posible estrés hídrico, porque no se contó con mediciones fisiológicas ni con validación agronómica. Por eso el trabajo habla de detección temprana de baja humedad como apoyo a la decisión, no de diagnóstico.

**Cuidado.** No afirmar que el cultivo «está» en estrés hídrico. No confundir el percentil 20 con el umbral de decisión de 0,5.

---

## 11. ¿Por qué promediar las probabilidades en el ensamble y no votar por mayoría?

**Contexto (diapositiva 15).**

**Respuesta.**
Se promedian las probabilidades con pesos iguales de un tercio porque así se conserva cuán seguro está cada modelo, y se usa el mismo umbral de 0,5 que en los modelos individuales. Con votación por mayoría, dos modelos en 0,51 darían alerta aunque el tercero diga 0,01. Con el promedio da 0,34 y no hay alerta. Cuántos modelos superan 0,5 se guarda como indicador de acuerdo, pero no decide la alerta.

---

## 12. ¿Para qué sirve el registro de versiones si la recalibración no demostró mejorar?

**Contexto (diapositiva 11).**

**Respuesta.**
Sirve para la trazabilidad. Cada recalibración es explícita y queda registrada como una nueva versión, con las correcciones que la originaron y la versión de la que parte. Así se puede saber qué versión generó cada alerta, compararlas y revertir una actualización. Como el trabajo no demostró que la recalibración mejore la predicción, y una corrección humana puede contener errores, esas etiquetas deberían validarse con expertos agronómicos antes de usarse en forma sistemática.

---

## 13. La demostración usa datos históricos. ¿Es una prueba en tiempo real?

**Contexto (diapositivas 12, 13 y 22).**

**Respuesta.**
No. La demostración reproduce datos históricos día por día, sin que el modelo vea el futuro, para mostrar que el flujo completo funciona: ingesta, control de calidad, predicción, alerta y corrección humana. Demuestra factibilidad técnica. No es una prueba en tiempo real ni con sensores, y no evalúa la operación continua ni la eficacia agronómica.

---

## 14. Completó valores faltantes. ¿Eso no favorece al modelo?

**Contexto (diapositiva 8).**

**Respuesta.**
No, porque la imputación es causal: si falta un dato de entrada, se completa con el último valor conocido, es decir, con información que ya existía en ese momento. Nunca se completa lo que se quiere predecir. El objetivo es mantener la serie diaria, sin descartar días. Igual hay un límite: en Melchor Romero cerca de una cuarta parte de los días no tenía observación original, y eso se declara entre las limitaciones.

---

## 15. ¿Por qué esas tres familias y no una red neuronal?

**Contexto (diapositiva 9).** Deep Learning no era obligatorio.

**Respuesta.**
Se eligieron familias simples y complementarias: la regresión logística como referencia lineal e interpretable, y dos modelos de árboles, Random Forest e Hist Gradient Boosting, que capturan relaciones no lineales. Con la cantidad de datos disponible, una red neuronal tenía poco para aportar y más riesgo de sobreajuste. Además, el foco del trabajo es la arquitectura y no encontrar el mejor algoritmo. Las tres familias dieron valores parecidos, así que se eligió la más simple. Otras familias, como las redes neuronales, quedan abiertas para trabajos futuros.

**Cuidado.** «Más riesgo de sobreajuste» es un argumento general. No se probó una red neuronal en el trabajo, y si insisten conviene decirlo.

---

## Si la pregunta no está en este documento

1. Reformular en una frase lo que se entendió que se pregunta.
2. Decir qué se midió y contra qué.
3. Dar la cifra si se la sabe, o decir que figura en la memoria.
4. Marcar el límite: una localidad, un año, exploratorio.
5. Cerrar con el trabajo futuro: datos de campo y evaluadores agronómicos ajenos al desarrollo.
