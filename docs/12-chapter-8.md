# **Chapter VIII: Experiment-Driven Development**

## **8.1. Experiment Planning**

### **8.1.1. As-Is Summary**

HipoSim es una plataforma digital orientada a facilitar la evaluación de créditos hipotecarios para compradores de primera vivienda y mejorar la gestión de potenciales clientes para las inmobiliarias.

Actualmente, la solución está conformada por cuatro componentes:

- **Landing Page:** presenta la propuesta de valor de HipoSim y permite realizar simulaciones hipotecarias básicas.
- **Native Mobile Application:** permite realizar simulaciones hipotecarias, consultar indicadores financieros y cronogramas de pagos, aplicar beneficios estatales, guardar y comparar escenarios hipotecarios y exportar reportes PDF.
- **Web Application:** permite a los asesores inmobiliarios consultar solicitudes, revisar simulaciones hipotecarias, actualizar estados y realizar el seguimiento de potenciales compradores.
- **RESTful API:** centraliza las operaciones de autenticación, simulación hipotecaria, persistencia de escenarios, gestión de leads y registro de eventos de uso.

#### Situación actual por segmento objetivo

| Segmento objetivo | Situación actual | Necesidad de validación |
|---|---|---|
| Compradores de primera vivienda | Disponen de herramientas para simular créditos, consultar cronogramas y comparar escenarios hipotecarios. | Evaluar si comprenden los resultados financieros y pueden identificar alternativas convenientes. |
| Inmobiliarias | Disponen de una plataforma para gestionar leads, consultar simulaciones y realizar el seguimiento comercial. | Evaluar si las funcionalidades se ajustan a sus procesos de atención y seguimiento de compradores. |

#### Hallazgos preliminares

A partir de las evaluaciones heurísticas, entrevistas previas y validación To-Be descritas en los capítulos VI y VIII, se identificaron los siguientes aspectos relevantes:

- La precisión monetaria es importante para comparar escenarios hipotecarios.
- El resaltado de valores mínimos debe representar correctamente los escenarios empatados.
- La distribución de información al comparar tres escenarios presenta oportunidades de mejora.
- Los asesores inmobiliarios valoran positivamente la facilidad de navegación y la gestión de leads.
- La información financiera de los compradores resulta útil para orientar el seguimiento comercial.
- Existe interés en retomar el seguimiento de solicitudes previamente descartadas.
- Los asesores inmobiliarios mostraron interés en el acceso desde dispositivos móviles.
- La demostración de la aplicación móvil para compradores recibió una valoración favorable por parte de los asesores entrevistados.

Asimismo, se han incorporado mecanismos de registro de eventos anónimos para complementar las evaluaciones cualitativas mediante información sobre el comportamiento de los usuarios.

#### Justificación de la experimentación

Aunque las funcionalidades implementadas permiten atender las principales necesidades identificadas durante el desarrollo, todavía existen incertidumbres relacionadas con la facilidad de uso, la comprensión de los resultados financieros, la utilidad de las funcionalidades y su contribución a los objetivos de los usuarios.

Por ello, se aplica Experiment-Driven Development (XDPD) para identificar incertidumbres, formular preguntas experimentales, priorizar oportunidades de aprendizaje y diseñar experimentos que permitan obtener evidencia para orientar las siguientes decisiones de desarrollo.

### **8.1.2. Raw Material: Assumptions, Knowledge Gaps, Ideas, Claims**

A partir del análisis de la situación actual de HipoSim, las entrevistas de validación, las evaluaciones heurísticas y las funcionalidades implementadas, se organizaron las siguientes premisas como punto de partida para el planeamiento experimental.

#### Assumptions (Supuestos)

| ID | Premisa | Segmento objetivo |
|---|---|---|
| AS-01 | Los compradores de primera vivienda pueden completar una simulación hipotecaria sin asistencia especializada. | Compradores |
| AS-02 | Los compradores comprenden mejor sus obligaciones financieras cuando consultan el cronograma de pagos. | Compradores |
| AS-03 | La comparación de escenarios hipotecarios facilita la identificación de alternativas de financiamiento convenientes. | Compradores |
| AS-04 | Los compradores consideran útil descargar un reporte PDF para revisar o compartir los resultados de una simulación. | Compradores |
| AS-05 | Los asesores inmobiliarios pueden gestionar y realizar el seguimiento de potenciales compradores utilizando HipoSim. | Inmobiliarias |
| AS-06 | El periodo de gracia ayuda a los compradores cuyas primeras cuotas no caben en su presupuesto. | Compradores |
| AS-07 | Una decisión hipotecaria toma varias sesiones, y guardar escenarios hace que el comprador vuelva a la aplicación (hipótesis H4 del Capítulo I). | Compradores |
| AS-08 | Un simulador transparente hace que más compradores busquen contacto después de simular (hipótesis H1 del Capítulo I). | Compradores |

#### Knowledge Gaps (Vacíos de conocimiento)

| ID | Premisa | Segmento objetivo |
|---|---|---|
| KG-01 | Se desconoce qué proporción de compradores logra completar una simulación hipotecaria después de iniciarla. | Compradores |
| KG-02 | Se desconoce si los compradores interpretan correctamente indicadores financieros como la TCEA, el VAN y la TIR. | Compradores |
| KG-03 | No se ha determinado si los compradores identifican correctamente el escenario con menor cuota mensual y menor costo total. | Compradores |
| KG-04 | Se desconoce con qué frecuencia los compradores utilizan la exportación de reportes PDF después de realizar una simulación. | Compradores |
| KG-05 | No se ha determinado cuánto tiempo necesitan los asesores inmobiliarios para consultar y actualizar una solicitud. | Inmobiliarias |

#### Ideas (Ideas de mejora)

| ID | Premisa | Segmento objetivo |
|---|---|---|
| ID-01 | Incorporar explicaciones breves de los indicadores financieros para facilitar su comprensión. | Compradores |
| ID-02 | Mejorar la distribución visual de los importes monetarios al comparar tres escenarios hipotecarios. | Compradores |
| ID-03 | Unificar la precisión monetaria entre la lista de escenarios guardados y la pantalla de comparación. | Compradores |
| ID-04 | Evaluar la incorporación de una opción para retomar el seguimiento de solicitudes previamente descartadas. | Inmobiliarias |
| ID-05 | Evaluar la adaptación de la plataforma de asesores para facilitar su acceso desde dispositivos móviles. | Inmobiliarias |

#### Claims (Afirmaciones)

| ID | Premisa | Segmento objetivo |
|---|---|---|
| CL-01 | HipoSim simplifica el proceso de simulación de créditos hipotecarios para compradores de primera vivienda. | Compradores |
| CL-02 | La presentación del cronograma de pagos permite comprender mejor la distribución del capital y los intereses. | Compradores |
| CL-03 | El resaltado de valores mínimos y la presentación precisa de importes facilitan la comparación de escenarios hipotecarios. | Compradores |
| CL-04 | La exportación de reportes PDF facilita la consulta posterior y el intercambio de información financiera. | Compradores |
| CL-05 | La gestión centralizada de leads facilita el seguimiento comercial de potenciales compradores por parte de los asesores inmobiliarios. | Inmobiliarias |

Las premisas identificadas representan incertidumbres, oportunidades de mejora y afirmaciones que requieren evidencia adicional. Las valoraciones favorables obtenidas durante las entrevistas constituyen evidencia cualitativa preliminar, pero no permiten generalizar los resultados a todos los usuarios de HipoSim.

Estas premisas serán utilizadas para formular las preguntas experimentales, priorizar el Question Backlog y elaborar las correspondientes tarjetas de experimentos.

### **8.1.3. Experiment-Ready Questions**

A partir de las premisas identificadas en la sección Raw Material, se formularon preguntas experimentales orientadas a reducir las incertidumbres relacionadas con la usabilidad, comprensión financiera y utilidad de las funcionalidades de HipoSim.

Las preguntas se plantearon considerando los segmentos objetivo, las funcionalidades implementadas y la posibilidad de obtener evidencia mediante pruebas con usuarios, entrevistas de validación y registros de eventos de uso.

#### Preguntas experimentales principales

| ID | Experiment-Ready Question | Raw Material relacionado | Segmento objetivo | Evidencia requerida |
|---|---|---|---|---|
| ERQ-01 | ¿Qué proporción de compradores de primera vivienda logra completar una simulación hipotecaria sin asistencia? | AS-01, KG-01, CL-01 | Compradores | Simulaciones iniciadas y completadas, observación de usuarios y dificultades identificadas. |
| ERQ-02 | ¿En qué medida los compradores comprenden la distribución del capital, los intereses y los indicadores financieros presentados en HipoSim? | AS-02, KG-02, ID-01, CL-02 | Compradores | Respuestas correctas a preguntas de comprensión financiera y consulta del cronograma de pagos. |
| ERQ-03 | ¿Qué proporción de compradores identifica correctamente los escenarios con menor cuota mensual y menor costo total utilizando la funcionalidad de comparación? | AS-03, KG-03, CL-03 | Compradores | Resultados de tareas de comparación, respuestas correctas y dificultades observadas. |
| ERQ-04 | ¿En qué proporción de sesiones móviles con simulaciones completadas se exporta posteriormente un reporte PDF y qué utilidad le atribuyen los compradores? | AS-04, KG-04, CL-04 | Compradores | Eventos de exportación de PDF y valoraciones de los participantes. |
| ERQ-05 | ¿Con qué nivel de éxito y en cuánto tiempo los asesores inmobiliarios pueden consultar y actualizar solicitudes de potenciales compradores utilizando HipoSim? | AS-05, KG-05, CL-05 | Inmobiliarias | Tareas completadas, tiempo de ejecución, errores y valoraciones de los asesores. |

#### Preguntas experimentales complementarias

| ID | Experiment-Ready Question | Raw Material relacionado | Segmento objetivo | Evidencia requerida |
|---|---|---|---|---|
| ERQ-06 | ¿Una distribución visual mejorada de los importes facilita la lectura y comparación de tres escenarios hipotecarios? | ID-02 | Compradores | Comparación de tiempos, errores de interpretación y percepción de legibilidad entre alternativas de diseño. |
| ERQ-07 | ¿La presentación de importes con la misma precisión monetaria en todas las pantallas reduce las inconsistencias percibidas por los compradores? | ID-03 | Compradores | Errores de interpretación y valoraciones de consistencia antes y después de la mejora. |
| ERQ-08 | ¿La posibilidad de reactivar solicitudes descartadas facilita el seguimiento comercial de los asesores inmobiliarios? | ID-04 | Inmobiliarias | Pruebas con prototipos y valoraciones sobre la utilidad de la reactivación de solicitudes. |
| ERQ-09 | ¿Una interfaz adaptada a dispositivos móviles facilita la consulta y el seguimiento de solicitudes por parte de los asesores inmobiliarios? | ID-05 | Inmobiliarias | Pruebas de navegación móvil, tareas completadas y percepción de facilidad de uso. |
| ERQ-10 | ¿Qué proporción de las simulaciones completadas usa periodo de gracia, y las simulaciones con gracia terminan más veces en un envío a una inmobiliaria? | AS-06 | Compradores | Propiedades `graceType` y `graceMonths` de los eventos `simulation_completed` y `lead_sent`. |
| ERQ-11 | ¿Qué proporción de las sesiones móviles con una simulación completada guarda un escenario, y los compradores con escenarios vuelven en días distintos? | AS-07 | Compradores | Eventos `simulation_completed` y `scenario_saved`, y fechas de los escenarios guardados por Comprador en la API. |
| ERQ-12 | ¿Qué proporción de las sesiones con una simulación completada termina en un mensaje de contacto en el Landing Page o en un envío consentido a una inmobiliaria en la aplicación? | AS-08 | Compradores | Eventos `simulation_completed`, `contact_message_sent` y `lead_sent` por sesión. |

Las preguntas principales se relacionan con funcionalidades implementadas y permiten evaluar el estado actual del producto. Las preguntas complementarias exploran oportunidades de mejora identificadas durante las evaluaciones heurísticas y las entrevistas de validación.

Las entrevistas realizadas a los asesores inmobiliarios proporcionan evidencia cualitativa preliminar para ERQ-05, ERQ-08 y ERQ-09. Sin embargo, será necesario realizar mediciones adicionales para responder completamente estas preguntas.

Las preguntas formuladas se incorporaron al Question Backlog y se priorizaron considerando su relevancia para los segmentos objetivo, el riesgo asociado y su impacto potencial sobre el producto.

**Indicadores secundarios para futuras iteraciones.** El planteamiento inicial del AV2 incluía mediciones complementarias por comportamiento que no sustituyen las doce ERQ ni su priorización por confianza, riesgo, impacto e interés. Se conservan como propuestas exploratorias, sin resultados acreditados ni nuevas tarjetas en esta entrega.

| Pregunta complementaria del AV2 | Vinculación actual | Medición propuesta |
|---|---|---|
| ¿Cuánto tarda el visitante hasta completar su primera simulación? | E01 | Mediana del tiempo entre `page_viewed` o `app_opened` y el primer `simulation_completed` de la sesión. |
| ¿Las sesiones con dos o más escenarios guardados completan más simulaciones? ¿Las que comparan envían más leads? | E03, E06, E12 | Media de simulaciones completadas por sesión, según número de escenarios guardados; proporción de sesiones con envío posterior a la comparación. |
| ¿Con qué frecuencia se abre el cronograma completo? | E02 | Sesiones con `schedule_opened` posterior a la simulación / sesiones con simulación completada, por producto. |
| ¿La finalización difiere entre sesiones del Landing Page en inglés y español? | E01 | Finalización por idioma; registrar el idioma vigente en el inicio de la simulación y separar sesiones mixtas si no pueden clasificarse. |
| ¿Qué cuota inicial eligen los compradores y con qué frecuencia aplican el bono? | E01 | Mediana y distribución de `downPaymentPercent`; proporción con `goodPayerBonus` aplicado. |

#### Clasificación de las preguntas experimentales

De acuerdo con XDPD, las preguntas experimentales se clasifican en dos tipos:

- **Belief-led Questions:** preguntas orientadas a contrastar creencias, suposiciones o afirmaciones previamente identificadas sobre el producto y sus usuarios.
- **Exploratory Questions:** preguntas orientadas a obtener conocimiento sobre aspectos cuyo comportamiento todavía se desconoce, sin establecer necesariamente una hipótesis inicial.

| ID | Tipo de pregunta | Justificación |
|---|---|---|
| ERQ-01 | Belief-led | Contrasta la creencia de que los compradores pueden completar una simulación sin asistencia. |
| ERQ-02 | Belief-led | Contrasta la creencia de que la información financiera facilita la comprensión del crédito. |
| ERQ-03 | Belief-led | Contrasta la creencia de que la comparación de escenarios facilita la identificación de alternativas convenientes. |
| ERQ-04 | Exploratory | Busca conocer la frecuencia de exportación y los motivos de uso de los reportes PDF. |
| ERQ-05 | Belief-led | Contrasta la creencia de que HipoSim facilita la gestión de solicitudes inmobiliarias. |
| ERQ-06 | Belief-led | Contrasta la premisa de que una distribución visual diferente mejora la legibilidad. |
| ERQ-07 | Belief-led | Contrasta la premisa de que una precisión monetaria uniforme reduce inconsistencias percibidas. |
| ERQ-08 | Belief-led | Contrasta la premisa de que retomar solicitudes descartadas aporta valor al seguimiento comercial. |
| ERQ-09 | Belief-led | Contrasta la premisa de que el acceso móvil facilita el seguimiento comercial. |
| ERQ-10 | Belief-led | Contrasta la premisa de que la gracia es útil para el comprador y no lo aleja del contacto con una inmobiliaria. |
| ERQ-11 | Belief-led | Contrasta la hipótesis H4 de que guardar escenarios favorece el retorno. |
| ERQ-12 | Belief-led | Contrasta la hipótesis H1 de que el simulador lleva a buscar contacto. |

#### Aplicación de la técnica 5W1H

Para delimitar las preguntas experimentales se consideran los siguientes elementos:

| Elemento | Aplicación en HipoSim |
|---|---|
| Who (Quién) | Compradores de primera vivienda y asesores inmobiliarios. |
| What (Qué) | Usabilidad, comprensión financiera y utilidad de las funcionalidades. |
| Where (Dónde) | Landing Page, aplicación móvil y aplicación web. |
| When (Cuándo) | Durante la realización de tareas y el periodo de experimentación. |
| Why (Por qué) | Reducir incertidumbres y orientar las decisiones de desarrollo. |
| How (Cómo) | Mediante observación, pruebas con usuarios, entrevistas y registros de eventos anónimos. |

Esta clasificación permite distinguir las preguntas que requieren formular hipótesis de aquellas cuya finalidad principal es obtener conocimiento exploratorio.


### **8.1.4. Question Backlog**

El Question Backlog de HipoSim reúne las preguntas experimentales identificadas durante la fase de planeamiento. Su finalidad es priorizar las oportunidades de aprendizaje considerando la importancia de obtener evidencia antes de tomar decisiones sobre el producto.

A diferencia del Product Backlog, este artefacto organiza preguntas e incertidumbres que requieren investigación, en lugar de funcionalidades pendientes de implementación.

#### Criterios de priorización

Para establecer el orden de las preguntas experimentales se utilizan cuatro criterios:

- **Confidence (C):** nivel de confianza actual en el conocimiento o las creencias relacionadas con la pregunta.
- **Risk (R):** consecuencias negativas que podrían producirse si las premisas relacionadas con la pregunta fueran incorrectas.
- **Impact (IM):** impacto potencial de responder la pregunta sobre los usuarios y los objetivos del producto.
- **Interest (IN):** relevancia e interés de obtener la respuesta para los usuarios y stakeholders.

Para HipoSim se propone una escala de valoración del 1 al 5.

| Puntuación | Confidence | Risk | Impact | Interest |
|---|---|---|---|---|
| 1 | Muy baja | Muy bajo | Muy bajo | Muy bajo |
| 2 | Baja | Bajo | Bajo | Bajo |
| 3 | Moderada | Moderado | Moderado | Moderado |
| 4 | Alta | Alto | Alto | Alto |
| 5 | Muy alta | Muy alto | Muy alto | Muy alto |

Con la finalidad de priorizar las preguntas que presentan mayor necesidad de aprendizaje, se utiliza la siguiente expresión:

**Total Score = (6 - C) + R + IM + IN**

La confianza se incorpora de forma inversa, de modo que las preguntas con menor confianza inicial reciban mayor prioridad de investigación.

| Total Score | Prioridad |
|---|---|
| 17 - 20 | Alta |
| 12 - 16 | Media |
| 4 - 11 | Baja |

En caso de empate, se prioriza la pregunta que presenta mayor riesgo. Si el empate persiste, se considera el impacto potencial y posteriormente el interés. Si todos estos criterios coinciden, se consideran las dependencias entre las preguntas.

#### Question Backlog priorizado

| Orden | ID | Pregunta experimental resumida | Why | C | R | IM | IN | Total | Prioridad |
|---|---|---|---|---|---|---|---|---|---|
| 1 | ERQ-01 | ¿Los compradores completan una simulación sin asistencia? | La simulación constituye el núcleo de la propuesta de valor. | 2 | 5 | 5 | 5 | 19 | Alta |
| 2 | ERQ-03 | ¿Los compradores identifican correctamente las alternativas hipotecarias de menor costo? | Una interpretación incorrecta puede afectar las decisiones financieras. | 2 | 5 | 5 | 5 | 19 | Alta |
| 3 | ERQ-05 | ¿Los asesores gestionan eficientemente las solicitudes? | La gestión comercial constituye la propuesta de valor para las inmobiliarias. | 3 | 5 | 5 | 5 | 18 | Alta |
| 4 | ERQ-02 | ¿Los compradores comprenden el cronograma y los indicadores financieros? | La comprensión financiera es fundamental para evaluar un crédito. | 2 | 5 | 5 | 4 | 18 | Alta |
| 5 | ERQ-04 | ¿Los compradores utilizan y consideran útiles los reportes PDF? | Permite determinar la relevancia de conservar los resultados financieros. | 1 | 3 | 4 | 5 | 17 | Alta |
| 6 | ERQ-12 | ¿Las simulaciones completadas terminan en contacto? | Valida la hipótesis H1 de conversión del Capítulo I. | 3 | 4 | 5 | 4 | 16 | Media |
| 7 | ERQ-11 | ¿Los compradores guardan escenarios y vuelven a la aplicación? | Valida la hipótesis H4 de retención del Capítulo I. | 2 | 4 | 4 | 4 | 16 | Media |
| 8 | ERQ-06 | ¿Una mejor distribución visual facilita la comparación de tres escenarios? | Permite evaluar oportunidades de mejora en la legibilidad. | 3 | 3 | 4 | 4 | 14 | Media |
| 9 | ERQ-07 | ¿La precisión monetaria uniforme reduce inconsistencias percibidas? | Busca mejorar la consistencia de la información financiera. | 4 | 3 | 4 | 4 | 13 | Media |
| 10 | ERQ-10 | ¿Se usa el periodo de gracia y cómo se relaciona con el envío a inmobiliarias? | Permite decidir si la gracia merece más protagonismo en el formulario. | 2 | 3 | 3 | 3 | 13 | Media |
| 11 | ERQ-08 | ¿La reactivación de solicitudes descartadas mejora el seguimiento comercial? | Permite evaluar una necesidad identificada durante las entrevistas. | 2 | 2 | 3 | 4 | 13 | Media |
| 12 | ERQ-09 | ¿Una interfaz móvil facilita la gestión de solicitudes por parte de los asesores? | Permite conocer el valor de acceder a la plataforma desde dispositivos móviles. | 2 | 2 | 3 | 3 | 12 | Media |

#### Justificación de la priorización

Las preguntas ERQ-01, ERQ-02 y ERQ-03 presentan niveles elevados de riesgo e impacto debido a su relación con la evaluación de créditos hipotecarios y la comprensión de las condiciones financieras.

Las preguntas ERQ-01 y ERQ-03 presentan la misma puntuación. Se establece inicialmente ERQ-01 como primera pregunta debido a que completar una simulación constituye un requisito previo para comparar escenarios hipotecarios.

Ante el empate de ERQ-05 y ERQ-02, se prioriza ERQ-05 por su mayor interés, dado que ambas presentan el mismo riesgo e impacto.

La pregunta ERQ-05 presenta una confianza inicial moderada debido a las valoraciones favorables obtenidas durante las entrevistas con asesores inmobiliarios. Sin embargo, todavía se requiere evidencia cuantitativa sobre la ejecución de tareas.

La pregunta ERQ-04 presenta una confianza inicial muy baja debido a que no se dispone de resultados suficientes sobre la frecuencia de uso de los reportes PDF. Su carácter exploratorio permite obtener información que contribuya a orientar futuras decisiones.

Las preguntas ERQ-12 y ERQ-11 presentan la misma puntuación y el mismo riesgo. Se prioriza ERQ-12 por su mayor impacto, ya que mide directamente la conversión hacia las inmobiliarias, de la que depende la propuesta de valor para el segundo segmento. Entre las preguntas con puntuación 13, ERQ-07 y ERQ-10 presentan mayor riesgo que ERQ-08; entre ambas, ERQ-07 se ubica primero por su mayor impacto.

Las preguntas complementarias mantienen prioridad media de acuerdo con su puntuación inicial. ERQ-11 se aborda en esta iteración mediante E06; las demás cuentan con tarjetas de experimento (E07 a E12) diseñadas en esta entrega, cuya ejecución se programa para la siguiente iteración de experimentación.

#### Estructura del Question Backlog

El Question Backlog de HipoSim se organiza considerando dos perspectivas complementarias:

- **Broad Question Backlog:** comprende las doce preguntas experimentales, permitiendo mantener una visión amplia de las incertidumbres y oportunidades de aprendizaje relacionadas con ambos segmentos objetivo.
- **Deep Question Backlog:** desarrolla las doce preguntas en tarjetas de experimento, con sus hipótesis, medidas, condiciones y métodos de evaluación. Las seis tarjetas de esta iteración (E01 a E06) corresponden a las preguntas de prioridad alta y a ERQ-11; las seis restantes (E07 a E12) quedan diseñadas para la siguiente iteración.

#### Preguntas seleccionadas para experimentación

| Experiment ID | Question ID | Funcionalidad evaluada | Total Score | Prioridad | Iteración |
|---|---|---|---|---|---|
| E01 | ERQ-01 | Simulación hipotecaria | 19 | Alta | Actual |
| E02 | ERQ-02 | Comprensión financiera | 18 | Alta | Actual |
| E03 | ERQ-03 | Comparación de escenarios hipotecarios | 19 | Alta | Actual |
| E04 | ERQ-04 | Exportación de reportes PDF | 17 | Alta | Actual |
| E05 | ERQ-05 | Gestión de leads inmobiliarios | 18 | Alta | Actual |
| E06 | ERQ-11 | Guardado de escenarios y retorno | 16 | Media | Actual |
| E07 | ERQ-06 | Distribución visual de la comparación de escenarios | 14 | Media | Siguiente |
| E08 | ERQ-07 | Precisión monetaria uniforme | 13 | Media | Siguiente |
| E09 | ERQ-08 | Reactivación de solicitudes descartadas | 13 | Media | Siguiente |
| E10 | ERQ-09 | Gestión de solicitudes desde el móvil | 12 | Media | Siguiente |
| E11 | ERQ-10 | Periodo de gracia y envío a inmobiliarias | 13 | Media | Siguiente |
| E12 | ERQ-12 | Conversión de la simulación a contacto | 16 | Media | Siguiente |

Los experimentos E07 a E12 se numeran a continuación de E06 siguiendo el orden de sus preguntas en 8.1.3. En la siguiente iteración se ejecutan según el orden del Question Backlog: E12, E07, E08, E11, E09 y E10. E11 y E12 utilizan los eventos que ya se registran como indicadores de seguimiento (8.2.7), por lo que pueden analizarse en cuanto exista un periodo de medición con datos elegibles.

La valoración de esta tabla corresponde a la priorización inicial basada en los conocimientos disponibles durante la planificación experimental. Las puntuaciones no representan resultados obtenidos mediante mediciones con usuarios.

Después de ejecutar los experimentos, el Question Backlog deberá actualizarse considerando la evidencia recopilada y los nuevos aprendizajes. Esta actualización será documentada en la sección 8.4.2. Re-scored and Re-prioritized Question Backlog.

### **8.1.5. Experiment Cards**

Las tarjetas de experimentos permiten estructurar las doce preguntas del Question Backlog y establecer los elementos necesarios para obtener evidencia que contribuya a la toma de decisiones sobre HipoSim.

Cada tarjeta presenta un lado frontal, que contiene la pregunta experimental, su motivación, la hipótesis y la Simplest Useful Thing (SUT), y un lado posterior, que establece las medidas, condiciones y escala del experimento.

Las hipótesis, condiciones y criterios de éxito establecidos corresponden a propuestas iniciales que serán desarrolladas durante la fase de Experiment Design. Las tarjetas E01 a E06 corresponden a esta iteración; las tarjetas E07 a E12 se diseñan para la siguiente.

#### Experiment Card E01: Simulación hipotecaria

**Lado frontal**

| Campo | Descripción |
|---|---|
| Experiment ID | E01 |
| Question ID | ERQ-01 |
| Question Type | Belief-led |
| Segmento objetivo | Compradores de primera vivienda |
| Question | ¿Qué proporción de compradores logra completar una simulación hipotecaria sin asistencia? |
| Why | La simulación hipotecaria constituye la funcionalidad principal de HipoSim. Es necesario determinar si los compradores pueden utilizarla sin depender de conocimientos financieros avanzados o asistencia especializada. |
| Hypothesis | Al menos el 80 % de los compradores participantes completará una simulación hipotecaria sin asistencia. |
| What (SUT) | Utilizar el formulario de simulación hipotecaria implementado en HipoSim y solicitar a los participantes que generen una simulación con datos de referencia. |

**Lado posterior**

| Campo | Descripción |
|---|---|
| Measures | Tasa de finalización, tiempo de ejecución, errores y solicitudes de ayuda. |
| Conditions | Los participantes recibirán los mismos datos de referencia y deberán completar la simulación sin instrucciones sobre el uso de la interfaz. |
| Scale | Prueba piloto propuesta con cinco compradores de primera vivienda. |
| Success Criteria | Al menos cuatro de los cinco participantes completan correctamente la simulación sin asistencia. |
| Evidence | Registro de observaciones y eventos simulation_started y simulation_completed, cuando estén disponibles. |


<div style="page-break-after: always;"></div>

#### Experiment Card E02: Comprensión financiera

**Lado frontal**

| Campo | Descripción |
|---|---|
| Experiment ID | E02 |
| Question ID | ERQ-02 |
| Question Type | Belief-led |
| Segmento objetivo | Compradores de primera vivienda |
| Question | ¿En qué medida los compradores comprenden la distribución del capital, los intereses y los indicadores financieros presentados en HipoSim? |
| Why | Presentar resultados financieros no garantiza que los compradores comprendan sus obligaciones económicas. Es necesario evaluar si la información permite interpretar correctamente las condiciones del crédito hipotecario. |
| Hypothesis | Al menos el 80 % de los participantes responderá correctamente al menos cinco de seis preguntas de comprensión financiera después de consultar los resultados y el cronograma de pagos. |
| What (SUT) | Utilizar la pantalla de resultados y el cronograma de pagos de una simulación hipotecaria previamente definida. |

**Lado posterior**

| Campo | Descripción |
|---|---|
| Measures | Número de respuestas correctas, porcentaje de participantes que alcanza el criterio de comprensión y dificultades identificadas. |
| Conditions | Todos los participantes consultarán la misma simulación y responderán seis preguntas sobre amortización, intereses, TCEA, VAN, TIR y costo total, sin recibir explicaciones adicionales durante la evaluación. |
| Scale | Prueba piloto propuesta con cinco compradores de primera vivienda. |
| Success Criteria | Al menos cuatro de los cinco participantes responden correctamente cinco o más de las seis preguntas. |
| Evidence | Cuestionarios de comprensión, registro de observaciones y evento schedule_opened, cuando esté disponible. |


<div style="page-break-after: always;"></div>

#### Experiment Card E03: Comparación de escenarios hipotecarios

**Lado frontal**

| Campo | Descripción |
|---|---|
| Experiment ID | E03 |
| Question ID | ERQ-03 |
| Question Type | Belief-led |
| Segmento objetivo | Compradores de primera vivienda |
| Question | ¿Qué proporción de compradores identifica correctamente los escenarios con menor cuota mensual y menor costo total utilizando la funcionalidad de comparación? |
| Why | Los compradores necesitan comparar alternativas de financiamiento antes de tomar una decisión. La identificación incorrecta de los valores mínimos podría generar interpretaciones equivocadas sobre las condiciones del crédito. |
| Hypothesis | Al menos el 80 % de los participantes identificará correctamente los escenarios con menor cuota mensual y menor costo total. |
| What (SUT) | Utilizar la pantalla de comparación de escenarios hipotecarios implementada en la aplicación móvil de HipoSim. |

**Lado posterior**

| Campo | Descripción |
|---|---|
| Measures | Tasa de respuestas correctas, tiempo de comparación, errores de interpretación y percepción de facilidad de uso. |
| Conditions | Los participantes compararán dos y tres escenarios previamente definidos. Se incluirán casos donde la menor cuota y el menor costo total correspondan a diferentes escenarios, así como casos con valores mínimos empatados. |
| Scale | Prueba piloto propuesta con cinco compradores de primera vivienda. |
| Success Criteria | Al menos cuatro participantes identifican correctamente ambas alternativas y reconocen los empates cuando se presentan. |
| Evidence | Registro de respuestas, capturas de la comparación, observaciones y evento scenarios_compared, cuando esté disponible. |


<div style="page-break-after: always;"></div>

#### Experiment Card E04: Exportación de reportes PDF

**Lado frontal**

| Campo | Descripción |
|---|---|
| Experiment ID | E04 |
| Question ID | ERQ-04 |
| Question Type | Exploratory |
| Segmento objetivo | Compradores de primera vivienda |
| Question | ¿En qué proporción de sesiones móviles con simulaciones completadas se exporta posteriormente un reporte PDF y qué utilidad le atribuyen los compradores? |
| Why | Es necesario conocer si los compradores consideran relevante conservar o compartir los resultados financieros fuera de la aplicación. |
| Hypothesis | No aplica inicialmente, debido al carácter exploratorio de la pregunta. |
| What (SUT) | Utilizar la funcionalidad de exportación de reportes PDF disponible en la aplicación móvil de HipoSim. |

**Lado posterior**

| Campo | Descripción |
|---|---|
| Measures | Proporción de sesiones móviles con al menos una exportación de PDF posterior a una simulación completada en la misma sesión, respecto al total de sesiones móviles con simulaciones completadas durante el periodo experimental. Se registrarán también los motivos de uso y la valoración de utilidad de los participantes. Las sesiones no equivalen necesariamente a personas únicas. |
| Conditions | Los participantes realizarán una simulación y podrán explorar libremente los resultados. No se les solicitará explícitamente descargar el PDF durante la medición de uso espontáneo. Posteriormente se consultará su percepción sobre la funcionalidad. |
| Scale | Prueba piloto propuesta con cinco compradores de primera vivienda y registros anónimos de uso disponibles durante el periodo experimental. |
| Success Criteria | Obtener evidencia suficiente para describir la frecuencia de exportación y los principales motivos de uso o desuso. |
| Evidence | Eventos simulation_completed y pdf_exported, entrevistas breves y registros de observación. |


<div style="page-break-after: always;"></div>

#### Experiment Card E05: Gestión de leads inmobiliarios

**Lado frontal**

| Campo | Descripción |
|---|---|
| Experiment ID | E05 |
| Question ID | ERQ-05 |
| Question Type | Belief-led |
| Segmento objetivo | Asesores inmobiliarios |
| Question | ¿Con qué nivel de éxito y en cuánto tiempo los asesores inmobiliarios pueden consultar y actualizar solicitudes de potenciales compradores utilizando HipoSim? |
| Why | La gestión de leads constituye una funcionalidad fundamental para las inmobiliarias. Es necesario determinar si la plataforma facilita la consulta de solicitudes y el seguimiento comercial de los compradores. |
| Hypothesis | Los dos asesores de la prueba piloto podrán consultar y actualizar una solicitud correctamente en un tiempo máximo de tres minutos por participante, sin asistencia. |
| What (SUT) | Utilizar el dashboard, la bandeja de leads, la ficha de una solicitud y la funcionalidad de actualización de estados implementados en HipoSim. |

**Lado posterior**

| Campo | Descripción |
|---|---|
| Measures | Tasa de finalización de tareas, tiempo de ejecución, número de errores, solicitudes de ayuda y percepción de facilidad de uso. |
| Conditions | Los participantes recibirán una solicitud de referencia con datos ficticios y deberán localizarla, consultar su información financiera y actualizar su estado sin asistencia durante la tarea. |
| Scale | Prueba piloto propuesta con dos asesores inmobiliarios. |
| Success Criteria | Ambos participantes completan correctamente las tareas de consulta y actualización en un máximo de tres minutos por participante. |
| Evidence | Registro de observaciones, tiempos de ejecución, capturas y entrevistas de validación. |


<div style="page-break-after: always;"></div>

#### Experiment Card E06: Guardado de escenarios y retorno

**Lado frontal**

| Campo | Descripción |
|---|---|
| Experiment ID | E06 |
| Question ID | ERQ-11 |
| Question Type | Belief-led |
| Segmento objetivo | Compradores de primera vivienda |
| Question | ¿Qué proporción de las sesiones móviles con una simulación completada guarda un escenario, y los compradores con escenarios vuelven en días distintos? |
| Why | La hipótesis H4 del Capítulo I sostiene que una decisión hipotecaria se toma en varias sesiones. Si los compradores no guardan escenarios ni vuelven, el historial no aporta retención y conviene replantearlo. |
| Hypothesis | Al menos el 25 % de las sesiones móviles con una simulación completada guarda un escenario, y al menos el 20 % de los compradores con escenarios los guarda en dos o más días distintos. |
| What (SUT) | Utilizar el botón Guardar escenario de la pantalla de resultados y la pantalla Mis escenarios de la aplicación móvil. |

**Lado posterior**

| Campo | Descripción |
|---|---|
| Measures | Sesiones con `scenario_saved` respecto a las sesiones con `simulation_completed`, y número de días distintos con escenarios guardados por Comprador. |
| Conditions | Uso libre de la versión distribuida por Firebase App Distribution. No se pide a los participantes que guarden escenarios: se mide el uso espontáneo. Las cuentas de demostración y las sesiones del equipo se excluyen. |
| Scale | Sesiones móviles registradas durante dos semanas, con un mínimo de 15 sesiones con simulación completada. |
| Success Criteria | Se cumplen los dos umbrales de la hipótesis. |
| Evidence | Eventos `simulation_completed` y `scenario_saved`, y fechas de creación de la tabla `scenarios`. |


<div style="page-break-after: always;"></div>

#### Experiment Card E07: Distribución visual de la comparación de escenarios

**Lado frontal**

| Campo | Descripción |
|---|---|
| Experiment ID | E07 |
| Question ID | ERQ-06 |
| Question Type | Belief-led |
| Segmento objetivo | Compradores de primera vivienda |
| Question | ¿Una distribución visual mejorada de los importes facilita la lectura y comparación de tres escenarios hipotecarios? |
| Why | La evaluación heurística del Capítulo VI (problema #3) identificó que, al comparar tres escenarios, los importes extensos ocupan varias líneas por el ancho de las columnas. La corrección H-10 ya se integró y se comprobó visualmente en emulador (6.4.2.4); falta comprobar con usuarios si reduce el esfuerzo de lectura sin introducir errores de interpretación. |
| Hypothesis | Con la distribución corregida, el tiempo medio para identificar el escenario de menor cuota mensual y el de menor costo total entre tres escenarios se reduce al menos en 20 % respecto de la distribución anterior a H-10, sin aumentar los errores y con legibilidad promedio de 4 o más en una escala de 1 a 5. |
| What (SUT) | Dos versiones de referencia de la pantalla de comparación con los mismos tres escenarios: la distribución anterior a H-10 y la distribución corregida con ancho mínimo adaptable, importes en una sola línea y desplazamiento horizontal. |

**Lado posterior**

| Campo | Descripción |
|---|---|
| Measures | Tiempo para identificar los escenarios de menor cuota mensual y menor costo total con cada distribución, número de respuestas incorrectas y legibilidad percibida en una escala de 1 a 5. |
| Conditions | Cada participante evalúa ambas distribuciones con dos conjuntos de escenarios de dificultad equivalente. El orden de las distribuciones se alterna entre participantes para controlar el efecto de aprendizaje. No se explica la interfaz durante la tarea. Se ejecuta en el ambiente local, después de E03 y en sesiones distintas de E08. |
| Scale | Prueba piloto propuesta con cinco compradores de primera vivienda, con diseño intra-sujeto. |
| Success Criteria | El tiempo medio con la distribución corregida es al menos 20 % menor que con la anterior a H-10, el número de respuestas incorrectas no supera al de la versión anterior y la legibilidad promedio es de 4 o más. |
| Evidence | Registro de tiempos y respuestas, capturas de ambos prototipos y cuestionario de legibilidad. |


<div style="page-break-after: always;"></div>

#### Experiment Card E08: Precisión monetaria uniforme

**Lado frontal**

| Campo | Descripción |
|---|---|
| Experiment ID | E08 |
| Question ID | ERQ-07 |
| Question Type | Belief-led |
| Segmento objetivo | Compradores de primera vivienda |
| Question | ¿La presentación de importes con la misma precisión monetaria en todas las pantallas reduce las inconsistencias percibidas por los compradores? |
| Why | El hallazgo H-09 documenta diferencias de precisión entre pantallas. Según 6.4.2.4, se incorporaron correcciones de formato, pero «Total a pagar» en las tarjetas de Escenarios sigue sin decimales. Esta diferencia puede llevar al comprador a pensar que una misma cifra cambió entre pantallas y reducir su confianza en los resultados financieros. |
| Hypothesis | Con la precisión monetaria unificada, menos participantes perciben diferencias entre las cifras de un mismo escenario que con la versión actual: como máximo uno de cinco, con una consistencia percibida promedio de 4 o más en una escala de 1 a 5. |
| What (SUT) | Una versión de prueba de la aplicación (variante `demo`) que completa la corrección H-09 y utiliza el mismo formato monetario de dos decimales en Mis escenarios y la comparación, contrastada con la versión parcialmente corregida. |

**Lado posterior**

| Campo | Descripción |
|---|---|
| Measures | Participantes que reportan diferencias entre las cifras de un mismo escenario en Mis escenarios y en la comparación, respuestas a preguntas de verificación de cifras y consistencia percibida en una escala de 1 a 5. |
| Conditions | Cada participante revisa los mismos escenarios en la versión actual y en la versión unificada, en orden alternado. En cada versión indica la cuota mensual y el costo total de un escenario en ambas pantallas y si considera que las cifras coinciden. Se ejecuta en el ambiente local y en sesiones distintas de E07. |
| Scale | Prueba piloto propuesta con cinco compradores de primera vivienda, con diseño intra-sujeto. |
| Success Criteria | Con la versión unificada, como máximo un participante percibe diferencias, menos que con la versión actual, y la consistencia percibida promedio es de 4 o más. |
| Evidence | Respuestas de verificación, observaciones, capturas de ambas versiones y cuestionario de consistencia. |


<div style="page-break-after: always;"></div>

#### Experiment Card E09: Reactivación de solicitudes descartadas

**Lado frontal**

| Campo | Descripción |
|---|---|
| Experiment ID | E09 |
| Question ID | ERQ-08 |
| Question Type | Belief-led |
| Segmento objetivo | Asesores inmobiliarios |
| Question | ¿La posibilidad de reactivar solicitudes descartadas facilita el seguimiento comercial de los asesores inmobiliarios? |
| Why | En la entrevista de validación del Capítulo VI, Selene Carhuayo destacó la importancia de retomar el contacto con compradores previamente descartados. Hoy el estado `Discarded` funciona como un cierre: un comprador que desistió por no contar con la cuota inicial puede volver a calificar meses después, y el asesor no dispone de una acción explícita para retomar su seguimiento conservando el historial. |
| Hypothesis | Al menos dos de tres asesores reactivan una solicitud descartada sin asistencia en un minuto o menos y califican la utilidad de la función con 4 o más en una escala de 1 a 5. |
| What (SUT) | Un prototipo navegable de la ficha del lead con la acción «Reactivar seguimiento», que devuelve la solicitud al estado `InContact`, solicita una nota con el motivo y conserva el historial de estados. La API no se modifica antes de obtener evidencia. |

**Lado posterior**

| Campo | Descripción |
|---|---|
| Measures | Tasa de finalización de la tarea, tiempo de ejecución, solicitudes de ayuda, utilidad percibida en una escala de 1 a 5 y situaciones de uso mencionadas por los asesores. |
| Conditions | Cada asesor recibe una solicitud ficticia en estado descartado y la indicación de retomar su seguimiento, sin explicación sobre la ubicación de la acción. Al terminar, describe en qué casos utilizaría la función. Se ejecuta en el ambiente local. |
| Scale | Prueba piloto propuesta con tres asesores inmobiliarios. |
| Success Criteria | Al menos dos de los tres asesores completan la reactivación sin asistencia en un minuto o menos y califican la utilidad con 4 o más. |
| Evidence | Registro de observaciones, tiempos de ejecución, capturas del prototipo y respuestas de la entrevista breve. |


<div style="page-break-after: always;"></div>

#### Experiment Card E10: Gestión de solicitudes desde el móvil

**Lado frontal**

| Campo | Descripción |
|---|---|
| Experiment ID | E10 |
| Question ID | ERQ-09 |
| Question Type | Belief-led |
| Segmento objetivo | Asesores inmobiliarios |
| Question | ¿Una interfaz adaptada a dispositivos móviles facilita la consulta y el seguimiento de solicitudes por parte de los asesores inmobiliarios? |
| Why | Las entrevistas del Capítulo II muestran que los asesores gestionan a sus clientes principalmente desde el celular y por WhatsApp, y en la validación del Capítulo VI Selene Carhuayo mostró interés en el acceso móvil. Es necesario saber si el portal responsivo actual basta para trabajar desde el teléfono o si se requiere una adaptación específica. |
| Hypothesis | Al menos dos de tres asesores completan desde un smartphone la consulta y la actualización de una solicitud en tres minutos o menos sin asistencia, y califican la facilidad de uso móvil con 4 o más en una escala de 1 a 5. |
| What (SUT) | El portal web del asesor ejecutado en el ambiente local y abierto desde el navegador del smartphone de cada participante, sin desarrollar una aplicación nativa. |

**Lado posterior**

| Campo | Descripción |
|---|---|
| Measures | Tasa de finalización, tiempo de ejecución, errores, solicitudes de ayuda, facilidad de uso móvil en una escala de 1 a 5 y pantallas con dificultades (desplazamiento horizontal, controles pequeños o texto truncado). |
| Conditions | Los participantes realizan desde su teléfono las tareas A01 a A03 de E05 (8.3.4.1) con una cuenta de prueba: localizar una solicitud ficticia, consultar su información financiera y actualizar su estado. Se ejecuta después de E05 y, si el participante también realizó E05, con una solicitud distinta. |
| Scale | Prueba piloto propuesta con tres asesores inmobiliarios. |
| Success Criteria | Al menos dos de los tres asesores completan las tareas desde el smartphone en tres minutos o menos sin asistencia y califican la facilidad de uso móvil con 4 o más. |
| Evidence | Registro de observaciones, tiempos de ejecución, capturas de la pantalla del teléfono y entrevista breve. |


<div style="page-break-after: always;"></div>

#### Experiment Card E11: Periodo de gracia y envío a inmobiliarias

**Lado frontal**

| Campo | Descripción |
|---|---|
| Experiment ID | E11 |
| Question ID | ERQ-10 |
| Question Type | Belief-led |
| Segmento objetivo | Compradores de primera vivienda |
| Question | ¿Qué proporción de las simulaciones completadas usa periodo de gracia, y las simulaciones con gracia terminan más veces en un envío a una inmobiliaria? |
| Why | El periodo de gracia (US03) se incorporó para los compradores cuyas primeras cuotas no caben en su presupuesto. Si casi nadie lo utiliza, o si las simulaciones con gracia conducen a menos envíos a inmobiliarias, conviene reducir su protagonismo en el formulario; si se usa y acompaña el envío, merece mayor visibilidad. |
| Hypothesis | Al menos el 15 % de las simulaciones completadas en la aplicación móvil usa periodo de gracia, y la tasa de envío a inmobiliarias de las sesiones elegibles con gracia es igual o mayor que la de las sesiones elegibles sin gracia. |
| What (SUT) | El selector de periodo de gracia del formulario de simulación de la aplicación móvil. |

**Lado posterior**

| Campo | Descripción |
|---|---|
| Measures | Proporción de eventos `simulation_completed` con `graceType` distinto de `none`, y tasa de envío por sesión elegible, separada por uso de gracia. Una sesión se clasifica por sus simulaciones completadas de tipo inequívoco (con gracia o sin gracia) y se cuenta una sola vez; un `lead_sent` posterior a una simulación completada en esa sesión constituye conversión. Las sesiones mixtas se reportan aparte. |
| Conditions | Uso libre en el ambiente de producción. Solo se consideran eventos con origen `mobile`, porque el simulador del Landing Page no ofrece periodo de gracia. Se excluyen las cuentas de demostración, las sesiones del equipo y las sesiones de las pruebas piloto ejecutadas en el ambiente local. |
| Scale | Mínimo de 30 simulaciones completadas en la aplicación móvil durante el periodo de medición. Si no se alcanza, el resultado se reporta como exploratorio. |
| Success Criteria | Se cumplen las dos condiciones de la hipótesis. |
| Evidence | Eventos `simulation_completed` y `lead_sent` con sus propiedades de gracia, procesados con `tools/compute_kpis.py`. |


<div style="page-break-after: always;"></div>

#### Experiment Card E12: Conversión de la simulación a contacto

**Lado frontal**

| Campo | Descripción |
|---|---|
| Experiment ID | E12 |
| Question ID | ERQ-12 |
| Question Type | Belief-led |
| Segmento objetivo | Compradores de primera vivienda |
| Question | ¿Qué proporción de las sesiones con una simulación completada termina en un mensaje de contacto en el Landing Page o en un envío consentido a una inmobiliaria en la aplicación? |
| Why | La hipótesis H1 del Capítulo I sostiene que un simulador transparente lleva a más compradores a buscar contacto después de simular. Esta conversión sustenta la propuesta de valor para las inmobiliarias: si los compradores no comparten su simulación, el portal del asesor no recibe leads. |
| Hypothesis | Al menos el 10 % de las sesiones con una simulación completada termina en un mensaje de contacto (`contact_message_sent`) o en un envío consentido a una inmobiliaria (`lead_sent`) dentro de la misma sesión. |
| What (SUT) | El formulario de contacto del Landing Page y la opción de envío a una inmobiliaria desde la pantalla de resultados de la aplicación móvil, ya implementados. |

**Lado posterior**

| Campo | Descripción |
|---|---|
| Measures | Sesiones con `contact_message_sent` o `lead_sent` posteriores a un `simulation_completed`, respecto del total de sesiones con simulación completada, reportadas en total y por origen (`landing` y `mobile`). |
| Conditions | Uso libre en el ambiente de producción, sin pedir a los participantes que se contacten ni que envíen su simulación. Se excluyen las cuentas de demostración, las sesiones del equipo y las sesiones de las pruebas piloto. El mensaje de contacto del Landing Page se considera un indicador indirecto, porque se dirige al equipo de HipoSim y no a una inmobiliaria. |
| Scale | Mínimo de 30 sesiones con simulación completada, sumando ambos productos. Si no se alcanza, el resultado se reporta como exploratorio. |
| Success Criteria | La proporción global de sesiones con contacto alcanza el 10 %. |
| Evidence | Eventos `simulation_completed`, `contact_message_sent` y `lead_sent` por sesión, procesados con `tools/compute_kpis.py`. |


<div style="page-break-after: always;"></div>

#### Resumen de experimentos

| ID | Pregunta | Segmento | Funcionalidad evaluada | Iteración |
|---|---|---|---|---|
| E01 | ERQ-01 | Compradores | Simulación hipotecaria | Actual |
| E02 | ERQ-02 | Compradores | Comprensión financiera | Actual |
| E03 | ERQ-03 | Compradores | Comparación de escenarios | Actual |
| E04 | ERQ-04 | Compradores | Exportación de reportes PDF | Actual |
| E05 | ERQ-05 | Inmobiliarias | Gestión de leads | Actual |
| E06 | ERQ-11 | Compradores | Guardado de escenarios y retorno | Actual |
| E07 | ERQ-06 | Compradores | Distribución visual de la comparación | Siguiente |
| E08 | ERQ-07 | Compradores | Precisión monetaria uniforme | Siguiente |
| E09 | ERQ-08 | Inmobiliarias | Reactivación de solicitudes descartadas | Siguiente |
| E10 | ERQ-09 | Inmobiliarias | Gestión de solicitudes desde el móvil | Siguiente |
| E11 | ERQ-10 | Compradores | Periodo de gracia y envío a inmobiliarias | Siguiente |
| E12 | ERQ-12 | Compradores | Conversión de la simulación a contacto | Siguiente |

Las seis tarjetas de esta iteración (E01 a E06) constituyen el diseño de referencia de la evaluación; las tarjetas E07 a E12 quedan diseñadas para la siguiente iteración. Las escalas propuestas corresponden a pruebas piloto exploratorias de alcance reducido y no permiten generalizar los resultados a toda la población objetivo.

Las hipótesis, medidas, condiciones, escalas y métodos de evaluación se desarrollan en la sección 8.2. Mientras E11 y E12 no se ejecuten, los eventos de ERQ-10 y ERQ-12 se siguen registrando como indicadores de seguimiento (sección 8.2.7).

#### Evidencia preliminar de experimentación

Como parte de las actividades de validación de HipoSim, se realizaron sesiones con dos profesionales del sector inmobiliario, quienes interactuaron con la plataforma de asesores y conocieron las funcionalidades de la aplicación móvil dirigida a compradores.

| Participante | Organización | Segmento | Fecha | Entorno | Evidencia |
|---|---|---|---|---|---|
| Carlos Pebe | Interbank | Inmobiliarias | Pendiente de confirmar | Ejecución local | [Entrevista de validación](https://drive.google.com/file/d/1lBARHJ5aXndSZkgL7pgg14L03eFD84jq/view?usp=drive_link) |
| Selene Carhuayo | RE/MAX | Inmobiliarias | Pendiente de confirmar | Ejecución local | [Entrevista de validación](https://drive.google.com/file/d/1cDnaxrUroIwLSk7pDJxnPiv8eSgKwPRx/view?usp=sharing) |

**Actividades realizadas**

- Exploración del dashboard de asesores inmobiliarios.
- Consulta de la bandeja de leads.
- Revisión de información financiera de potenciales compradores.
- Actualización de estados de solicitudes.
- Revisión de las funcionalidades de seguimiento comercial.
- Pruebas de envío de informes.
- Demostración de la aplicación móvil para compradores y del proceso de simulación hipotecaria.

**Hallazgos preliminares**

| Hallazgo | Pregunta relacionada |
|---|---|
| Valoración favorable de la facilidad de navegación y gestión de solicitudes. | ERQ-05 (E05) |
| Utilidad de la información financiera para conocer las necesidades del comprador. | ERQ-05 (E05) |
| Interés en retomar solicitudes previamente descartadas. | ERQ-08 (E09) |
| Interés en acceder a la plataforma desde dispositivos móviles. | ERQ-09 (E10) |
| Valoración favorable de la aplicación móvil para compradores durante su demostración. | ERQ-01 (E01), como evidencia indirecta |

Las actividades realizadas proporcionan evidencia cualitativa preliminar relacionada principalmente con el experimento E05. Asimismo, permiten identificar dos oportunidades de mejora, la reactivación de solicitudes y el acceso móvil, que se evaluarán en la siguiente iteración mediante E09 y E10.

Estas sesiones no sustituyen las mediciones experimentales planificadas, debido a que no se cuenta con registros específicos de tiempos de ejecución ni resultados cuantitativos obtenidos bajo las condiciones definidas en las tarjetas de experimentos.

La demostración de la aplicación móvil tampoco constituye una prueba de usabilidad realizada con compradores de primera vivienda, dado que los participantes pertenecen al segmento inmobiliario.

Los resúmenes y las referencias documentales de las entrevistas del segmento inmobiliario se encuentran en la sección 6.3.2 del Capítulo VI. Son sesiones distintas de las entrevistas presenciales a compradores realizadas los días 29 y 30 de noviembre de 2026; no se les atribuyen esas fechas.

<div style="page-break-after: always;"></div>

## **8.2. Experiment Design**

### **8.2.1. Hypotheses**

Para cada pregunta del Question Backlog se presenta su posición en la priorización inicial de 8.1.4, la creencia (belief) que se busca contrastar y sus hipótesis. La hipótesis nula (H0) describe el resultado que se mantiene si la evidencia no respalda la creencia y funciona como condición de control en los experimentos de un solo grupo (8.2.4); la hipótesis alternativa (H1) describe el resultado esperado si la creencia es correcta. Con las escalas piloto propuestas, las hipótesis se contrastan mediante los criterios de éxito de cada tarjeta y no mediante pruebas de significancia estadística. Los cuadros E01 a E06 corresponden a esta iteración y los cuadros E07 a E12, a la siguiente. La repriorización posterior a las entrevistas se presenta en 8.4.2.

**Hipótesis E01: Simulación hipotecaria**

| Elemento | Descripción |
|---|---|
| Question Backlog | ERQ-01 · Orden 1 · Total Score 19 · Prioridad Alta · Iteración actual |
| Question | ¿Qué proporción de compradores de primera vivienda logra completar una simulación hipotecaria sin asistencia? |
| Belief | Creemos que el formulario de simulación de HipoSim, con los datos mínimos (precio, cuota inicial y plazo), permitirá que un comprador sin conocimientos financieros complete su simulación por sí mismo. |
| Hipótesis nula (H0) | Menos del 80 % de los compradores participantes completa una simulación sin asistencia. |
| Hipótesis alternativa (H1) | Al menos el 80 % de los compradores participantes completa una simulación sin asistencia. |

**Hipótesis E02: Comprensión financiera**

| Elemento | Descripción |
|---|---|
| Question Backlog | ERQ-02 · Orden 4 · Total Score 18 · Prioridad Alta · Iteración actual |
| Question | ¿En qué medida los compradores comprenden la distribución del capital, los intereses y los indicadores financieros presentados en HipoSim? |
| Belief | Creemos que los resultados y el cronograma de pagos, tal como se presentan hoy, permitirán que el comprador entienda cómo se distribuyen el capital y los intereses y qué expresan la TCEA, el VAN y la TIR. |
| Hipótesis nula (H0) | Menos del 80 % de los participantes responde correctamente cinco o más de las seis preguntas de comprensión financiera. |
| Hipótesis alternativa (H1) | Al menos el 80 % de los participantes responde correctamente cinco o más de las seis preguntas. |

**Hipótesis E03: Comparación de escenarios hipotecarios**

| Elemento | Descripción |
|---|---|
| Question Backlog | ERQ-03 · Orden 2 · Total Score 19 · Prioridad Alta · Iteración actual |
| Question | ¿Qué proporción de compradores identifica correctamente los escenarios con menor cuota mensual y menor costo total utilizando la funcionalidad de comparación? |
| Belief | Creemos que la comparación lado a lado, con el resaltado de los valores mínimos y los importes con céntimos, permitirá que el comprador identifique qué escenario tiene la menor cuota mensual y cuál el menor costo total, incluso cuando no coinciden. |
| Hipótesis nula (H0) | Menos del 80 % de los participantes identifica correctamente los escenarios de menor cuota y de menor costo total. |
| Hipótesis alternativa (H1) | Al menos el 80 % de los participantes identifica correctamente ambos escenarios. |

**Hipótesis E04: Exportación de reportes PDF**

| Elemento | Descripción |
|---|---|
| Question Backlog | ERQ-04 · Orden 5 · Total Score 17 · Prioridad Alta · Iteración actual |
| Question | ¿En qué proporción de sesiones móviles con simulaciones completadas se exporta posteriormente un reporte PDF y qué utilidad le atribuyen los compradores? |
| Belief | No aplica como creencia a contrastar, porque la pregunta es exploratoria. Supuesto de partida: parte de los compradores querría llevar su resultado fuera de la aplicación para revisarlo con su pareja, su familia o un banco. |
| Hipótesis nula (H0) | No aplica: la pregunta es exploratoria. Se describe la proporción de sesiones con exportación y sus motivos. |
| Hipótesis alternativa (H1) | No aplica. |

**Hipótesis E05: Gestión de leads inmobiliarios**

| Elemento | Descripción |
|---|---|
| Question Backlog | ERQ-05 · Orden 3 · Total Score 18 · Prioridad Alta · Iteración actual |
| Question | ¿Con qué nivel de éxito y en cuánto tiempo los asesores inmobiliarios pueden consultar y actualizar solicitudes de potenciales compradores utilizando HipoSim? |
| Belief | Creemos que la bandeja de leads y la ficha del comprador permitirán que un asesor localice una solicitud, revise la simulación del comprador y actualice su estado rápidamente y sin ayuda. |
| Hipótesis nula (H0) | Al menos uno de los dos asesores no completa la consulta y actualización de una solicitud en tres minutos sin asistencia. |
| Hipótesis alternativa (H1) | Ambos asesores completan la consulta y actualización en tres minutos o menos sin asistencia. |

**Hipótesis E06: Guardado de escenarios y retorno**

| Elemento | Descripción |
|---|---|
| Question Backlog | ERQ-11 · Orden 7 · Total Score 16 · Prioridad Media · Iteración actual |
| Question | ¿Qué proporción de las sesiones móviles con una simulación completada guarda un escenario, y los compradores con escenarios vuelven en días distintos? |
| Belief | Creemos que, como una decisión hipotecaria se toma en varias sesiones, los compradores guardarán sus escenarios y volverán a ellos en días distintos (hipótesis H4 del Capítulo I). |
| Hipótesis nula (H0) | Menos del 25 % de las sesiones con simulación guarda un escenario, o menos del 20 % de los compradores con escenarios los guarda en días distintos. |
| Hipótesis alternativa (H1) | Al menos el 25 % de las sesiones con simulación guarda un escenario y al menos el 20 % de los compradores con escenarios los guarda en dos o más días distintos. |

**Hipótesis E07: Distribución visual de la comparación de escenarios**

| Elemento | Descripción |
|---|---|
| Question Backlog | ERQ-06 · Orden 8 · Total Score 14 · Prioridad Media · Siguiente iteración |
| Question | ¿Una distribución visual mejorada de los importes facilita la lectura y comparación de tres escenarios hipotecarios? |
| Belief | Creemos que presentar los importes en una sola línea, con columnas que se ajusten a su ancho, hará que el comprador lea y compare tres escenarios con menos esfuerzo y sin cometer más errores. |
| Hipótesis nula (H0) | La reducción del tiempo medio respecto de la distribución anterior a H-10 es menor de 20 %, aumentan los errores de interpretación o la legibilidad promedio es menor de 4/5. |
| Hipótesis alternativa (H1) | La reducción del tiempo medio respecto de la distribución anterior a H-10 es de al menos 20 %, no aumentan los errores de interpretación y la legibilidad promedio es de al menos 4/5. |

**Hipótesis E08: Precisión monetaria uniforme**

| Elemento | Descripción |
|---|---|
| Question Backlog | ERQ-07 · Orden 9 · Total Score 13 · Prioridad Media · Siguiente iteración |
| Question | ¿La presentación de importes con la misma precisión monetaria en todas las pantallas reduce las inconsistencias percibidas por los compradores? |
| Belief | Creemos que mostrar los importes con la misma precisión en Mis escenarios y en la comparación evitará que el comprador piense que una misma cifra cambió entre pantallas. |
| Hipótesis nula (H0) | Con la precisión unificada, dos o más de los cinco participantes siguen percibiendo diferencias entre las cifras de un mismo escenario, ese número no disminuye respecto de la versión actual, o la consistencia percibida promedio es menor que 4. |
| Hipótesis alternativa (H1) | Con la precisión unificada, como máximo uno de los cinco participantes percibe diferencias entre las cifras de un mismo escenario, menos que con la versión actual, y la consistencia percibida promedio es de 4 o más. |

**Hipótesis E09: Reactivación de solicitudes descartadas**

| Elemento | Descripción |
|---|---|
| Question Backlog | ERQ-08 · Orden 11 · Total Score 13 · Prioridad Media · Siguiente iteración |
| Question | ¿La posibilidad de reactivar solicitudes descartadas facilita el seguimiento comercial de los asesores inmobiliarios? |
| Belief | Creemos que una acción explícita para reactivar una solicitud descartada, que conserve su historial, ayudará al asesor a recuperar compradores que desistieron de forma temporal. |
| Hipótesis nula (H0) | Menos de dos de los tres asesores reactivan una solicitud descartada sin asistencia en un minuto o menos y califican la utilidad de la función con 4 o más. |
| Hipótesis alternativa (H1) | Al menos dos de los tres asesores reactivan una solicitud descartada sin asistencia en un minuto o menos y califican la utilidad de la función con 4 o más. |

**Hipótesis E10: Gestión de solicitudes desde el móvil**

| Elemento | Descripción |
|---|---|
| Question Backlog | ERQ-09 · Orden 12 · Total Score 12 · Prioridad Media · Siguiente iteración |
| Question | ¿Una interfaz adaptada a dispositivos móviles facilita la consulta y el seguimiento de solicitudes por parte de los asesores inmobiliarios? |
| Belief | Creemos que, como los asesores trabajan principalmente desde el celular, poder gestionar sus solicitudes desde el teléfono les permitirá atender a los interesados con la misma rapidez que desde una computadora. |
| Hipótesis nula (H0) | Menos de dos de los tres asesores completan desde un smartphone la consulta y la actualización de una solicitud en tres minutos o menos sin asistencia y califican la facilidad de uso móvil con 4 o más. |
| Hipótesis alternativa (H1) | Al menos dos de los tres asesores completan desde un smartphone la consulta y la actualización de una solicitud en tres minutos o menos sin asistencia y califican la facilidad de uso móvil con 4 o más. |

**Hipótesis E11: Periodo de gracia y envío a inmobiliarias**

| Elemento | Descripción |
|---|---|
| Question Backlog | ERQ-10 · Orden 10 · Total Score 13 · Prioridad Media · Siguiente iteración |
| Question | ¿Qué proporción de las simulaciones completadas usa periodo de gracia, y las simulaciones con gracia terminan más veces en un envío a una inmobiliaria? |
| Belief | Creemos que el periodo de gracia es útil para los compradores cuyas primeras cuotas no caben en su presupuesto y que su uso no los aleja de compartir la simulación con una inmobiliaria. |
| Hipótesis nula (H0) | Menos del 15 % de las simulaciones completadas en la aplicación móvil usa periodo de gracia, o la tasa de envío a inmobiliarias de las sesiones elegibles con gracia es menor que la de las sesiones elegibles sin gracia. |
| Hipótesis alternativa (H1) | Al menos el 15 % de las simulaciones completadas en la aplicación móvil usa periodo de gracia, y la tasa de envío a inmobiliarias de las sesiones elegibles con gracia es igual o mayor que la de las sesiones elegibles sin gracia. |

**Hipótesis E12: Conversión de la simulación a contacto**

| Elemento | Descripción |
|---|---|
| Question Backlog | ERQ-12 · Orden 6 · Total Score 16 · Prioridad Media · Siguiente iteración |
| Question | ¿Qué proporción de las sesiones con una simulación completada termina en un mensaje de contacto en el Landing Page o en un envío consentido a una inmobiliaria en la aplicación? |
| Belief | Creemos que un simulador transparente, que muestra el costo real del crédito y los beneficios estatales, llevará a más compradores a buscar contacto después de simular (hipótesis H1 del Capítulo I). |
| Hipótesis nula (H0) | Menos del 10 % de las sesiones con una simulación completada termina en un mensaje de contacto o en un envío consentido a una inmobiliaria. |
| Hipótesis alternativa (H1) | Al menos el 10 % de las sesiones con una simulación completada termina en un mensaje de contacto o en un envío consentido a una inmobiliaria. |

### **8.2.2. Domain Business Metrics**

| Métrica | Definición | Relación con el negocio | Experimentos |
|---|---|---|---|
| Tasa de finalización de la simulación | Simulaciones completadas entre simulaciones iniciadas | Indica si la herramienta es comprensible para un comprador sin experiencia (H2). | E01 |
| Nivel de comprensión financiera | Participantes con cinco o más respuestas correctas entre participantes | Mide si la transparencia del simulador se traduce en comprensión. | E02 |
| Exactitud en la comparación | Participantes que identifican ambos escenarios correctos entre participantes | Mide el valor de la comparación para decidir (H3). | E03 |
| Uso del reporte PDF | Sesiones con `pdf_exported` entre sesiones móviles con simulación completada | Indica si el comprador lleva su resultado fuera de la aplicación. | E04 |
| Eficiencia del asesor | Tiempo y éxito al consultar y actualizar una solicitud, en computadora y desde el smartphone | Mide el valor del producto para las inmobiliarias en su forma real de trabajo. | E05, E10 |
| Guardado y retorno | Sesiones con escenario guardado y compradores que vuelven en días distintos | Mide la retención (H4). | E06 |
| Legibilidad de la comparación | Tiempo medio y errores al leer la comparación de tres escenarios con cada distribución | Reduce el esfuerzo de decidir entre alternativas de financiamiento (H3). | E07 |
| Consistencia percibida | Participantes que perciben diferencias entre las cifras de un mismo escenario en distintas pantallas | Sostiene la confianza del comprador en los resultados financieros. | E08 |
| Recuperación de solicitudes | Asesores que reactivan una solicitud descartada sin ayuda y valoran la función | Permite recuperar oportunidades comerciales que hoy se pierden. | E09 |
| Uso del periodo de gracia | Simulaciones con gracia entre simulaciones completadas, y tasa de envío por sesión elegible con y sin gracia | Indica si la gracia aporta valor al comprador sin frenar el contacto con las inmobiliarias. | E11 |
| Conversión a contacto | Sesiones con contacto o lead enviado entre sesiones con simulación completada | Mide el valor del simulador como canal hacia las inmobiliarias (H1). | E12 |

### **8.2.3. Measurements**

| Medida | Fuente | Cálculo |
|---|---|---|
| Simulaciones iniciadas y completadas | Eventos de uso | Número de `simulation_started` y `simulation_completed` por producto (`source`) |
| Tareas completadas sin asistencia | Observación de las pruebas piloto | Participantes que terminan la tarea sin pedir ayuda |
| Tiempo de ejecución | Observación de las pruebas piloto | Segundos desde la indicación de la tarea hasta su término, por participante y por versión cuando corresponda |
| Respuestas correctas | Cuestionario de comprensión de E02 y tareas de E03, E07 y E08 | Número de respuestas correctas por participante |
| Percepción del participante | Cuestionario posterior de E07, E08, E09 y E10 | Promedio de legibilidad, consistencia, utilidad o facilidad de uso en una escala de 1 a 5 |
| Diferencias percibidas | Tareas de verificación de E08 | Participantes que indican que las cifras de un mismo escenario no coinciden entre pantallas |
| Exportaciones de PDF | Eventos de uso | Sesiones con `pdf_exported` después de un `simulation_completed` en la misma sesión |
| Escenarios guardados | Eventos de uso | Sesiones con `scenario_saved` entre sesiones con `simulation_completed` |
| Retorno | Base de datos de la API | Días distintos de `created_at` en la tabla `scenarios` por Comprador |
| Uso del periodo de gracia | Eventos de uso | Eventos `simulation_completed` de origen `mobile` con `graceType` distinto de `none` entre el total de eventos `simulation_completed` de origen `mobile` (seguimiento de ERQ-10; E11) |
| Tasa de envío por tipo de gracia | Eventos de uso | Sesiones elegibles con `lead_sent` posterior a `simulation_completed` / sesiones elegibles con simulación completada, calculado por separado para sesiones inequívocas con y sin gracia; reportar sesiones mixtas aparte (E11) |
| Contacto | Eventos de uso | Sesiones con `contact_message_sent` o `lead_sent` posteriores a un `simulation_completed`, en total y por origen (seguimiento de ERQ-12; E12) |

Los indicadores basados en eventos se calculan con `tools/compute_kpis.py` sobre el CSV que exporta `tools/export_usage_events.py`, con la configuración `tools/kpi_config.json` del repositorio de la API. Para E11 y E12 se deberá comprobar que las herramientas apliquen los denominadores, el orden temporal y las exclusiones especificados antes de interpretar los resultados; su documentación no acredita por sí sola dicho cálculo.

### **8.2.4. Conditions**

- **Productos y ambientes:** la medición por eventos usa el ambiente de producción: Landing Page publicado, aplicación Android distribuida por Firebase App Distribution y portal web del asesor en Vercel, todos conectados a la API desplegada en Render. Las pruebas piloto y las entrevistas de validación To-Be se ejecutan en el ambiente local, para no mezclar las sesiones de evaluación con el uso real (los ambientes se describen en la sección 7.2.2).
- **Pruebas piloto (E01, E02, E03 y E05):** cinco compradores de primera vivienda y dos asesores inmobiliarios reales. Todos reciben los mismos datos de referencia y las mismas indicaciones, sin explicación sobre el uso de la interfaz durante la tarea.
- **Medición por eventos (E04, E06 y seguimiento):** uso libre durante dos semanas desde la publicación de la versión 0.1.0 (110). No se pide a los participantes que usen una función concreta.
- **Pruebas de la siguiente iteración (E07 a E10):** se ejecutan en el ambiente local, igual que las pruebas piloto. E07 y E08 reúnen a cinco compradores, que evalúan la versión actual y la alternativa con datos equivalentes y en orden alternado. E09 y E10 reúnen a tres asesores inmobiliarios, que trabajan con solicitudes ficticias de la inmobiliaria de demostración.
- **Medición por eventos de la siguiente iteración (E11 y E12):** utiliza los eventos de producción que ya se registran como seguimiento, con las mismas exclusiones y un mínimo de 30 simulaciones o sesiones elegibles.
- **Exclusiones:** las cuentas de demostración (`@hiposim.test`) y las sesiones de prueba del equipo se excluyen por cuenta, por identificador de sesión y por fecha.
- **Privacidad:** los eventos no contienen nombre, correo, teléfono, DNI ni el nombre del escenario. La API rechaza propiedades con nombres de datos personales, y el pie legal de las aplicaciones informa el registro anónimo.
- **Estabilidad:** las funciones medidas no cambian durante el periodo de experimentación. Las alternativas de E07, E08 y E09 se prueban en prototipos o en la variante `demo` del ambiente local, sin publicarse en producción.

**Condición experimental y condición de control**

Las preguntas basadas en creencias de esta iteración (E01 a E06) se contrastan con un diseño de un solo grupo frente a un umbral. La condición experimental es el producto actual, utilizado por los participantes en las condiciones descritas arriba. Los umbrales de decisión de la sección 8.2.1 permiten contrastar la creencia; la hipótesis nula no constituye por sí misma una condición de control. No se dividió a los participantes en dos grupos ni se comparó una versión alternativa de la interfaz.

En la siguiente iteración, E07 y E08 comparan dos versiones mediante un diseño intra-sujeto: cada participante utiliza ambas versiones en orden alternado y la versión de referencia actúa como condición de control. E09, E10 y E12 contrastan umbrales sin grupo de control; E11 compara cohortes observacionales con y sin gracia, sin asignación aleatoria ni inferencia causal.

| Experimento | Tipo | Condición experimental | Control o criterio de referencia |
|---|---|---|---|
| E01 | Belief-led | Simulación con el producto actual, sin asistencia | Menos del 80 % de los compradores completa la simulación sin asistencia (H0) |
| E02 | Belief-led | Resultados financieros actuales (TCEA, VAN, TIR y cronograma) | Menos del 80 % responde correctamente cinco o más de las seis preguntas (H0) |
| E03 | Belief-led | Comparación de escenarios con el resaltado de los valores mínimos | Menos del 80 % identifica correctamente los escenarios de menor cuota y de menor costo total (H0) |
| E04 | Exploratory | Uso libre de la exportación de PDF en producción | No aplica: la pregunta es exploratoria y solo se delimita el grupo estudiado (sesiones móviles con simulación completada) |
| E05 | Belief-led | Bandeja y ficha del lead en el portal web actual | Al menos uno de los dos asesores no completa la tarea en tres minutos sin asistencia (H0) |
| E06 | Belief-led | Guardado de escenarios en la aplicación actual, en producción | Menos del 25 % de las sesiones guarda un escenario o menos del 20 % de los compradores guarda en días distintos (H0) |
| E07 | Belief-led | Distribución corregida H-10 de la comparación | Distribución anterior a H-10, evaluada por los mismos participantes en orden alternado |
| E08 | Belief-led | Variante `demo` con importes de dos decimales en Mis escenarios y en la comparación | Versión parcialmente corregida H-09, evaluada por los mismos participantes en orden alternado |
| E09 | Belief-led | Prototipo de la ficha del lead con la acción «Reactivar seguimiento» | Menos de dos de los tres asesores reactivan la solicitud en un minuto o menos sin asistencia y valoran la función con 4 o más (H0) |
| E10 | Belief-led | Portal del asesor en el ambiente local, abierto desde el smartphone | Menos de dos de los tres asesores completan las tareas desde el smartphone en tres minutos o menos sin asistencia y valoran la facilidad de uso con 4 o más (H0) |
| E11 | Belief-led | Uso libre del selector de periodo de gracia en producción | Menos del 15 % de las simulaciones usa gracia, o la tasa de envío con gracia es menor que sin gracia (H0) |
| E12 | Belief-led | Uso libre del envío a inmobiliarias y del formulario de contacto en producción | Menos del 10 % de las sesiones con simulación completada termina en contacto o envío consentido (H0) |

Una comparación con dos variantes simultáneas, como una prueba A/B de E02 con la pantalla actual frente a una versión con ayudas breves de TCEA, VAN y TIR (idea ID-01), requiere separar a los usuarios por variante mediante *feature flags* y se propone como trabajo futuro, respetando la norma de XDPD de no ejecutar a la vez dos experimentos sobre el mismo tema que expongan a un mismo usuario a ambos. Por la misma norma, E07 y E08 se ejecutan después de E03 y en sesiones distintas entre sí, y E10 se ejecuta después de E05, para no exponer a un mismo participante a dos experimentos simultáneos sobre la comparación de escenarios o la gestión de leads.

### **8.2.5. Scale Calculations and Decisions**

| Experimento | Escala | Decisión si se cumple | Decisión si no se cumple |
|---|---|---|---|
| E01 | 5 compradores en prueba piloto, más las sesiones registradas por eventos | Mantener el flujo de simulación sin registro. | Rediseñar el paso del formulario con más abandono o más solicitudes de ayuda y volver a medir. |
| E02 | 5 compradores | Conservar la estructura evaluada y considerar mejoras en las explicaciones contextuales según los hallazgos cualitativos. | Incorporar explicaciones breves de TCEA, VAN y TIR (idea ID-01). |
| E03 | 5 compradores | Mantener la comparación y el resaltado de valores mínimos. | Aplicar las ideas ID-02 e ID-03 y repetir la prueba. |
| E04 | Sesiones móviles con simulación completada durante dos semanas | Describir frecuencia y motivos si hay datos suficientes. | Si faltan registros o la escala es insuficiente, declarar resultado indeterminado y no inferir desinterés. |
| E05 | 2 asesores | Mantener el flujo de la bandeja y la ficha del lead. | Simplificar la actualización de estado y revisar las ideas ID-04 e ID-05. |
| E06 | Mínimo de 15 sesiones móviles con simulación completada y dos semanas de observación | Considerar mecanismos de continuidad después de comprobar ambos umbrales y su factibilidad. | Revisar las barreras de guardado y retorno y repetir la medición con datos elegibles. |
| E07 | 5 compradores, con diseño intra-sujeto | Mantener la corrección H-10 si los criterios se cumplen y documentar su evaluación con usuarios. | Probar otra alternativa, como presentar los escenarios en filas, antes de modificar la aplicación. |
| E08 | 5 compradores, con diseño intra-sujeto | Completar la corrección H-09 con el formato de dos decimales y documentar su evaluación con usuarios. | Revisar si las diferencias percibidas provienen de otros elementos, como etiquetas o el redondeo de la TCEA, antes de cambiar el formato. |
| E09 | 3 asesores | Proponer al Product Backlog la reactivación de solicitudes (transición de `Discarded` a `InContact`). | Mantener los estados actuales y registrar la reactivación como nota de seguimiento. |
| E10 | 3 asesores | Mantener el portal responsivo y priorizar las notificaciones de nuevos interesados en el móvil. | Adaptar la bandeja y la ficha al móvil, con tarjetas en lugar de tabla y acciones fijas, y volver a medir. |
| E11 | Mínimo de 30 simulaciones completadas en la aplicación móvil | Dar mayor visibilidad a la gracia en el formulario y explicar su efecto sobre el costo total. | Mover la gracia a una opción avanzada del formulario. Si no se alcanza la escala, declarar resultado indeterminado. |
| E12 | Mínimo de 30 sesiones con simulación completada | Mantener el flujo actual y ampliar la oferta de inmobiliarias disponibles. | Hacer más visible el envío a inmobiliarias en Resultados y volver a medir. Si no se alcanza la escala, declarar resultado indeterminado. |

Con cinco compradores y dos o tres asesores por prueba piloto los resultados son exploratorios: permiten detectar problemas de uso, pero no generalizar a toda la población objetivo. Si los experimentos por eventos no alcanzan su escala mínima, se reportan como exploratorios y se complementan con las entrevistas de validación.

### **8.2.6. Methods Selection**

- **Pruebas de usabilidad moderadas** con tareas y observación, para E01, E02, E03, E05 y E10.
- **Pruebas comparativas intra-sujeto** con orden alternado, para E07 (prototipos de la comparación) y E08 (versión actual y versión con formato unificado).
- **Prueba con prototipo navegable**, para E09.
- **Cuestionario de comprensión** de seis preguntas, para E02.
- **Cuestionarios de percepción** con escala de 1 a 5, para E07, E08, E09 y E10.
- **Análisis de embudo** con los eventos de uso, para E01 y E12 (seguimiento de ERQ-12).
- **Análisis descriptivo** de proporciones, para E04 y E11 (seguimiento de ERQ-10).
- **Análisis de cohortes** por Comprador con las fechas de los escenarios guardados, para E06.
- **Entrevistas breves** posteriores a cada prueba, para explicar los resultados (sección 8.3.4).

### **8.2.7. Data Analytics: Goals, KPIs and Metrics Selection**

| Objetivo | KPI | Meta | Experimento |
|---|---|---|---|
| Que el comprador termine su simulación | Tasa de finalización de la simulación | 80 % en la prueba piloto y 60 % o más en los eventos | E01 |
| Que el comprador entienda su crédito | Participantes con cinco o más respuestas correctas | 80 % o más | E02 |
| Que el comprador compare alternativas correctamente | Participantes que identifican ambos escenarios | 80 % o más | E03 |
| Que el comprador lleve su resultado al banco | Sesiones con exportación de PDF | Indicador exploratorio, sin meta | E04 |
| Que el asesor gestione sus leads con rapidez | Tiempo de consulta y actualización | 3 minutos o menos | E05 |
| Que el comprador vuelva | Sesiones con escenario guardado y compradores que vuelven | 25 % y 20 % | E06 |
| Que la comparación de tres escenarios se lea sin esfuerzo | Reducción del tiempo medio de lectura | 20 % o más, sin más errores y con legibilidad media ≥4/5 | E07 |
| Que las cifras sean consistentes entre pantallas | Participantes que perciben diferencias | Como máximo 1 de 5, menos que en la versión de referencia y consistencia media ≥4/5 | E08 |
| Que el asesor recupere solicitudes descartadas | Asesores que reactivan en un minuto o menos y valoran la función con 4 o más | Al menos 2 de 3 | E09 |
| Que el asesor trabaje desde el celular | Asesores que completan las tareas desde el smartphone en 3 minutos o menos sin asistencia y califican la facilidad de uso con 4 o más | Al menos 2 de 3 | E10 |
| Que la gracia sea útil | Simulaciones con gracia | 15 % o más, con tasa de envío no menor que sin gracia | E11 (seguimiento de ERQ-10) |
| Que la simulación genere contacto | Conversión a contacto | 10 % o más | E12 (seguimiento de ERQ-12) |

### **8.2.8. Web and Mobile Tracking Plan**

| Evento | Landing Page | Aplicación móvil | Cuándo se envía | Propiedades |
|---|:---:|:---:|---|---|
| `page_viewed` | Sí | No | Al cargar la página | Idioma |
| `app_opened` | No | Sí | Al abrir la aplicación | Versión e idioma |
| `simulation_started` | Sí | Sí | Al primer cambio del formulario o al primer envío | Ninguna |
| `simulation_completed` | Sí | Sí | Al recibir un resultado | Plazo, tipo y meses de gracia, bono y porcentaje de cuota inicial |
| `schedule_opened` | Sí | Sí | Al abrir el cronograma completo | Plazo y tipo de gracia |
| `language_changed` | Sí | No | Al cambiar de idioma | Idioma elegido |
| `contact_message_sent` | Sí | No | Al registrarse el mensaje de contacto | Ninguna |
| `scenario_saved` | No | Sí | Al guardar un escenario | Plazo y tipo de gracia |
| `scenarios_compared` | No | Sí | Al abrir una comparación | Número de escenarios |
| `pdf_exported` | No | Sí | Al descargar el reporte PDF | Plazo y tipo de gracia |
| `lead_sent` | No | Sí | Al enviar la simulación a una inmobiliaria con consentimiento | Plazo y tipo de gracia |

Cada evento lleva un identificador de sesión aleatorio, que se crea al abrir el Landing o la aplicación, y el producto de origen (`landing` o `mobile`). Los eventos se envían en segundo plano: si el envío falla, se descartan sin afectar al usuario. El portal web del asesor no envía eventos; E05, E09 y E10 se miden por observación.

<div style="page-break-after: always;"></div>

## **8.3. Experimentation**

### **8.3.1. To-Be User Stories**

La iteración To-Be priorizó el control de parámetros financieros y su trazabilidad. Se mantienen los identificadores de las historias del Capítulo III y se diferencia expresamente el trabajo integrado, el desarrollado en ramas y la funcionalidad aún no acreditada. Los estados técnicos siguientes corresponden al corte de evidencias del Sprint 4 revisado para este informe; no se presupone que un PR abierto equivalga a una integración.

| Historia | Necesidad del usuario | Evidencia técnica documentada | Alcance verificable |
|---|---|---|---|
| US09: Actualizar tasas referenciales | Mantener la TEA de referencia vigente y controlada. | API: `GET /api/parameters` y `PUT /api/admin/parameters/annualEffectiveRate`, con validación de la tasa y documento de sustento obligatorio. Portal web: pantalla «Parámetros financieros» del Administrador de la plataforma. Android lee la tasa vigente. | Recorrido completo comprobado el 3 de diciembre de 2026 contra la API local: inicio de sesión del administrador, cambio de la TEA de 8.85% a 9.00% y registro en el historial. Falta la publicación del portal actualizado en Vercel. |
| US10: Configurar rangos Mivivienda | Gestionar rangos y condiciones del Bono del Buen Pagador. | API: `PUT /api/admin/parameters/goodPayerBonusRanges`, que reemplaza la tabla completa (precio mínimo, precio máximo y monto) y rechaza rangos superpuestos. Portal web: tabla editable de rangos. Android lee los rangos vigentes. | Implementado e integrado. Los montos y rangos son referenciales: su actualización jurídica depende de la normativa vigente del Fondo Mivivienda. |
| US11: Previsualizar cambios | Comprobar el efecto de una modificación antes de publicarla. | API: `POST /api/admin/parameters/preview`, que calcula una simulación estándar con los valores vigentes y con los propuestos sin guardar nada. Portal web: botón «Previsualizar impacto» con la tabla de valores vigentes, propuestos y diferencia. | Comprobado el 3 de diciembre de 2026: subir la TEA de 8.85% a 9.00% muestra una cuota de S/ 1,908.88 frente a S/ 1,928.22 (diferencia de S/ 19.34) sin modificar los parámetros. |
| US12: Historial de cambios | Registrar quién cambió un parámetro, su valor anterior, su valor nuevo y su respaldo. | API: `GET /api/admin/parameters/history`, con autorización por rol. Portal web: pantalla de solo lectura «Historial de parámetros», filtrable por parámetro. | Comprobado el 3 de diciembre de 2026: el cambio de tasa apareció en el historial con fecha, valor anterior, valor nuevo, autor y documento de sustento. |

Las funcionalidades de simulación, comparación y seguimiento de leads que ya existían se utilizan como línea base para la experimentación; no se contabilizan nuevamente como historias To-Be recién completadas.

### **8.3.2. To-Be Product Backlog**

El Product Backlog To-Be se presenta por incrementos contrastables. No se atribuyen Story Points ni estados de aceptación inexistentes; las tareas restantes se distinguen de los cambios técnicos disponibles.

| Orden | Incremento | Relación | Estado documentado al corte | Referencia |
|---|---|---|---|---|
| 1 | Rol administrador, semilla y autorización de rutas | Soporte US09–US12 | Integrado en backend | [Backend PR #24](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-backEnd/pull/24) |
| 2 | Historial y registro de modificaciones con documento de respaldo | US12 | Backend integrado y desplegado en Render | [Backend PR #27](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-backEnd/pull/27) |
| 3 | Persistencia, consulta pública y actualización de tasas y rangos, y previsualización | US09, US10 y US11 | Backend integrado en `main` y desplegado en Render | [Backend PR #30](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-backEnd/pull/30), [PR #33](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-backEnd/pull/33) y [PR #34](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-backEnd/pull/34) |
| 4 | Consumo Android de parámetros y valores de referencia ante fallo de consulta | Soporte de US09 y US10 | Integrado en `develop` móvil con CI y distribución registrada | [Móvil PR #30](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-app-mobile/pull/30) |
| 5 | Instrumentación de eventos y herramientas EXP2 | ERQ-10–ERQ-12 | Evidencia técnica y pruebas locales; resultados reales no acreditados | [Backend PR #23](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-backEnd/pull/23) |
| 6 | Portal del Administrador de la plataforma: inicio de sesión por rol, edición y previsualización de parámetros, e historial de cambios | US09 a US12 | Integrado en `master` del portal web y comprobado de principio a fin contra la API local; falta la publicación en Vercel | [Web PR #3](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-webApp/pull/3) y commit [`16c2124`](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-webApp/commit/16c2124) (historial) |

La condición “integrado” se aplica solo al componente y al repositorio respaldados por la referencia correspondiente. Las prioridades de las historias no sustituyen la priorización de preguntas de 8.1.4 y 8.4.2.

### **8.3.3. Pipeline-supported, Experiment-Driven To-Be Software Platform Lifecycle**

El ciclo de trabajo articuló historia de usuario, implementación por componente, revisión mediante PR, pruebas técnicas y validación cualitativa. Para mantener la trazabilidad se separan cuatro niveles: código desarrollado, cambios integrados, artefactos distribuidos y comportamiento efectivamente evaluado por usuarios. Una compilación satisfactoria demuestra una condición técnica, pero no verifica el cumplimiento de una hipótesis de usabilidad.

#### **8.3.3.1. To-Be Sprint Backlogs**

El Sprint 4 concentró tareas de administración de parámetros, historial, consumo móvil e instrumentación experimental. La siguiente síntesis refleja las responsabilidades registradas en la evidencia de trabajo, sin crear una velocidad o un burndown no respaldados por el tablero del equipo.

| Línea de trabajo | Responsable documentado | Entregable técnico | Evidencia del avance |
|---|---|---|---|
| Autorización de administrador e historial | Diego | Roles, consulta de historial y respaldo | PR backend #24–#27 |
| Parámetros financieros y GET | Franco | Persistencia y consulta | PR backend #30 |
| Lectura Android de parámetros | Diego | Repositorio de valores, consumo desde el formulario | PR móvil #30 |
| Eventos y herramientas de análisis | Franco | Exportación/cálculo local y conteo de contactos | PR backend #23 |
| Documentación de experimentación y validación | Joaquín | Diseño, cuatro entrevistas, análisis y repriorización | Secciones 8.1–8.5 y registros de cambios del informe |

No se declara un sprint aceptado en su totalidad mientras permanezcan sin acreditar historias completas o la verificación de sus dependencias.

#### **8.3.3.2. Implemented To-Be Landing Page Evidence**

El Landing Page presenta la propuesta de valor y dispone del recorrido básico de simulación descrito en los capítulos anteriores. Durante este corte no se identificó una modificación específica del Landing que demostrara un nuevo recorrido To-Be de parámetros. Por tanto, su presentación en este capítulo es contexto de integración y origen previsto de eventos, no evidencia de una pantalla nueva ni de homologación automática con la API.

La instrumentación prevista incluye `page_viewed`, `simulation_started`, `simulation_completed` y `contact_message_sent` (8.2.8). La existencia del plan de tracking no equivale a demostrar que se recopilaron eventos reales en un periodo experimental completo.

#### **8.3.3.3. Implemented To-Be Frontend-Web Application Evidence**

El portal web de HipoSim incorpora, además de la gestión de leads para asesores inmobiliarios, un módulo de administración de parámetros financieros. Las funcionalidades US09–US12 permiten visualizar y actualizar la TEA referencial y los rangos del Bono del Buen Pagador, previsualizar el impacto de las modificaciones y consultar su historial con información del administrador y documento de sustento.

La implementación se encuentra integrada en el repositorio `hiposim-webApp`, mediante los Pull Requests #3 y #4. El informe registra una comprobación funcional realizada el 3 de diciembre de 2026 contra una API local: autenticación del administrador, modificación de la TEA de 8.85 % a 9.00 %, comparación previa de las cuotas y consulta del cambio en el historial. Esta evidencia corresponde al entorno local y se distingue de la publicación y verificación del portal actualizado en Vercel.

La evaluación E05 se refiere al recorrido de asesores inmobiliarios y sus resultados se analizan en la sección 8.4.1. La implementación de las pantallas administrativas no constituye, por sí sola, un resultado de validación experimental con usuarios.

#### **8.3.3.4. Implemented To-Be Native-Mobile Application Evidence**

La aplicación móvil incorporó un repositorio compartido que consulta `GET /api/parameters`, conserva valores de referencia y actualiza los valores disponibles al obtener una respuesta válida. El formulario utiliza esos datos para mostrar la tasa y los rangos de bono y preparar la simulación. La funcionalidad de simulación y comparación, incluida la precisión monetaria y el tratamiento de empates, constituye la base técnica de los experimentos E01–E04.

| Evidencia | Alcance |
|---|---|
| [Integración móvil #30](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-app-mobile/pull/30) | Cambios de consulta de parámetros |
| [CI Android](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-app-mobile/actions/runs/46121066712) | Compilación y comprobaciones automáticas registradas |
| [Distribución Firebase](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-app-mobile/actions/runs/46121066720) | Publicación del artefacto móvil para el grupo configurado |

Como trazabilidad del incremento de consulta de parámetros, el corte del 28 de noviembre identifica el [repositorio de parámetros](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-app-mobile/blob/190880f4448be04c434a8118d4f5a5e7931252ea/app/src/main/java/com/auracode/hiposim/feature/parameters/data/DefaultParametersRepository.kt#L15-L34) y el [formulario de simulación](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-app-mobile/blob/190880f4448be04c434a8118d4f5a5e7931252ea/app/src/main/java/com/auracode/hiposim/feature/simulation/ui/SimulationFormViewModel.kt#L47-L69) en `190880f`. Son referencias al código de la versión documentada, no una comprobación adicional de la versión desplegada.

Las verificaciones anteriores respaldan la integración técnica de esa versión, no la instalación por todos los entrevistados ni el cumplimiento experimental de una hipótesis. Tampoco demuestran que el PDF exportado contenga un informe financiero completo; ese contenido requiere revisión específica.

#### **8.3.3.5. Implemented To-Be RESTful API and/or Serverless Backend Evidence**

El backend de HipoSim incorpora funcionalidades de administración de parámetros financieros desarrolladas con ASP.NET Core, Entity Framework Core y PostgreSQL. Durante el Sprint 4 se integraron el rol Administrador, las restricciones de acceso, la persistencia y actualización de la TEA referencial y los rangos del Bono del Buen Pagador, la previsualización del impacto financiero y el historial de modificaciones con documento de sustento.

La API dispone de `GET /api/parameters` para consultar los valores vigentes; `PUT /api/admin/parameters/annualEffectiveRate` y `PUT /api/admin/parameters/goodPayerBonusRanges` para actualizar los parámetros; `POST /api/admin/parameters/preview` para calcular una vista previa sin guardar cambios; y `GET /api/admin/parameters/history` para consultar las modificaciones registradas. Estas funcionalidades cuentan con pruebas automatizadas de autorización, validación de entradas, persistencia y previsualización.

| Evidencia | Alcance |
|---|---|
| [Backend PR #24](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-backEnd/pull/24) | Rol Administrador y autorización de rutas |
| [Backend PR #27](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-backEnd/pull/27) | Historial de parámetros y registro de modificaciones con documento de sustento (US12) |
| [Backend PR #30](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-backEnd/pull/30) | Persistencia y consulta pública de TEA y rangos del Bono del Buen Pagador |
| [Backend PR #33](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-backEnd/pull/33) | Actualización de tasas y rangos y previsualización del impacto financiero (US09–US11) |
| [Backend PR #34](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-backEnd/pull/34) | Integración de los avances de administración financiera desde `develop` hacia `main` |
| [Backend PR #35](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-backEnd/pull/35) | Documentación de escenarios BDD, trazabilidad con pruebas automatizadas y actualización del análisis estático |
| [Backend PR #23](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-backEnd/pull/23) | Instrumentación de eventos y herramientas EXP2 |

El corte previo documentó el [controlador de historial](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-backEnd/blob/777f655b462566a939c14a68937dabec7c1c8f6f/src/HipoSim.Api/Admin/ParameterHistoryController.cs#L8-L54), el [registro con documento de sustento](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-backEnd/blob/777f655b462566a939c14a68937dabec7c1c8f6f/src/HipoSim.Api/Admin/ParameterChangeLog.cs#L42-L85), las [pruebas de autorización](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-backEnd/blob/777f655b462566a939c14a68937dabec7c1c8f6f/tests/HipoSim.Api.Tests/AdminRoleTests.cs#L122-L206), las [pruebas de historial](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-backEnd/blob/777f655b462566a939c14a68937dabec7c1c8f6f/tests/HipoSim.Api.Tests/ParameterHistoryTests.cs#L114-L270) y la [configuración de Render](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-backEnd/blob/777f655b462566a939c14a68937dabec7c1c8f6f/render.yaml#L12-L48), todos en el commit `777f655`. Estas referencias conservan la trazabilidad histórica del Sprint 4; no sustituyen las evidencias de integración posteriores.

La documentación técnica del backend registra 13 escenarios de aceptación para US09–US11, de los cuales 12 están marcados como implementados y uno permanece pendiente. Estos escenarios están expresados en Gherkin y vinculados documentalmente con pruebas xUnit; no se ejecutan automáticamente como archivos `.feature`.

En cuanto al alcance funcional, los cambios de rangos del Bono del Buen Pagador se aplican a nuevas simulaciones mediante la consulta de los valores almacenados. Sin embargo, `POST /api/simulations` continúa requiriendo que el cliente envíe `annualEffectiveRate`. Por tanto, actualizar la TEA desde el panel administrativo no obliga automáticamente a todos los clientes a utilizar dicha tasa. Esta limitación se conserva como un comportamiento pendiente de US09.

Finalmente, la integración del código, las pruebas automatizadas y la publicación del servicio constituyen niveles de evidencia diferentes. El Capítulo VIII registra una comprobación funcional realizada el 3 de diciembre de 2026 contra una API local, pero ello no sustituye una validación equivalente de extremo a extremo en el entorno publicado. Los datos sintéticos o de demostración tampoco se consideran resultados experimentales observados en la sección 8.4.1.


#### **8.3.3.6. Team Collaboration Insights**

Durante el Sprint 4, AuraCode distribuyó las responsabilidades entre backend, frontend, Android y documentación experimental. Diego y Franco desarrollaron funcionalidades administrativas, parámetros financieros y mejoras móviles, mientras que Joaquín contribuyó al diseño experimental, las entrevistas, el análisis de resultados y la documentación de evidencias.

El equipo utilizó GitFlow, Pull Requests y pruebas automatizadas para asegurar la trazabilidad de los avances. Como aprendizaje principal, se identificó que una funcionalidad implementada no implica necesariamente una hipótesis validada. Queda pendiente completar las evidencias visuales y verificar las correcciones finales de UX.

### **Matriz de Evaluación Ética y de Impacto**

<p style="text-align: justify;">
  Evaluamos las consecuencias de HipoSim sobre los compradores de primera vivienda, los asesores inmobiliarios y las personas indirectamente afectadas. Conforme al Anexo F del Final Project Statement y al Student Outcome 4, distinguimos los beneficios esperados de los riesgos y establecemos acciones de diseño y verificación. La magnitud indicada es una apreciación cualitativa del riesgo, no una medición experimental. Las acciones pendientes no se presentan como funcionalidades ya verificadas.
</p>

| Dimensión / Criterio a Evaluar | Identificación de Riesgos e Impactos (Positivos y Negativos) | Evaluación del Impacto (¿A quién afecta y cuál es la magnitud?) | Estrategias de Mitigación y Acciones de Diseño |
|---|---|---|---|
| **1. Salud Pública y Seguridad** | **Positivo:** comparar cuotas y costos puede reducir la incertidumbre financiera. **Negativo:** una TEA, TCEA, gracia o bono incorrectos pueden favorecer decisiones de sobreendeudamiento y generar estrés económico. | Compradores y sus hogares. Magnitud alta: una decisión hipotecaria compromete ingresos durante años. | Mantener el carácter referencial de los resultados; verificar el motor con pruebas de regresión, mostrar el costo total y comprobar que US11 previsualice cambios sin publicarlos. No recomendar créditos como si fueran ofertas garantizadas. |
| **2. Inclusión y Accesibilidad** | **Positivo:** la web y Android amplían el acceso a información financiera. **Negativo:** tecnicismos, importes mal distribuidos, dispositivos limitados o interfaces incompatibles con tecnologías de asistencia pueden excluir usuarios. | Compradores con baja alfabetización financiera, discapacidad visual o acceso limitado a internet. Magnitud media-alta. | Aplicar WCAG 2.2, etiquetas accesibles, contraste, navegación por teclado y TalkBack; mantener ES/EN y explicar los indicadores en lenguaje sencillo. Verificar la presentación monetaria y los hallazgos pendientes de 6.3.3. |
| **3. Impacto Social y Cultural** | **Positivo:** el acceso a información comparable favorece decisiones autónomas. **Negativo:** el envío de datos a inmobiliarias sin consentimiento o el uso comercial discriminatorio puede perjudicar la confianza y autonomía. | Compradores, familias y asesores. Magnitud alta si se divulga información sin autorización. | Exigir consentimiento explícito (US21), limitar los leads a la inmobiliaria autorizada y evitar decisiones automatizadas de elegibilidad comercial a partir de datos sensibles. Utilizar datos ficticios durante las pruebas. |
| **4. Impacto Económico** | **Positivo:** reduce el esfuerzo de comparación de créditos y seguimiento de leads. **Negativo:** parámetros desactualizados o alterados pueden producir proyecciones erróneas; la pérdida de la base de datos interrumpe el servicio. | Compradores, inmobiliarias y equipo operador. Magnitud alta por el costo potencial de una decisión equivocada o de pérdida de datos. | Centralizar tasas y rangos (US09–US10), validar entradas, registrar la fuente y vigencia, previsualizar cambios (US11) y auditar versiones (US12). Ejecutar CI (DO1), controlar el despliegue (DO2) y verificar respaldos fuera de Render. |
| **5. Impacto Ambiental (Antrópico)** | **Positivo:** los reportes PDF y las consultas digitales pueden evitar algunas impresiones y desplazamientos. **Negativo:** cómputo, almacenamiento, telemetría y monitoreo permanente consumen energía. | Medio ambiente y operadores de infraestructura. Magnitud no cuantificada; impacto potencial acumulativo. | Evitar solicitudes redundantes, limitar eventos y retención, optimizar consultas y dimensionar el monitoreo a la necesidad real. Medir consumo y uso de recursos antes de afirmar reducciones de emisiones. |
| **6. Enfoque Global** | **Positivo:** el soporte bilingüe y el contrato REST facilitan la interoperabilidad. **Negativo:** la infraestructura cloud y la transferencia de información pueden introducir riesgos de privacidad, residencia de datos y diferencias regulatorias. | Usuarios y organizaciones que tratan datos del sistema. Magnitud alta si se incumplen obligaciones de protección de datos. | Revisar ubicación de servicios y transferencias conforme a la Ley N.° 29733; emplear HTTPS, secretos fuera del repositorio, control por roles y minimización de datos. No extrapolar los parámetros peruanos a otros mercados. |
| **7. Revelación de Peligros y Responsabilidad** | **Riesgo:** cambios no autorizados en tasas o acceso indebido a leads, credenciales o respaldos; pérdida de datos por caducidad de la base gratuita. **Positivo:** la auditoría y el registro de incidencias favorecen la rendición de cuentas. | Compradores, inmobiliarias y equipo. Magnitud alta o crítica según exposición y alcance de la incidencia. | Validar JWT y respuestas 401/403; restringir US09–US12 al administrador; conservar historial y evidencia sin exponer secretos. Ante un incidente, contener el servicio afectado, evaluar el alcance, informar a responsables y afectados según corresponda, corregir y verificar antes de reanudar. |

<p style="text-align: justify;">
  Como juicio profesional, priorizamos la exactitud financiera, la privacidad y la continuidad por encima de la rapidez de publicación. Las correcciones de precisión y empates descritas en 6.3.3 aportan evidencia de esta prioridad; los controles administrativos, el respaldo verificable y los resultados de los experimentos requieren sus propias evidencias. La liberación debe condicionarse a la ausencia de defectos críticos en cálculos y permisos, a la trazabilidad de cambios y a pruebas satisfactorias del alcance correspondiente. Esta evaluación se fundamenta en los principios de responsabilidad profesional del código de ética ACM/IEEE-CS y no constituye una certificación de cumplimiento normativo.
</p>

<div style="page-break-after: always;"></div>

### **8.3.4. To-Be Validation Interviews**

#### **8.3.4.1. Interview Design**

La validación To-Be de HipoSim tiene como propósito evaluar la interacción de usuarios reales con las funcionalidades implementadas, identificar dificultades de usabilidad y obtener evidencia para contrastar las preguntas experimentales definidas en las secciones 8.1 y 8.2.

El diseño experimental combinó tareas de usabilidad, observación de la interacción y preguntas de comprensión financiera. La validación cualitativa efectivamente documentada consistió en entrevistas presenciales y exploración guiada de la aplicación móvil en un entorno local. Esta modalidad favoreció la interacción directa de los compradores con la interfaz y permitió recoger sus explicaciones y comentarios durante el recorrido. Las observaciones cualitativas se distinguen de las mediciones estandarizadas previstas en las Experiment Cards.

**Objetivo de la validación**

Determinar si los compradores de primera vivienda pueden completar simulaciones hipotecarias, interpretar resultados financieros y comparar alternativas sin asistencia, así como evaluar si los asesores inmobiliarios pueden consultar y actualizar solicitudes de compradores correctamente y dentro del tiempo establecido.

**Segmentos y participantes**

| Segmento objetivo | Muestra piloto propuesta | Funcionalidades evaluadas | Experimentos relacionados |
|---|---|---|---|
| Compradores de primera vivienda | 5 participantes | Simulación, cronograma, indicadores financieros, comparación de escenarios y exploración del reporte PDF | E01, E02, E03 y E04 |
| Asesores inmobiliarios | 2 participantes | Dashboard, bandeja de leads, ficha del comprador y actualización de solicitudes | E05 |

La validación con compradores documentada en esta entrega reunió a cuatro participantes: César Honorio y Gustavo Honorio el domingo 29 de noviembre de 2026, y Alec Azcarruz y Dannfer Marrufo el lunes 30 de noviembre de 2026. Las sesiones se desarrollaron presencialmente, utilizando la aplicación móvil disponible en un entorno local para facilitar la exploración directa y la conversación con cada entrevistado. La muestra de cinco compradores y las mediciones estandarizadas descritas a continuación corresponden al diseño de los experimentos, y no deben confundirse con el alcance de las entrevistas efectuadas.

Las entrevistas previas a Carlos Pebe y Selene Carhuayo se consideran evidencia cualitativa preliminar del Capítulo VI. No se contabilizarán automáticamente como nuevas sesiones To-Be ni como cumplimiento del criterio temporal de E05.

**Condiciones generales**

1. Explicar el propósito académico de la actividad, solicitar la participación voluntaria y respetar la preferencia de los entrevistados de no realizar grabaciones audiovisuales.
2. Identificar el entorno de interacción y la fecha de la sesión; en las entrevistas documentadas se utilizó una ejecución local de la aplicación móvil.
3. Utilizar los mismos datos y consignas para los participantes de un mismo segmento.
4. Evitar explicar el funcionamiento de los controles durante las tareas evaluadas. Si un participante solicita o recibe ayuda, registrar el momento y el tipo de asistencia.
5. Cronometrar cada tarea desde la indicación del moderador hasta su finalización, abandono o interrupción.
6. Registrar errores, dificultades, pasos incompletos y comentarios relevantes, diferenciando observación de interpretación.
7. No solicitar datos hipotecarios reales ni compartir información personal con inmobiliarias. Se utilizarán casos y solicitudes ficticias preparados para la validación.
8. Conservar las evidencias únicamente para el uso académico autorizado, respetando las preferencias de consentimiento de cada participante.

**Diseño de tareas: compradores de primera vivienda**

| Código | Actividad solicitada | Evidencia esperada | Experimento |
|---|---|---|---|
| C01 | Completar una simulación hipotecaria utilizando los datos de referencia entregados. | Resultado generado, tiempo empleado, errores y ayudas recibidas. | E01 |
| C02 | Consultar el resultado financiero y el cronograma de pagos. | Registro de navegación y respuestas al cuestionario financiero. | E02 |
| C03 | Guardar escenarios y comparar dos alternativas con distinta cuota mensual y costo total. | Selección de la menor cuota y del menor costo total, tiempo y errores. | E03 |
| C04 | Comparar tres escenarios, incluyendo una situación con valores mínimos empatados. | Identificación correcta de los valores mínimos y empates. | E03 |
| C05 | Explorar libremente las opciones disponibles después de completar la simulación. | Observación de uso espontáneo del reporte PDF y comentarios posteriores. | E04 |

El moderador entregará un caso común con precio del inmueble, cuota inicial, plazo, tasa y, cuando corresponda, condiciones de gracia. Los valores concretos y los resultados esperados se fijarán antes de iniciar las sesiones, utilizando una versión identificada del simulador.

En las tareas de comparación se prepararán escenarios que permitan comprobar si el participante distingue la menor cuota mensual del menor costo total. También se incluirá un caso de empate para evaluar el comportamiento corregido de US07.

Para E04 no se solicitará directamente descargar un PDF durante la fase de observación espontánea. La frecuencia de exportación se analizará mediante los eventos definidos en 8.2, mientras que la entrevista permitirá conocer los motivos de uso o desuso.

**Cuestionario de comprensión financiera: E02**

Después de consultar los resultados y el cronograma de un caso común, cada comprador responderá las siguientes preguntas sin recibir explicaciones adicionales:

| Código | Pregunta | Concepto evaluado |
|---|---|---|
| P01 | ¿Qué parte de una cuota corresponde a amortización del capital y qué efecto tiene sobre el saldo pendiente? | Amortización |
| P02 | ¿Qué representan los intereses dentro del cronograma de pagos? | Intereses |
| P03 | ¿Qué indica la TCEA y por qué puede ser diferente de la tasa de interés utilizada en el crédito? | TCEA |
| P04 | ¿Cómo interpretarías el VAN que presenta la simulación? | VAN |
| P05 | ¿Qué representa la TIR mostrada en los resultados? | TIR |
| P06 | ¿Qué información permite identificar el costo total del financiamiento? | Costo total |

Antes de realizar las sesiones se preparará una clave de respuestas basada en el caso y la versión evaluada. Cada respuesta será calificada como correcta o incorrecta mediante criterios definidos previamente.

El resultado individual será un puntaje de cero a seis respuestas correctas. Para E02 se conservará el criterio establecido en la Experiment Card: al menos cuatro de los cinco compradores deberán responder correctamente cinco o más preguntas.

**Diseño de tareas: asesores inmobiliarios**

| Código | Actividad solicitada | Evidencia esperada | Experimento |
|---|---|---|---|
| A01 | Ingresar al portal y localizar una solicitud de referencia en la bandeja de leads. | Solicitud encontrada, tiempo, errores y ayudas. | E05 |
| A02 | Abrir la ficha del comprador y consultar los datos financieros disponibles. | Identificación de la información solicitada y dificultades observadas. | E05 |
| A03 | Actualizar el estado de la solicitud según el caso proporcionado. | Cambio correctamente registrado y tiempo total de la tarea. | E05 |

Cada asesor utilizará una cuenta de prueba autorizada y una solicitud ficticia preparada previamente. Las tareas de consulta y actualización se evaluarán como un recorrido continuo.

Según el criterio definido en E05, ambos asesores deberán completar correctamente el recorrido sin asistencia y en un máximo de tres minutos por participante. Las dificultades adicionales se documentarán como hallazgos de usabilidad.

**Entrevista posterior a las tareas**

Al finalizar la observación, se realizará una entrevista breve con preguntas abiertas.

*Preguntas para compradores:*

1. ¿Qué parte de la simulación te resultó más sencilla y cuál te generó dificultades?
2. ¿Hubo algún indicador financiero que no comprendieras completamente?
3. ¿Qué información utilizaste para decidir entre los escenarios comparados?
4. ¿Qué utilidad tendría para ti guardar una simulación o disponer de un reporte PDF?
5. ¿Qué cambiarías para sentirte más seguro al tomar una decisión hipotecaria con HipoSim?

*Preguntas para asesores:*

1. ¿Qué tan sencillo resultó encontrar y consultar una solicitud?
2. ¿Qué información financiera consideras más útil para atender al comprador?
3. ¿Encontraste dificultades al modificar el estado de una solicitud?
4. ¿Qué funcionalidades mejorarían tu proceso de seguimiento comercial?
5. ¿Utilizarías una plataforma como HipoSim en tu trabajo y por qué?

**Medidas y criterios de evaluación**

| Experimento | Medición | Criterio definido en 8.1 y 8.2 |
|---|---|---|
| E01 | Compradores que completan la simulación sin asistencia; tiempo, errores y ayudas. | Al menos 4 de 5 participantes completan correctamente la simulación sin asistencia. |
| E02 | Número de respuestas correctas en el cuestionario financiero. | Al menos 4 de 5 participantes obtienen 5 o más respuestas correctas de 6. |
| E03 | Compradores que identifican correctamente la menor cuota, el menor costo total y los empates. | Al menos 4 de 5 participantes identifican ambas alternativas y los empates presentados. |
| E04 | Sesiones con exportación espontánea de PDF y motivos declarados de uso o desuso. | Exploratorio; no se establece un umbral de éxito cuantitativo. |
| E05 | Éxito y tiempo del recorrido de consulta y actualización de leads. | Ambos asesores completan correctamente en 3 minutos o menos, sin asistencia. |

El guardado espontáneo y el retorno de compradores del experimento E06 se medirán mediante los registros y eventos establecidos en 8.2; no se considerará que guardar un escenario por indicación del moderador demuestra retención.

**Registro de observaciones y evidencias**

Para cada participante se preparará una ficha individual con los siguientes campos:

| Campo | Información por registrar |
|---|---|
| Identificador | Código anónimo y segmento del participante |
| Contexto | Fecha, duración, versión, dispositivo y entorno |
| Consentimiento | Participación voluntaria y alcance del registro de observaciones |
| Tareas | Resultado, tiempo, errores y asistencia de cada tarea |
| Comprensión | Respuestas y puntaje de E02, si corresponde |
| Comparación | Alternativas seleccionadas y reconocimiento de empates |
| Percepción | Respuestas relevantes de la entrevista posterior |
| Hallazgos | Dificultades observadas, impacto y mejora propuesta |
| Evidencias | Resumen de entrevista y notas de observación disponibles |
| Relación experimental | Experiment Card y pregunta experimental asociada |

Las fichas, evidencias y resultados de las sesiones efectivamente realizadas se incorporarán en 8.3.4.2. Interview Record.

El análisis correspondiente se presenta en 8.4, contrastando las medidas disponibles con los criterios de éxito y registrando las limitaciones de la muestra. Si se realizan menos sesiones que las planificadas, se indicará la cantidad efectivamente evaluada y no se presentarán conclusiones generalizables.


#### **8.3.4.2. Interview Record**

Esta sección documenta **cuatro entrevistas presenciales a compradores de primera vivienda realizadas los días 29 y 30 de noviembre de 2026**. Las sesiones se efectuaron con la aplicación móvil de HipoSim ejecutándose localmente, para ofrecer una interacción directa y cómoda con sus funcionalidades. Por preferencia y comodidad de los participantes, **no se realizaron grabaciones de video**; la evidencia cualitativa está constituida por los registros narrativos de cada entrevista y las observaciones descritas en este apartado.

**Participantes y contexto de las sesiones**

| Código | Participante | Edad | Fecha | Modalidad y entorno | Perfil relevante |
|---|---|---:|---|---|---|
| COM-01 | César Honorio| 23 | 29/11/2026 | Presencial; aplicación móvil local | Primer comprador, conocimientos financieros básicos |
| COM-02 | Gustavo Honorio | 24 | 29/11/2026 | Presencial; aplicación móvil local | Primer comprador, sin experiencia previa con simuladores |
| COM-03 | Alec Azcarruz | 25 | 30/11/2026 | Presencial; aplicación móvil local | Experiencia previa con simuladores de préstamos |
| COM-04 | Dannfer Marrufo | 21 | 30/11/2026 | Presencial; aplicación móvil local | Conocimientos financieros provenientes de experiencias familiares |

Las cuatro entrevistas aportan información cualitativa sobre facilidad de uso, interpretación de resultados y comparación hipotecaria. Al haberse utilizado escenarios de exploración diferentes, los comentarios no constituyen puntuaciones de una prueba controlada común. La distinción entre hallazgos cualitativos y criterios experimentales se desarrolla en 8.4.1.

##### Registro COM-01: César Honorio

**Perfil y contexto.** César tiene 23 años, reside en San Juan de Lurigancho y manifestó interés en comprar un departamento en los próximos años. No había utilizado previamente un simulador hipotecario. Consideró prioritarios la cuota mensual, el costo total, la cuota inicial y los beneficios estatales.

**Actividades y observaciones.** Según su resumen, realizó una simulación de una vivienda de **S/ 280 000**, con inicial de **S/ 42 000** y plazo de **20 años**, obteniendo una cuota aproximada de **S/ 1 900**. Valoró la sencillez del formulario, pero tuvo dudas sobre los requisitos del **Bono del Buen Pagador**. Al revisar el cronograma interpretó amortización, intereses y reducción del saldo pendiente, aunque mostró incertidumbre acerca de los gastos incluidos en la **TCEA**. En la comparación distinguió que ampliar el plazo puede reducir la cuota y aumentar el costo total. Consideró útil ver alternativas simultáneas y distinguir importes mínimos por color.

**Hallazgos y oportunidades de mejora.** Explicar los requisitos de acceso al bono; aclarar qué componentes incorpora la TCEA; explicar la razón de los empates en los indicadores mínimos.



##### Registro COM-02: Gustavo Honorio

**Perfil y contexto.** Gustavo Honorio tiene 24 años y evalúa adquirir su primera vivienda. Declaró no tener experiencia anterior con simuladores de préstamos ni conocimientos previos sobre hipotecas. Consideró importantes la cuota mensual y los costos asociados al financiamiento.

**Actividades y observaciones.** Describió la aplicación como sencilla y cómoda; destacó que visualizar anticipadamente los costos le genera mayor tranquilidad. Durante la comparación, identificó una alternativa de **S/ 150 000 a 20 años** como la de menor cuota mensual, con **S/ 943,15** según el resumen aportado. Reconoció valores mínimos empatados y valoró el resaltado mediante colores. Manifestó preferencia por la alternativa de menor pago mensual y no reportó dificultades específicas.

**Hallazgos y oportunidades de mejora.** La visualización de importes favoreció la percepción de claridad y confianza. No se registró una mejora específica propuesta por este participante.




##### Registro COM-03: Alec Azcarruz

**Perfil y contexto.** Alec Azcarruz tiene 25 años, reside en San Juan de Miraflores y manifestó interés en tener una vivienda propia. Señaló experiencia previa en simuladores y consideró importantes la tasa y el plazo para estimar el costo del crédito.

**Actividades y observaciones.** Realizó y comparó **tres escenarios**. Describió la simulación como clara y de pasos accesibles. Identificó una alternativa asociada a una vivienda en **San Isidro** como de menor cuota, cercana a **S/ 2 000**, frente a otra alternativa en **La Molina** de cuota aproximada de **S/ 4 000**. Mostró dificultades con amortización, intereses, TCEA y otros conceptos; aun así, reconoció que prolongar el plazo puede aumentar intereses y costo total aunque reduzca la cuota mensual.

**Hallazgos y oportunidades de mejora.** Incorporar explicaciones simples para los indicadores financieros y, como información complementaria de los inmuebles, datos como los **metros cuadrados**.




##### Registro COM-04: Dannfer Marrufo

**Perfil y contexto.** Dannfer Marrufo tiene 21 años, está interesado en independizarse y señaló conocimientos sobre préstamos por experiencias familiares y cálculos propios. Consideró relevantes cuota mensual, interés, plazo y costo total.

**Actividades y observaciones.** Valoró la facilidad de simulación y el detalle de los resultados. Comparó alternativas asociadas a **Surco, Miraflores y San Isidro**, y consideró útil compartir simulaciones con inmobiliarias. Según el resumen, mostró conocimiento general de amortización, intereses, TCEA, VAN y TIR. Identificó una alternativa de **25 años** como la de cuota más baja y una vivienda en **Miraflores** como la de menor costo total, prefiriendo esta última por su ahorro a largo plazo. Reconoció empates entre valores mínimos.

**Hallazgos y oportunidades de mejora.** Revisar la estética y combinación de colores sin perder el detalle de la información presentada.



##### Síntesis de los registros presenciales

Los cuatro compradores destacaron aspectos favorables de la navegación, la consulta de resultados y la comparación de alternativas. Se observaron diferencias en la comprensión de conceptos financieros: César manifestó dudas sobre la TCEA y los requisitos del Bono del Buen Pagador, Alec solicitó mayor claridad en varios indicadores, mientras que Dannfer expresó mayor familiaridad con ellos. Las recomendaciones surgidas de la interacción se relacionan con la explicación de indicadores, el contexto de los beneficios estatales, la legibilidad de la comparación y la información complementaria de los inmuebles.

Las entrevistas se documentaron mediante registros descriptivos de las interacciones presenciales, sin soporte audiovisual. El análisis transversal, la correspondencia con E01–E06 y los límites de inferencia se presentan en 8.4 para evitar reiterar aquí la misma evaluación.

## **8.4. Experiment Aftermath & Analysis**

### **8.4.1. Analysis and Interpretation of Results**

#### Alcance y método de análisis

La validación To-Be con compradores comprendió cuatro entrevistas presenciales con interacción directa con la aplicación móvil de HipoSim ejecutada localmente: César Honorio y Gustavo Honorio el **29 de noviembre de 2026**, y Alec Azcarruz y Dannfer Marrufo el **30 de noviembre de 2026**. La modalidad se eligió para facilitar la exploración de la aplicación y respetar la comodidad de los participantes. Por esa razón, no se realizaron grabaciones audiovisuales; la evidencia utilizada en este análisis consiste en los resúmenes narrativos documentados en 8.3.4.2.

Se aplicó un **análisis descriptivo por codificación de menciones explícitas** en las cuatro fichas: (a) valoración favorable de uso o claridad, (b) exploración o comparación de escenarios, (c) dudas expresas sobre conceptos financieros, (d) reconocimiento explícito de empates, (e) propuesta de incorporar características de inmuebles y (f) sugerencia de revisar la presentación visual. Para cada indicador se contabilizó como una mención por participante, aun cuando su ficha incluyera varios comentarios sobre el tema. El denominador fue **n = 4 entrevistas**, por lo que el porcentaje descriptivo se calculó como `menciones documentadas / 4 × 100`.

**Estos porcentajes expresan la frecuencia de hallazgos documentados, no porcentajes de éxito en las tareas estandarizadas de E01–E03.** La ausencia de una mención no equivale a una respuesta incorrecta ni demuestra que el usuario no haya realizado determinada acción. Los resultados no son generalizables a la población de compradores de primera vivienda.

#### Resultados descriptivos de las entrevistas

| Indicador codificado a partir de los resúmenes | Frecuencia | Porcentaje descriptivo | Interpretación |
|---|---:|---:|---|
| Valoración favorable de la facilidad de uso o claridad de la simulación | 4 de 4 | **100 %** | Los cuatro entrevistados describieron favorablemente la interacción o la presentación de resultados. |
| Comparación o interpretación comparativa de alternativas hipotecarias | 4 de 4 | **100 %** | La comparación formó parte de la exploración descrita en las cuatro fichas. |
| Dudas explícitas sobre conceptos o condiciones financieras | 2 de 4 | **50 %** | César y Alec reportaron dificultades específicas de interpretación. |
| Reconocimiento expreso de valores mínimos empatados | 2 de 4 | **50 %** | Los registros de Gustavo y Dannfer mencionan identificación de empates. |
| Propuesta de incluir características adicionales del inmueble | 1 de 4 | **25 %** | Alec sugirió incorporar información como el área en metros cuadrados. |
| Recomendación expresa de revisar colores o presentación visual | 1 de 4 | **25 %** | Dannfer planteó una mejora estética de la interfaz. |

*Fuente: elaboración propia a partir de los cuatro registros de 8.3.4.2. Los porcentajes se calculan sobre menciones documentadas; no representan indicadores de comportamiento instrumentado ni inferencias estadísticas.*

#### Interpretación de la experiencia de simulación (E01)

Los cuatro compradores describieron positivamente al menos un aspecto del uso de HipoSim. César destacó la sencillez del formulario; Gustavo consideró cómoda y clara la experiencia; Alec valoró los pasos accesibles de la simulación; y Dannfer destacó la facilidad para consultar resultados financieros. La frecuencia descriptiva de **4/4 (100 %)** muestra consistencia de la percepción favorable dentro de este grupo, pese a sus distintos antecedentes.

El hallazgo respalda cualitativamente la facilidad de uso **percibida**, pero no demuestra el criterio de E01 de completar una simulación sin asistencia: las fichas no fueron elaboradas como registros estandarizados de ayudas, errores y tiempos. En términos de producto, la evidencia aconseja **conservar el flujo principal** mientras se mejora la comprensión de los datos mostrados.

#### Interpretación de la comprensión financiera (E02)

La experiencia de navegación favorable coexistió con dudas conceptuales en **2/4 entrevistas (50 %)**. César expresó incertidumbre sobre los gastos comprendidos en la **TCEA** y los requisitos del **Bono del Buen Pagador**. Alec mostró dificultades relacionadas con la amortización, los intereses, la TCEA y otros indicadores. Dannfer manifestó mayor familiaridad con conceptos como VAN y TIR; Gustavo destacó la claridad de los importes sin que su registro contenga un cuestionario financiero puntuado.

El resultado evidencia una **brecha entre facilidad de uso y comprensión financiera**. La recomendación prioritaria es incorporar ayudas breves y contextualizadas sobre TCEA, amortización, intereses, VAN, TIR, costo total y condiciones de elegibilidad de beneficios. El **50 %** refleja dificultades expresas en las entrevistas, no el porcentaje de respuestas incorrectas del cuestionario E02. No es posible aplicar el umbral de cuatro participantes con al menos cinco respuestas correctas de seis a partir de estos resúmenes.

#### Interpretación de la comparación de escenarios (E03)

Las cuatro fichas contienen comparaciones o interpretaciones comparativas. César explicó el efecto del plazo sobre cuota y costo total; Gustavo identificó una cuota menor y valores mínimos empatados; Alec comparó tres alternativas y distinguió diferencias entre pagos mensuales; y Dannfer identificó que la alternativa de cuota más baja podía diferir de la de menor costo total, además de reconocer empates.

En **2/4 registros (50 %)** se menciona explícitamente el reconocimiento de empates: Gustavo y Dannfer. Esta frecuencia no permite afirmar que los demás participantes fallaran, puesto que las comparaciones se realizaron con escenarios distintos y no existe una clave común de respuestas. Los hallazgos sustentan la utilidad **percibida** de la comparación y la importancia de explicar visualmente que la cuota mensual más baja no siempre implica el menor costo total.

#### Lectura complementaria del segmento inmobiliario (E05)

Las entrevistas documentadas en el Capítulo VI con Carlos Pebe y Selene Carhuayo aportan una perspectiva complementaria sobre navegación, consulta de leads y utilidad comercial de la información financiera. Asimismo, identificaron interés en reactivar solicitudes descartadas y acceder a funciones de seguimiento desde dispositivos móviles. Estas observaciones sustentan la pertinencia de ERQ-05, ERQ-08 y ERQ-09, pero no son una prueba cronometrada del recorrido de E05 ni permiten atribuirle una tasa de éxito.

#### Indicadores que requieren eventos de uso (E04, E06 y seguimiento)

El análisis de entrevistas no proporciona una secuencia verificable de `simulation_completed` y `pdf_exported` para calcular el uso espontáneo de PDF (**E04**), ni registros de `scenario_saved` y fechas de retorno para estimar las dos proporciones de **E06**. Del mismo modo, las preguntas ERQ-10 y ERQ-12 (tarjetas E11 y E12, previstas para la siguiente iteración) dependen de eventos y denominadores de sesiones definidos en 8.2. La ausencia de estos cálculos en las fichas presenciales no equivale a que los usuarios hayan dejado de exportar, guardar o contactar; indica que esas conductas no fueron cuantificadas mediante este instrumento.

#### Matriz consolidada de interpretación experimental

| Experimento | Evidencia efectivamente observada | Conclusión que permite la evidencia | Alcance respecto del criterio original |
|---|---|---|---|
| **E01: Simulación** | 4/4 valoraciones favorables de uso o claridad | Experiencia percibida favorable entre los entrevistados | No equivale a 4/5 finalizaciones sin asistencia |
| **E02: Comprensión** | 2/4 registros con dudas financieras explícitas | Existe una necesidad concreta de explicaciones accesibles | No equivale a una calificación de seis preguntas por persona |
| **E03: Comparación** | 4/4 fichas con comparación; 2/4 con empates expresos | La comparación es utilizada y el resaltado de mínimos requiere claridad | No equivale a 4/5 respuestas correctas bajo un caso común |
| **E04: PDF** | Sin secuencia instrumentada de exportación espontánea en las fichas | Las entrevistas no permiten estimar frecuencia de exportación | Indicador exploratorio no cuantificado |
| **E05: Leads** | Valoraciones cualitativas de dos profesionales | Utilidad percibida de la gestión y oportunidades de mejora | Sin registro uniforme de tareas en ≤3 minutos |
| **E06: Guardado y retorno** | Sin seguimiento longitudinal de usuarios en las fichas | Las entrevistas no permiten evaluar retención | Umbrales de 25 % y 20 % no contrastados |
| **E07: Distribución visual** | H-10 integrado y comprobado visualmente en emulador (6.4.2.4) | La mejora está disponible para una evaluación comparativa | Sin tiempos, errores ni valoraciones comparativas de usuarios |
| **E08: Precisión uniforme** | H-09 implementado parcialmente; permanece un importe sin decimales | La variante uniforme requiere completar la corrección | Sin contraste de percepciones entre versiones |
| **E09: Reactivación** | Interés cualitativo registrado en entrevista de asesores | Se justifica evaluar el prototipo | Sin prueba de tres asesores ni tiempos registrados |
| **E10: Gestión móvil de leads** | Interés cualitativo registrado en entrevistas | Se justifica probar el portal responsivo | Sin medición estandarizada desde smartphones |
| **E11: Gracia y envío** | Sin datos reales elegibles de uso y envío por grupo | Resultado indeterminado | Umbrales no contrastados |
| **E12: Conversión a contacto** | Instrumentación documentada; sin secuencia verificable de eventos reales | Resultado indeterminado | Umbral del 10 % no contrastado |

La interpretación distingue las **frecuencias descriptivas de hallazgos** de los **criterios de aceptación experimentales**. No se acepta ni rechaza una hipótesis cuantitativa únicamente por una opinión favorable o por una mención narrativa.

#### Implicaciones para el producto y conclusión

El análisis sustenta tres líneas de mejora: **(1)** incorporar explicaciones financieras y requisitos del Bono del Buen Pagador; **(2)** reforzar la lectura de cuotas, costos y mínimos empatados sin alterar la sencillez percibida del flujo; y **(3)** evaluar solicitudes puntuales sobre información de inmuebles, accesibilidad visual y seguimiento comercial según su relevancia para cada segmento.

En conclusión, los compradores entrevistados reconocieron valor en la simulación y la comparación, pero la comprensión financiera fue desigual. El aporte de estas sesiones es identificar **qué funciona favorablemente a nivel perceptivo y dónde aparecen dificultades concretas**, sin confundir ese aprendizaje con la demostración de los umbrales de éxito de las seis Experiment Cards de esta iteración. Este resultado fundamenta la repriorización del Question Backlog presentada en 8.4.2.

### **8.4.2. Re-scored and Re-prioritized Question Backlog**

#### Objetivo de la repriorización

Después de revisar las observaciones de las entrevistas To-Be, se actualiza provisionalmente el Question Backlog de HipoSim con el propósito de orientar las siguientes actividades de aprendizaje experimental.

Se mantiene el modelo de priorización definido en 8.1.4:

**Total Score = (6 - C) + R + IM + IN**

Donde C representa Confidence, R representa Risk, IM representa Impact e IN representa Interest. Cada dimensión se valora de 1 a 5.

Una menor confianza aumenta la necesidad de investigar una pregunta. En caso de empate se consideran, sucesivamente, riesgo, impacto, interés y dependencias.

Las valoraciones actualizadas son juicios de priorización basados en los hallazgos disponibles. No deben interpretarse como métricas experimentales ni resultados estadísticos.

#### Cambios en el conocimiento disponible

Las entrevistas presenciales aportan evidencia cualitativa sobre la experiencia de simulación y el uso de la comparación hipotecaria. Por ello se propone elevar provisionalmente la confianza de ERQ-01 y ERQ-03 de 2 a 3.

Este ajuste expresa una mayor familiaridad con el comportamiento observado, pero no constituye confirmación de sus hipótesis.

Las demás preguntas conservan su puntuación inicial. En particular, las dificultades financieras explícitas en **2/4 entrevistas (50 %)** aconsejan no incrementar la confianza de ERQ-02: la mejora de comprensión sigue siendo prioritaria. Los indicadores de frecuencia de uso y retención no se reemplazan con menciones de entrevista.

#### Question Backlog repriorizado

| Orden | ID | Pregunta resumida | C | R | IM | IN | Total | Prioridad |
|---|---|---|---:|---:|---:|---:|---:|---|
| 1 | ERQ-01 | Finalización de simulación sin asistencia | 3 | 5 | 5 | 5 | 18 | Alta |
| 2 | ERQ-03 | Identificación de alternativas de menor costo | 3 | 5 | 5 | 5 | 18 | Alta |
| 3 | ERQ-05 | Eficiencia en gestión inmobiliaria | 3 | 5 | 5 | 5 | 18 | Alta |
| 4 | ERQ-02 | Comprensión de indicadores financieros | 2 | 5 | 5 | 4 | 18 | Alta |
| 5 | ERQ-04 | Uso y utilidad de los reportes PDF | 1 | 3 | 4 | 5 | 17 | Alta |
| 6 | ERQ-12 | Conversión de simulaciones a contacto | 3 | 4 | 5 | 4 | 16 | Media |
| 7 | ERQ-11 | Guardado de escenarios y retorno | 2 | 4 | 4 | 4 | 16 | Media |
| 8 | ERQ-06 | Legibilidad al comparar tres escenarios | 3 | 3 | 4 | 4 | 14 | Media |
| 9 | ERQ-07 | Consistencia de precisión monetaria | 4 | 3 | 4 | 4 | 13 | Media |
| 10 | ERQ-10 | Uso del periodo de gracia | 2 | 3 | 3 | 3 | 13 | Media |
| 11 | ERQ-08 | Reactivación de solicitudes descartadas | 2 | 2 | 3 | 4 | 13 | Media |
| 12 | ERQ-09 | Acceso móvil para asesores | 2 | 2 | 3 | 3 | 12 | Media |

**Nota metodológica:** ERQ-01 y ERQ-03 reciben un ajuste provisional de confianza. Los puntajes restantes mantienen sus valores originales. El orden de preguntas empatadas se establece conforme a los criterios descritos en 8.1.4 y sus dependencias funcionales.

#### Comparación entre puntuaciones iniciales y revisadas

| Pregunta | Puntuación inicial | Puntuación revisada | Variación | Justificación |
|---|---:|---:|---:|---|
| ERQ-01 | 19 | 18 | -1 | Valoraciones favorables de uso en 4/4 entrevistas; no mide autonomía |
| ERQ-03 | 19 | 18 | -1 | Comparación descrita en 4/4 entrevistas; no mide exactitud controlada |
| ERQ-02 | 18 | 18 | 0 | Dudas financieras expresas en 2/4 entrevistas |
| ERQ-05 | 18 | 18 | 0 | Sin mediciones adicionales de tiempos y asistencia |
| ERQ-04 | 17 | 17 | 0 | Sin datos verificados de exportación espontánea |
| ERQ-06, ERQ-07, ERQ-08, ERQ-09, ERQ-10, ERQ-11 y ERQ-12 | Sin modificación respecto de 8.1.4 | Sin modificación | 0 | No se recalifican sin evidencias específicas |

La disminución de un punto en ERQ-01 y ERQ-03 refleja únicamente una propuesta analítica de aumento de confianza. No es un acuerdo acreditado del equipo ni implica validación de hipótesis. El riesgo y el impacto permanecen invariantes.

#### Interpretación de prioridades

Las preguntas de mayor prioridad siguen concentradas en las funcionalidades esenciales de HipoSim: simulación hipotecaria, comparación de escenarios, comprensión financiera y gestión de leads.

ERQ-02 conserva especial relevancia porque las entrevistas muestran dificultades concretas para interpretar la TCEA y otros indicadores. Se recomienda diseñar y evaluar explicaciones contextuales antes de considerar que la información presentada es plenamente comprensible.

ERQ-04 mantiene una necesidad elevada de aprendizaje por la ausencia de datos sobre la utilización espontánea del reporte PDF.

Las preguntas ERQ-11 y ERQ-12 permanecen con prioridad media y requieren registros reales de comportamiento para contrastar las hipótesis de retención y conversión.

Las preguntas de mejora visual y seguimiento comercial se mantienen en el backlog, aunque su evaluación puede organizarse después de completar las mediciones relacionadas con las funciones principales.

#### Próximas acciones de experimentación

| Acción | Preguntas vinculadas | Evidencia necesaria |
|---|---|---|
| Aplicar tareas estandarizadas a compradores en una nueva medición | ERQ-01, ERQ-02, ERQ-03 | Tareas, tiempos, ayudas y respuestas individuales |
| Evaluar explicaciones de indicadores financieros | ERQ-02 | Cuestionario de comprensión repetible |
| Analizar el uso espontáneo de PDF | ERQ-04 | Eventos de simulación y exportación por sesión |
| Medir la gestión de leads con asesores | ERQ-05 | Ejecución de tareas, errores y tiempos |
| Verificar guardado y retorno | ERQ-11 | Eventos y registros longitudinales excluyendo pruebas |
| Verificar conversiones a contacto (E12) | ERQ-12 | Eventos reales y denominadores consistentes |
| Ejecutar las tarjetas E07 a E11 de la siguiente iteración | ERQ-06, ERQ-07, ERQ-08, ERQ-09 y ERQ-10 | Tareas, tiempos y valoraciones con prototipos (E07 a E10) y eventos de gracia (E11) |

#### Conclusión de la repriorización

La revisión del Question Backlog mantiene la atención en las funcionalidades principales y en las incertidumbres relacionadas con las decisiones financieras de los compradores.

Los resultados cualitativos permiten orientar las siguientes investigaciones, pero no reemplazan los criterios de éxito de las Experiment Cards.

La repriorización expresa el conocimiento alcanzado durante esta entrega y podrá revisarse en una nueva iteración cuando existan mediciones comparables y registros de uso verificables.

## **8.5. Continuous Learning**

### **8.5.1. Shareback Session Artifacts: Learning Workflow**

El Shareback sintetiza los aprendizajes de 8.4 y los transforma en insumos para decidir nuevas mejoras. Este apartado sistematiza los artefactos transferibles del ciclo XDPD, sin reproducir las fichas individuales de 8.3.4.2 ni atribuir acuerdos no documentados a una reunión.

#### Artefactos de transferencia de conocimiento

| Artefacto | Hallazgo comunicado | Trazabilidad |
|---|---|---|
| Registro de cuatro entrevistas presenciales de compradores | 4/4 valoraciones favorables de uso, 2/4 registros con dudas financieras y comparación descrita en 4/4 fichas | 8.3.4.2, COM-01–COM-04 |
| Registros del segmento inmobiliario | Utilidad percibida de la gestión de leads y demandas de movilidad/reactivación | 6.3.2 y 8.1.5, E05 |
| Matriz de interpretación experimental | Indicadores descriptivos codificados diferenciados de los umbrales experimentales; E04 y E06 sin eventos contrastados | 8.4.1 |
| Backlog de preguntas revisado | ERQ-01 y ERQ-03 revaloradas a C=3 a partir de las observaciones; ERQ-02 se mantiene C=2 | 8.4.2 |
| Diseño de seguimiento por eventos | Métricas y exclusiones necesarias para E04, E06, E11 y E12 | 8.2.3 y 8.2.8 |

#### Registro de aprendizajes y acciones susceptibles de decisión

| Aprendizaje | Evidencia concreta | Acción para deliberación | Verificación requerida |
|---|---|---|---|
| La facilidad de uso fue valorada favorablemente en 4/4 fichas | COM-01–COM-04 | Conservar el flujo base mientras se ensaya la ayuda contextual | E01 con tareas uniformes y registro de asistencia |
| Se registraron dudas financieras explícitas en 2/4 fichas | COM-01 y COM-03 | Evaluar microexplicaciones sobre TCEA, intereses y amortización | E02 con seis respuestas y puntuación por participante |
| Las cuatro fichas describen comparación y dos identifican empates | COM-01–COM-04 | Clarificar mínimos y empates; probar escenarios comparables | E03 con caso común y clave de resultados |
| Se valora el contexto inmobiliario y los beneficios | COM-01, COM-03 y entrevistas de asesores | Evaluar información de BBP, área de inmuebles y reactivación de leads | Pruebas de utilidad y viabilidad con ambos segmentos |
| La medición conductual no está acreditada | Matriz E04/E06 y plan EXP2 | Validar la calidad del tracking antes de priorizar cambios por frecuencia de uso | Eventos reales, periodo, exclusiones y denominadores |

Las acciones de esta matriz son **recomendaciones surgidas del análisis**, no acuerdos ejecutados ni historias aceptadas. Su conversión a Product Backlog requiere una decisión registrada por el equipo.

#### Learning Workflow y situación de la sesión

El flujo de aprendizaje considerado es: **evidencia → interpretación → socialización → decisión registrada → implementación → nueva medición**. Para que la actividad sea auditable, el artefacto de Shareback debe permitir identificar fecha, participantes, hallazgos presentados, decisiones, responsables y enlace de evidencia. Los insumos de aprendizaje están documentados en las secciones indicadas; no se confunden con acuerdos formales de equipo que no estén respaldados por un acta.

| Elemento de ejecución | Situación verificable en el informe |
|---|---|
| Fecha de referencia del plan | 2 de diciembre de 2026 |
| Material preparado | Entrevistas presenciales 8.3.4.2; interpretación 8.4.1; backlog 8.4.2 |
| Participantes, acuerdos, responsables y acta | No acreditados por los registros aportados |
| Soporte documental | Síntesis de aprendizajes y trazabilidad a entrevistas, tarjetas y backlog |

El aprendizaje transferible de esta iteración es la coexistencia de una percepción favorable de uso (4/4) con dificultades financieras explícitas (2/4): la claridad de la interfaz no asegura comprensión conceptual ni demuestra retención. Por ello, las siguientes decisiones deben apoyarse en mediciones acordes con cada Experiment Card, evitando presentar percepciones como porcentajes de éxito.

## **8.6. To-Be Software Platform Pre-launch**

### **8.6.1. About-the-Product Intro Video**

<p style="text-align: justify;">
  El video introductorio de HipoSim está orientado a compradores de primera vivienda y asesores inmobiliarios. Presentará el problema de comparar alternativas hipotecarias, la simulación referencial, la interpretación de cuotas y costos, el guardado y comparación de escenarios, y el contacto con inmobiliarias previa autorización. La demostración del panel administrativo se incluirá únicamente si se encuentra integrada y verificada en la versión de liberación.
</p>

| Elemento | Registro |
|---|---|
| Duración objetivo | 1 a 3 minutos, según el Anexo C del enunciado |
| Secuencia propuesta | Problema y propuesta de valor; demostración móvil; flujo del asesor; testimonios autorizados; invitación a conocer HipoSim |
| Evidencia audiovisual | Pendiente de grabación o incorporación del archivo final y su captura |
| Publicación | Pendiente de enlaces reales a Microsoft Stream y YouTube; incorporar en la Landing Page |

La pauta es una propuesta de edición; no acredita que el video haya sido grabado ni que se hayan obtenido testimonios de ambos segmentos.


### **8.6.2. Summary using Gees Framework**

El presente resumen consolida el recorrido de HipoSim desde la necesidad identificada hasta el aprendizaje experimental, relacionando el problema, la propuesta de valor, los incrementos de software, la evidencia y las decisiones que corresponden a una siguiente iteración. La síntesis presenta de manera trazable las dimensiones de problema, solución, evidencia, aprendizaje y evolución, sin introducir componentes metodológicos no definidos en los materiales del curso consultados.

| Elemento de síntesis | Aplicación a HipoSim | Evidencia o limitación |
|---|---|---|
| **Necesidad** | Compradores requieren comparar obligaciones hipotecarias con mayor claridad; asesores necesitan seguimiento ordenado de solicitudes. | Situación As-Is, 8.1.1; entrevistas del Capítulo VI. |
| **Propuesta de valor** | Simulación referencial, cronograma, comparación de escenarios y comunicación consentida con inmobiliarias. | Arquitectura funcional descrita en 8.1 y capítulos previos. |
| **Incrementos To-Be** | Soporte de administración e historial, consulta de parámetros y consumo Android, con integración parcial según componente. | 8.3.1–8.3.3; PR de backend y móvil referidos allí. |
| **Hipótesis de producto** | Finalizar simulaciones, comprender indicadores, elegir correctamente entre opciones, gestionar leads y volver a escenarios guardados. | Doce Experiment Cards (E01 a E06 en esta iteración y E07 a E12 para la siguiente), 8.1.5 y diseño 8.2. |
| **Evidencia observada** | Cuatro compradores aportan valoraciones favorables de uso (4/4), dos reportan dudas financieras (2/4) y las cuatro fichas describen comparación; dos entrevistas inmobiliarias completan la lectura cualitativa. | 8.3.4.2, 6.3.2 y 8.4.1. |
| **Resultado experimental** | Los porcentajes de menciones de 8.4.1 describen hallazgos; los criterios de E01–E03 y E05–E06 no se sustituyen por esas frecuencias, ni se estima E04 sin eventos. | Matriz de resultados 8.4.1. |
| **Aprendizaje y decisión pendiente** | Evaluar ayudas financieras, claridad de comparación y mediciones de uso antes de priorizar nuevas implementaciones. | Repriorización de preguntas 8.4.2 y Shareback 8.5.1. |

**Síntesis final.** HipoSim cuenta con una solución tecnológica que permite explorar distintas alternativas de financiamiento y organizar el seguimiento comercial. Las entrevistas respaldan cualitativamente la utilidad percibida de las funciones centrales y revelan una necesidad específica de mejorar la comprensión financiera. Al mismo tiempo, la revisión experimental demuestra que la evidencia observacional disponible no basta para decidir que las hipótesis alcanzaron sus umbrales. El aporte del ciclo XDPD es mantener conectados producto, incertidumbre y aprendizaje: conservar las capacidades verificadas, documentar las limitaciones y diseñar nuevas comprobaciones antes de transformar recomendaciones en compromisos de desarrollo.
