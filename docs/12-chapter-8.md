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

A partir de las evaluaciones heurísticas y las entrevistas de validación realizadas durante el desarrollo de HipoSim, se identificaron los siguientes hallazgos:

- La precisión monetaria es importante para comparar escenarios hipotecarios.
- El resaltado de valores mínimos debe representar correctamente los escenarios empatados.
- La distribución de información al comparar tres escenarios presenta oportunidades de mejora.
- Los asesores inmobiliarios valoran positivamente la facilidad de navegación y la gestión de leads.
- La información financiera de los compradores resulta útil para orientar el seguimiento comercial.
- Existe interés en retomar el seguimiento de solicitudes previamente descartadas.
- Los asesores inmobiliarios mostraron interés en el acceso desde dispositivos móviles.
- La demostración del aplicativo móvil para compradores recibió una valoración favorable por parte de los asesores entrevistados.

Asimismo, se han incorporado mecanismos de registro de eventos anónimos para complementar las evaluaciones cualitativas mediante información sobre el comportamiento de los usuarios.

#### Justificación de la experimentación

Aunque las funcionalidades implementadas permiten atender las principales necesidades identificadas durante el desarrollo, todavía existen incertidumbres relacionadas con la facilidad de uso, la comprensión de los resultados financieros, la utilidad de las funcionalidades y su contribución a los objetivos de los usuarios.

Por ello, se aplicará Experiment-Driven Development (XDPD) para identificar incertidumbres, formular preguntas experimentales, priorizar oportunidades de aprendizaje y diseñar experimentos que permitan obtener evidencia para orientar las siguientes decisiones de desarrollo.

### **8.1.2. Raw Material: Assumptions, Knowledge Gaps, Ideas, Claims**

A partir del análisis de la situación actual de HipoSim, las entrevistas de validación, las evaluaciones heurísticas y las funcionalidades implementadas, se identificaron las siguientes premisas que servirán como punto de partida para el planeamiento experimental.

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

Las preguntas formuladas serán incorporadas al Question Backlog, donde se priorizarán considerando su importancia para los segmentos objetivo, el impacto potencial sobre el producto y los criterios de priorización definidos en el Question Backlog.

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
| 6 | ERQ-06 | ¿Una mejor distribución visual facilita la comparación de tres escenarios? | Permite evaluar oportunidades de mejora en la legibilidad. | 3 | 3 | 4 | 4 | 14 | Media |
| 7 | ERQ-07 | ¿La precisión monetaria uniforme reduce inconsistencias percibidas? | Busca mejorar la consistencia de la información financiera. | 4 | 3 | 4 | 4 | 13 | Media |
| 8 | ERQ-08 | ¿La reactivación de solicitudes descartadas mejora el seguimiento comercial? | Permite evaluar una necesidad identificada durante las entrevistas. | 2 | 2 | 3 | 4 | 13 | Media |
| 9 | ERQ-09 | ¿Una interfaz móvil facilita la gestión de solicitudes por parte de los asesores? | Permite conocer el valor de acceder a la plataforma desde dispositivos móviles. | 2 | 2 | 3 | 3 | 12 | Media |
| 10 | ERQ-11 | ¿Los compradores guardan escenarios y vuelven a la aplicación? | Valida la hipótesis H4 de retención del Capítulo I. | 2 | 4 | 4 | 4 | 16 | Media |
| 11 | ERQ-12 | ¿Las simulaciones completadas terminan en contacto? | Valida la hipótesis H1 de conversión del Capítulo I. | 3 | 4 | 5 | 4 | 16 | Media |
| 12 | ERQ-10 | ¿Se usa el periodo de gracia y cómo se relaciona con el envío a inmobiliarias? | Permite decidir si la gracia merece más protagonismo en el formulario. | 2 | 3 | 3 | 3 | 13 | Media |

#### Justificación de la priorización

Las preguntas ERQ-01, ERQ-02 y ERQ-03 presentan niveles elevados de riesgo e impacto debido a su relación con la evaluación de créditos hipotecarios y la comprensión de las condiciones financieras.

Las preguntas ERQ-01 y ERQ-03 presentan la misma puntuación. Se establece inicialmente ERQ-01 como primera pregunta debido a que completar una simulación constituye un requisito previo para comparar escenarios hipotecarios.

Ante el empate de ERQ-05 y ERQ-02, se prioriza ERQ-05 por su mayor interés, dado que ambas presentan el mismo riesgo e impacto.

La pregunta ERQ-05 presenta una confianza inicial moderada debido a las valoraciones favorables obtenidas durante las entrevistas con asesores inmobiliarios. Sin embargo, todavía se requiere evidencia cuantitativa sobre la ejecución de tareas.

La pregunta ERQ-04 presenta una confianza inicial muy baja debido a que no se dispone de resultados suficientes sobre la frecuencia de uso de los reportes PDF. Su carácter exploratorio permite obtener información que contribuya a orientar futuras decisiones.

Las preguntas complementarias conservan una prioridad media y podrán ser abordadas durante posteriores iteraciones de experimentación.

#### Estructura del Question Backlog

El Question Backlog de HipoSim se organiza considerando dos perspectivas complementarias:

- **Broad Question Backlog:** comprende las doce preguntas experimentales, permitiendo mantener una visión amplia de las incertidumbres y oportunidades de aprendizaje relacionadas con ambos segmentos objetivo.
- **Deep Question Backlog:** comprende las seis preguntas seleccionadas para desarrollar sus tarjetas de experimentos y profundizar en sus hipótesis, medidas, condiciones y métodos de evaluación.

#### Preguntas seleccionadas para experimentación

| Experiment ID | Question ID | Funcionalidad evaluada | Total Score | Prioridad |
|---|---|---|---|---|
| E01 | ERQ-01 | Simulación hipotecaria | 19 | Alta |
| E02 | ERQ-02 | Comprensión financiera | 18 | Alta |
| E03 | ERQ-03 | Comparación de escenarios hipotecarios | 19 | Alta |
| E04 | ERQ-04 | Exportación de reportes PDF | 17 | Alta |
| E05 | ERQ-05 | Gestión de leads inmobiliarios | 18 | Alta |
| E06 | ERQ-11 | Guardado de escenarios y retorno | 16 | Media |

La valoración presentada corresponde a una priorización inicial basada en los conocimientos disponibles durante la planificación experimental. Las puntuaciones no representan resultados obtenidos mediante mediciones con usuarios.

Después de ejecutar los experimentos, el Question Backlog deberá actualizarse considerando la evidencia recopilada y los nuevos aprendizajes. Esta actualización será documentada en la sección 8.4.2. Re-scored and Re-prioritized Question Backlog.

### **8.1.5. Experiment Cards**

Las tarjetas de experimentos permiten estructurar las preguntas seleccionadas del Question Backlog y establecer los elementos necesarios para obtener evidencia que contribuya a la toma de decisiones sobre HipoSim.

Cada tarjeta presenta un lado frontal, que contiene la pregunta experimental, su motivación, la hipótesis y la Simplest Useful Thing (SUT), y un lado posterior, que establece las medidas, condiciones y escala del experimento.

Las hipótesis, condiciones y criterios de éxito establecidos corresponden a propuestas iniciales que serán desarrolladas durante la fase de Experiment Design.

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

**Estado:** Pendiente de ejecución y medición experimental.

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

**Estado:** Pendiente de ejecución y medición experimental.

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

**Estado:** Cuenta con evidencia técnica preliminar documentada en el Capítulo VI. Pendiente de medición experimental con compradores.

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

**Estado:** Pendiente de ejecución y análisis de eventos.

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

**Estado:** Cuenta con evidencia cualitativa preliminar obtenida durante las entrevistas realizadas a Carlos Pebe y Selene Carhuayo. Las pruebas funcionales y valoraciones favorables se encuentran documentadas en el Capítulo VI. Los tiempos de ejecución y el cumplimiento de los criterios de éxito todavía requieren medición específica.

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

**Estado:** Pendiente de ejecución y análisis de eventos.

<div style="page-break-after: always;"></div>

#### Resumen de experimentos

| ID | Pregunta | Segmento | Funcionalidad | Estado |
|---|---|---|---|---|
| E01 | ERQ-01 | Compradores | Simulación hipotecaria | Planificado |
| E02 | ERQ-02 | Compradores | Comprensión financiera | Planificado |
| E03 | ERQ-03 | Compradores | Comparación de escenarios | Evidencia técnica preliminar |
| E04 | ERQ-04 | Compradores | Exportación de reportes PDF | Planificado |
| E05 | ERQ-05 | Inmobiliarias | Gestión de leads | Evidencia cualitativa preliminar |
| E06 | ERQ-11 | Compradores | Guardado de escenarios y retorno | Planificado |

Las seis tarjetas establecen una base para la fase de Experiment Design. Las escalas propuestas corresponden a pruebas piloto exploratorias de alcance reducido y no permiten generalizar los resultados a toda la población objetivo.

Las hipótesis, medidas, condiciones, escalas y métodos de evaluación se desarrollan en la sección 8.2. Las preguntas ERQ-10 y ERQ-12 se miden con los mismos eventos de uso como indicadores de seguimiento (sección 8.2.7), sin una tarjeta propia en esta iteración.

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
| Valoración favorable de la facilidad de navegación y gestión de solicitudes. | ERQ-05 |
| Utilidad de la información financiera para conocer las necesidades del comprador. | ERQ-05 |
| Interés en retomar solicitudes previamente descartadas. | ERQ-08 |
| Interés en acceder a la plataforma desde dispositivos móviles. | ERQ-09 |
| Valoración favorable de la aplicación móvil para compradores durante su demostración. | ERQ-01, como evidencia indirecta |

Las actividades realizadas proporcionan evidencia cualitativa preliminar relacionada principalmente con el experimento E05. Asimismo, permiten identificar oportunidades de mejora que podrán evaluarse en futuras iteraciones.

Estas sesiones no sustituyen las mediciones experimentales planificadas, debido a que no se cuenta con registros específicos de tiempos de ejecución ni resultados cuantitativos obtenidos bajo las condiciones definidas en las tarjetas de experimentos.

La demostración de la aplicación móvil tampoco constituye una prueba de usabilidad realizada con compradores de primera vivienda, dado que los participantes pertenecen al segmento inmobiliario.

Las grabaciones, capturas y resúmenes completos se encuentran documentados en la sección 6.3.2. Registro de entrevistas del Capítulo VI. Las fechas de las sesiones están pendientes de confirmación y no se cuenta con evidencia de pruebas del Landing Page en estas sesiones.

<div style="page-break-after: always;"></div>

## **8.2. Experiment Design**

### **8.2.1. Hypotheses**

| Experimento | Hipótesis nula (H0) | Hipótesis alternativa (H1) |
|---|---|---|
| E01 | Menos del 80 % de los compradores participantes completa una simulación sin asistencia. | Al menos el 80 % de los compradores participantes completa una simulación sin asistencia. |
| E02 | Menos del 80 % de los participantes responde correctamente cinco o más de las seis preguntas de comprensión financiera. | Al menos el 80 % de los participantes responde correctamente cinco o más de las seis preguntas. |
| E03 | Menos del 80 % de los participantes identifica correctamente los escenarios de menor cuota y de menor costo total. | Al menos el 80 % de los participantes identifica correctamente ambos escenarios. |
| E04 | No aplica: la pregunta es exploratoria. Se describe la proporción de sesiones con exportación y sus motivos. | No aplica. |
| E05 | Al menos uno de los dos asesores no completa la consulta y actualización de una solicitud en tres minutos sin asistencia. | Ambos asesores completan la consulta y actualización en tres minutos o menos sin asistencia. |
| E06 | Menos del 25 % de las sesiones con simulación guarda un escenario, o menos del 20 % de los compradores con escenarios los guarda en días distintos. | Al menos el 25 % de las sesiones con simulación guarda un escenario y al menos el 20 % de los compradores con escenarios los guarda en dos o más días distintos. |

### **8.2.2. Domain Business Metrics**

| Métrica | Definición | Relación con el negocio | Experimentos |
|---|---|---|---|
| Tasa de finalización de la simulación | Simulaciones completadas entre simulaciones iniciadas | Indica si la herramienta es comprensible para un comprador sin experiencia (H2). | E01 |
| Nivel de comprensión financiera | Participantes con cinco o más respuestas correctas entre participantes | Mide si la transparencia del simulador se traduce en comprensión. | E02 |
| Exactitud en la comparación | Participantes que identifican ambos escenarios correctos entre participantes | Mide el valor de la comparación para decidir (H3). | E03 |
| Uso del reporte PDF | Sesiones con `pdf_exported` entre sesiones móviles con simulación completada | Indica si el comprador lleva su resultado fuera de la aplicación. | E04 |
| Eficiencia del asesor | Tiempo y éxito al consultar y actualizar una solicitud | Mide el valor del producto para las inmobiliarias. | E05 |
| Guardado y retorno | Sesiones con escenario guardado y compradores que vuelven en días distintos | Mide la retención (H4). | E06 |
| Conversión a contacto | Sesiones con contacto o lead enviado entre sesiones con simulación completada | Mide el valor del simulador como canal hacia las inmobiliarias (H1). | Seguimiento (ERQ-12) |

### **8.2.3. Measurements**

| Medida | Fuente | Cálculo |
|---|---|---|
| Simulaciones iniciadas y completadas | Eventos de uso | Número de `simulation_started` y `simulation_completed` por producto (`source`) |
| Tareas completadas sin asistencia | Observación de las pruebas piloto | Participantes que terminan la tarea sin pedir ayuda |
| Tiempo de ejecución | Observación de las pruebas piloto | Segundos desde la indicación de la tarea hasta su término |
| Respuestas correctas | Cuestionario de comprensión de E02 y tareas de E03 | Número de respuestas correctas por participante |
| Exportaciones de PDF | Eventos de uso | Sesiones con `pdf_exported` después de un `simulation_completed` en la misma sesión |
| Escenarios guardados | Eventos de uso | Sesiones con `scenario_saved` entre sesiones con `simulation_completed` |
| Retorno | Base de datos de la API | Días distintos de `created_at` en la tabla `scenarios` por Comprador |
| Uso del periodo de gracia | Eventos de uso | Simulaciones con `graceType` distinto de `none` (seguimiento de ERQ-10) |
| Contacto | Eventos de uso | Sesiones con `contact_message_sent` o `lead_sent` (seguimiento de ERQ-12) |

Los indicadores basados en eventos se calculan con `tools/compute_kpis.py` sobre el CSV que exporta `tools/export_usage_events.py`, con la configuración `tools/kpi_config.json` del repositorio de la API.

### **8.2.4. Conditions**

- **Productos:** Landing Page publicado, aplicación Android distribuida por Firebase App Distribution y portal web del asesor en Vercel, todos conectados a la API desplegada en Render.
- **Pruebas piloto (E01, E02, E03 y E05):** cinco compradores de primera vivienda y dos asesores inmobiliarios reales. Todos reciben los mismos datos de referencia y las mismas indicaciones, sin explicación sobre el uso de la interfaz durante la tarea.
- **Medición por eventos (E04, E06 y seguimiento):** uso libre durante dos semanas desde la publicación de la versión 0.1.0 (110). No se pide a los participantes que usen una función concreta.
- **Exclusiones:** las cuentas de demostración (`@hiposim.test`) y las sesiones de prueba del equipo se excluyen por cuenta, por identificador de sesión y por fecha.
- **Privacidad:** los eventos no contienen nombre, correo, teléfono, DNI ni el nombre del escenario. La API rechaza propiedades con nombres de datos personales, y el pie legal de las aplicaciones informa el registro anónimo.
- **Estabilidad:** las funciones medidas no cambian durante el periodo de experimentación.

### **8.2.5. Scale Calculations and Decisions**

| Experimento | Escala | Decisión si se cumple | Decisión si no se cumple |
|---|---|---|---|
| E01 | 5 compradores en prueba piloto, más las sesiones registradas por eventos | Mantener el flujo de simulación sin registro. | Rediseñar el paso del formulario con más abandono o más solicitudes de ayuda y volver a medir. |
| E02 | 5 compradores | Mantener la presentación actual de indicadores. | Incorporar explicaciones breves de TCEA, VAN y TIR (idea ID-01). |
| E03 | 5 compradores | Mantener la comparación y el resaltado de valores mínimos. | Aplicar las ideas ID-02 e ID-03 y repetir la prueba. |
| E04 | Sesiones móviles con simulación completada durante dos semanas | Describir la frecuencia y los motivos; si es alta, mejorar el diseño del reporte. | Reducir su protagonismo en Resultados. |
| E05 | 2 asesores | Mantener el flujo de la bandeja y la ficha del lead. | Simplificar la actualización de estado y revisar las ideas ID-04 e ID-05. |
| E06 | Mínimo de 15 sesiones móviles con simulación completada | Agregar recordatorios para volver a los escenarios guardados (Sprint 4). | Reforzar la invitación a guardar desde Resultados y volver a medir. |

Con cinco participantes por prueba piloto los resultados son exploratorios: permiten detectar problemas de uso, pero no generalizar a toda la población objetivo. Si los experimentos por eventos no alcanzan su escala mínima, se reportan como exploratorios y se complementan con las entrevistas de validación.

### **8.2.6. Methods Selection**

- **Pruebas de usabilidad moderadas** con tareas y observación, para E01, E02, E03 y E05.
- **Cuestionario de comprensión** de seis preguntas, para E02.
- **Análisis de embudo** con los eventos de uso, para E01 y el seguimiento de ERQ-12.
- **Análisis descriptivo** de proporciones, para E04 y el seguimiento de ERQ-10.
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
| Que la simulación genere contacto | Conversión a contacto | 10 % o más (seguimiento) | ERQ-12 |
| Que la gracia sea útil | Simulaciones con gracia | 15 % o más (seguimiento) | ERQ-10 |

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

Cada evento lleva un identificador de sesión aleatorio, que se crea al abrir el Landing o la aplicación, y el producto de origen (`landing` o `mobile`). Los eventos se envían en segundo plano: si el envío falla, se descartan sin afectar al usuario. El portal web del asesor no envía eventos; E05 se mide por observación.

<div style="page-break-after: always;"></div>

## **8.3. Experimentation**

### **8.3.1. To-Be User Stories**

### **8.3.2. To-Be Product Backlog**

### **8.3.3. Pipeline-supported, Experiment-Driven To-Be Software Platform Lifecycle**

#### **8.3.3.1. To-Be Sprint Backlogs**

#### **8.3.3.2. Implemented To-Be Landing Page Evidence**

#### **8.3.3.3. Implemented To-Be Frontend-Web Application Evidence**

#### **8.3.3.4. Implemented To-Be Native-Mobile Application Evidence**

#### **8.3.3.5. Implemented To-Be RESTful API and/or Serverless Backend Evidence**

#### **8.3.3.6. Team Collaboration Insights**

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

Se utilizarán pruebas de usabilidad moderadas, observación directa, cuestionarios de comprensión financiera y entrevistas breves posteriores a las tareas. El protocolo permitirá registrar tanto el desempeño observable como las percepciones de los participantes, sin considerar las opiniones favorables como evidencia suficiente del cumplimiento de una hipótesis.

**Objetivo de la validación**

Determinar si los compradores de primera vivienda pueden completar simulaciones hipotecarias, interpretar resultados financieros y comparar alternativas sin asistencia, así como evaluar si los asesores inmobiliarios pueden consultar y actualizar solicitudes de compradores correctamente y dentro del tiempo establecido.

**Segmentos y participantes**

| Segmento objetivo | Muestra piloto propuesta | Funcionalidades evaluadas | Experimentos relacionados |
|---|---|---|---|
| Compradores de primera vivienda | 5 participantes | Simulación, cronograma, indicadores financieros, comparación de escenarios y exploración del reporte PDF | E01, E02, E03 y E04 |
| Asesores inmobiliarios | 2 participantes | Dashboard, bandeja de leads, ficha del comprador y actualización de solicitudes | E05 |

Los participantes deberán corresponder a los segmentos objetivo de HipoSim y realizar las tareas con datos de referencia. Antes de cada sesión se registrará su código, fecha, versión del producto y condiciones de ejecución.

Las entrevistas previas a Carlos Pebe y Selene Carhuayo se consideran evidencia cualitativa preliminar del Capítulo VI. No se contabilizarán automáticamente como nuevas sesiones To-Be ni como cumplimiento del criterio temporal de E05.

**Condiciones generales**

1. Solicitar el consentimiento informado para participar y, de manera independiente, para registrar audio, video o capturas cuando corresponda.
2. Registrar la versión de la aplicación o el commit evaluado, dispositivo, entorno, fecha y hora de la sesión.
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

**Cuestionario de comprensión financiera — E02**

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
| Consentimiento | Participación y autorización de grabación, cuando corresponda |
| Tareas | Resultado, tiempo, errores y asistencia de cada tarea |
| Comprensión | Respuestas y puntaje de E02, si corresponde |
| Comparación | Alternativas seleccionadas y reconocimiento de empates |
| Percepción | Respuestas relevantes de la entrevista posterior |
| Hallazgos | Dificultades observadas, impacto y mejora propuesta |
| Evidencias | Enlace autorizado a grabación, capturas o registro de observación |
| Relación experimental | Experiment Card y pregunta experimental asociada |

Las fichas, evidencias y resultados de las sesiones efectivamente realizadas se incorporarán en 8.3.4.2. Interview Record.

Los resultados se analizarán posteriormente en 8.4, contrastando las medidas con los criterios de éxito y registrando las limitaciones de la muestra. Si se realizan menos sesiones que las planificadas, se indicará la cantidad efectivamente evaluada y no se presentarán conclusiones generalizables.

**Estado de ejecución:** protocolo de validación preparado; participantes y resultados específicos pendientes de registro en 8.3.4.2.



#### **8.3.4.2. Interview Record**

Esta sección reúne los resúmenes de **cuatro entrevistas realizadas con potenciales compradores de primera vivienda** durante la validación To-Be de HipoSim. La muestra planificada es de cinco compradores; el registro del quinto participante se incorporará una vez realizada su sesión. Las descripciones siguientes proceden de los resúmenes proporcionados por el responsable de la validación y no sustituyen las grabaciones ni los instrumentos originales.

**Estado de participantes y evidencias**

| Código | Participante | Edad | Antecedentes relevantes | Estado del registro |
|---|---|---:|---|---|
| COM-01 | César | 23 | Interesado en comprar un departamento; conocimientos financieros básicos y sin experiencia previa con simuladores hipotecarios. | Entrevista realizada; resumen disponible. |
| COM-02 | Gustavo Honorio | 24 | Evalúa comprar su primera vivienda; no había utilizado simuladores de préstamos. | Entrevista realizada; resumen disponible. |
| COM-03 | Alec Azcarruz | 25 | Interesado en una vivienda propia; experiencia previa con simuladores de préstamos. | Entrevista realizada; resumen disponible. |
| COM-04 | Danfer Marrufo | 21 | Interesado en independizarse; conocimientos derivados de experiencias familiares y cálculos manuales. | Entrevista realizada; resumen disponible. |
| COM-05 | Por registrar | — | Por registrar tras la quinta entrevista. | Pendiente. |

Las fechas exactas, versiones de la aplicación, enlaces a videos, consentimientos de grabación, tiempos, solicitudes de ayuda y respuestas individuales del cuestionario se incorporarán únicamente tras contrastarlos con los registros de las sesiones. No se consideran medidos por el hecho de contar con un resumen narrativo.

##### Registro COM-01 — César

**Perfil y contexto.** César tiene 23 años, reside en San Juan de Lurigancho y manifestó interés en comprar un departamento en los próximos años. No había utilizado previamente un simulador hipotecario. Consideró prioritarios la cuota mensual, el costo total, la cuota inicial y los beneficios estatales.

**Actividades y observaciones.** Según su resumen, realizó una simulación de una vivienda de **S/ 280 000**, con inicial de **S/ 42 000** y plazo de **20 años**, obteniendo una cuota aproximada de **S/ 1 900**. Valoró la sencillez del formulario, pero tuvo dudas sobre los requisitos del **Bono del Buen Pagador**. Al revisar el cronograma interpretó amortización, intereses y reducción del saldo pendiente, aunque mostró incertidumbre acerca de los gastos incluidos en la **TCEA**. En la comparación distinguió que ampliar el plazo puede reducir la cuota y aumentar el costo total. Consideró útil ver alternativas simultáneas y distinguir importes mínimos por color.

**Hallazgos y oportunidades de mejora.** Explicar los requisitos de acceso al bono; aclarar qué componentes incorpora la TCEA; explicar la razón de los empates en los indicadores mínimos.

**Vinculación experimental.** E01: se describe una simulación completada, sin evidencia suficiente del tiempo o de ausencia de ayuda. E02: observaciones parciales de comprensión financiera, sin seis respuestas calificables. E03: reconoce la diferencia entre cuota y costo total, pero falta contrastar todo el recorrido con los criterios del experimento. E04: uso espontáneo del PDF no documentado.

**Evidencia de sesión:** video, fecha, versión y ficha de observación pendientes de enlazar/verificar.

##### Registro COM-02 — Gustavo Honorio

**Perfil y contexto.** Gustavo Honorio tiene 24 años y evalúa adquirir su primera vivienda. Declaró no tener experiencia anterior con simuladores de préstamos ni conocimientos previos sobre hipotecas. Consideró importantes la cuota mensual y los costos asociados al financiamiento.

**Actividades y observaciones.** Describió la aplicación como sencilla y cómoda; destacó que visualizar anticipadamente los costos le genera mayor tranquilidad. Durante la comparación, identificó una alternativa de **S/ 150 000 a 20 años** como la de menor cuota mensual, con **S/ 943,15** según el resumen aportado. Reconoció valores mínimos empatados y valoró el resaltado mediante colores. Manifestó preferencia por la alternativa de menor pago mensual y no reportó dificultades específicas.

**Hallazgos y oportunidades de mejora.** La visualización de importes favoreció la percepción de claridad y confianza. No se registró una mejora específica propuesta por este participante.

**Vinculación experimental.** E01: valoración favorable de la facilidad de uso sin registro completo de tiempo/ayuda. E02: respuestas y puntaje del cuestionario no disponibles. E03: identificación de menor cuota y empates descrita, pendiente de cotejo con los demás criterios y escenarios efectivamente evaluados. E04: uso espontáneo del PDF no documentado.

**Observación metodológica:** el escenario citado de S/ 150 000 es diferente del caso común de S/ 280 000 previsto inicialmente en el diseño; esta diferencia debe declararse y revisarse antes de cualquier agregación cuantitativa.

**Evidencia de sesión:** video, fecha, versión y ficha de observación pendientes de enlazar/verificar.

##### Registro COM-03 — Alec Azcarruz

**Perfil y contexto.** Alec Azcarruz tiene 25 años, reside en San Juan de Miraflores y manifestó interés en tener una vivienda propia. Señaló experiencia previa en simuladores y consideró importantes la tasa y el plazo para estimar el costo del crédito.

**Actividades y observaciones.** Realizó y comparó **tres escenarios**. Describió la simulación como clara y de pasos accesibles. Identificó una alternativa asociada a una vivienda en **San Isidro** como de menor cuota, cercana a **S/ 2 000**, frente a otra alternativa en **La Molina** de cuota aproximada de **S/ 4 000**. Mostró dificultades con amortización, intereses, TCEA y otros conceptos; aun así, reconoció que prolongar el plazo puede aumentar intereses y costo total aunque reduzca la cuota mensual.

**Hallazgos y oportunidades de mejora.** Incorporar explicaciones simples para los indicadores financieros y, como información complementaria de los inmuebles, datos como los **metros cuadrados**.

**Vinculación experimental.** E01: el resumen señala realización de simulaciones, pero no permite calcular éxito sin ayuda. E02: existen dificultades de interpretación, sin registro de puntuación individual de las seis preguntas. E03: se reporta selección de una menor cuota entre tres escenarios, sin documentación suficiente de la identificación de menor costo total y empates. E04: uso espontáneo del PDF no documentado.

**Observación metodológica:** los escenarios vinculados a distintas ubicaciones pueden diferir del conjunto de comparación propuesto; no se asumirá equivalencia de condiciones sin revisar las evidencias.

**Evidencia de sesión:** video, fecha, versión y ficha de observación pendientes de enlazar/verificar.

##### Registro COM-04 — Danfer Marrufo

**Perfil y contexto.** Danfer Marrufo tiene 21 años, está interesado en independizarse y señaló conocimientos sobre préstamos por experiencias familiares y cálculos propios. Consideró relevantes cuota mensual, interés, plazo y costo total.

**Actividades y observaciones.** Valoró la facilidad de simulación y el detalle de los resultados. Comparó alternativas asociadas a **Surco, Miraflores y San Isidro**, y consideró útil compartir simulaciones con inmobiliarias. Según el resumen, mostró conocimiento general de amortización, intereses, TCEA, VAN y TIR. Identificó una alternativa de **25 años** como la de cuota más baja y una vivienda en **Miraflores** como la de menor costo total, prefiriendo esta última por su ahorro a largo plazo. Reconoció empates entre valores mínimos.

**Hallazgos y oportunidades de mejora.** Revisar la estética y combinación de colores sin perder el detalle de la información presentada.

**Vinculación experimental.** E01: la ejecución de simulación se describe favorablemente, sin tiempo ni ayuda registrados. E02: conocimientos generales observados, sin seis respuestas puntuadas. E03: identifica diferencias entre cuota, costo y empates según el resumen; queda pendiente la corroboración con los escenarios y registros originales. E04: exportación espontánea de PDF no registrada.

**Evidencia de sesión:** video, fecha, versión y ficha de observación pendientes de enlazar/verificar.

##### Registro COM-05 — Quinta entrevista pendiente

La quinta entrevista de comprador permanece pendiente. Se incorporarán su perfil, condiciones de prueba, respuestas, observaciones, tiempos y enlaces de evidencia después de ejecutarla. No se atribuyen resultados a una sesión todavía no documentada.

**Síntesis cualitativa preliminar**

Los cuatro participantes valoraron favorablemente la facilidad de uso o claridad de la simulación y la comparación de alternativas. En los resúmenes también se describe utilidad del resaltado visual para encontrar importes menores y, en varios casos, detectar empates. Sin embargo, la comprensión financiera no fue uniforme: César expresó dudas sobre la TCEA; Alec presentó dificultades con amortización, intereses y otros indicadores; Danfer mostró mayor familiaridad con los conceptos.

Los hallazgos sugieren cuatro líneas de mejora: (1) explicaciones accesibles de indicadores financieros, (2) información sobre requisitos del Bono del Buen Pagador, (3) mejor contexto en la comparación, incluyendo empates y características de los inmuebles, y (4) revisión de detalles visuales de la interfaz. Son **propuestas preliminares** basadas en observaciones cualitativas, no decisiones experimentales definitivas.

**Limitaciones para la interpretación experimental**

- **Muestra incompleta:** cuatro entrevistas documentadas de cinco previstas; no se presupone el resultado de COM-05.
- **Datos ausentes:** los resúmenes no documentan de forma uniforme tiempos, ayudas, seis respuestas individuales de E02, ni eventos/acciones espontáneos de E04.
- **Condiciones heterogéneas:** algunos participantes utilizaron escenarios distintos a los propuestos inicialmente. No se combinarán como pruebas estrictamente comparables sin revisar los protocolos efectivamente aplicados.
- **Evidencia pendiente:** los enlaces a grabaciones y la información de versión y fecha deben añadirse tras verificarse; no se inventarán ni se usarán como acreditados.
- **Estado de hipótesis:** con estos resúmenes todavía no puede declararse el cumplimiento cuantitativo de E01, E02 o E03; E04 sigue siendo exploratorio.

**Estado del registro:** cuatro entrevistas reales resumidas; quinta pendiente. Los resultados cuantitativos se calcularán en 8.4 cuando existan medidas verificables y corresponda contrastarlas con los criterios originales.


## **8.4. Experiment Aftermath & Analysis**

### **8.4.1. Analysis and Interpretation of Results**

#### Alcance del análisis

El análisis de la validación To-Be de HipoSim se desarrolla a partir de cuatro entrevistas documentadas con compradores de primera vivienda y de las entrevistas cualitativas existentes con dos profesionales del segmento inmobiliario. Su finalidad es interpretar los hallazgos obtenidos, contrastarlos con las preguntas experimentales definidas en la sección 8.1 y establecer oportunidades de mejora fundamentadas en evidencia.

Se distingue entre observaciones cualitativas, resultados de tareas y métricas cuantitativas. La documentación de una entrevista no implica automáticamente el cumplimiento de las condiciones establecidas en las Experiment Cards.

#### Caracterización de los participantes

| Código | Participante | Edad | Segmento | Antecedentes |
|---|---|---:|---|---|
| COM-01 | César | 23 | Compradores | Sin experiencia previa en simuladores hipotecarios |
| COM-02 | Gustavo Honorio | 24 | Compradores | Sin experiencia previa en simuladores de préstamos |
| COM-03 | Alec Azcarruz | 25 | Compradores | Con experiencia previa en simuladores |
| COM-04 | Danfer Marrufo | 21 | Compradores | Con conocimientos financieros por experiencias familiares |

La muestra de compradores está conformada por cuatro participantes de los cinco previstos. Los participantes pertenecen a un grupo de edad comprendido entre 21 y 25 años. Su selección y tamaño no permiten generalizar estadísticamente los resultados a toda la población de compradores de primera vivienda.

Para el segmento inmobiliario se dispone de entrevistas previas con Carlos Pebe y Selene Carhuayo, documentadas en el Capítulo VI. Estas constituyen evidencia cualitativa complementaria y no deben confundirse con pruebas cronometradas del experimento E05.

#### Evaluación de la facilidad de uso

Los resúmenes de las cuatro entrevistas presentan valoraciones favorables sobre la facilidad de simulación o la claridad de los resultados.

César destacó la sencillez del formulario de simulación. Gustavo describió la herramienta como cómoda y comprensible. Alec consideró que la simulación tenía pasos claros y accesibles. Danfer valoró la facilidad para realizar simulaciones y consultar los resultados financieros.

Estas observaciones sugieren una percepción favorable de la interacción con HipoSim. Sin embargo, no se dispone de registros uniformes sobre solicitudes de ayuda, errores, tiempos y cumplimiento del procedimiento experimental.

En consecuencia, las observaciones permiten identificar una tendencia cualitativa positiva, pero no permiten demostrar que al menos cuatro de cinco participantes completaron la simulación sin asistencia, como exige E01.

#### Evaluación de la comprensión financiera

La interpretación de los conceptos financieros presentó diferencias relevantes entre participantes.

César manifestó dudas sobre los componentes incluidos en la TCEA y las condiciones de acceso al Bono del Buen Pagador. Alec presentó dificultades para comprender amortización, intereses, TCEA y otros indicadores. Danfer mostró mayor familiaridad con los conceptos financieros y su aplicación a la comparación de alternativas.

Estas diferencias indican que la presentación accesible de resultados no garantiza necesariamente su comprensión conceptual.

La principal oportunidad de mejora consiste en incorporar ayudas contextuales que expliquen la amortización, los intereses, la TCEA, el VAN, la TIR y el costo total mediante lenguaje sencillo y ejemplos relacionados con una simulación.

El experimento E02 establece seis preguntas de comprensión financiera y exige que al menos cuatro de cinco participantes respondan correctamente cinco o más. Como no se cuenta con respuestas individuales verificadas y puntuadas, su cumplimiento permanece sin determinar.

#### Evaluación de la comparación de escenarios

La comparación de alternativas hipotecarias fue una de las funcionalidades valoradas durante las entrevistas.

César identificó la relación entre el plazo de financiamiento, la cuota mensual y el costo total. Gustavo reconoció una alternativa con menor cuota mensual y detectó empates entre valores mínimos. Alec comparó tres escenarios e identificó diferencias relevantes entre los importes mensuales. Danfer distinguió una alternativa de menor cuota frente a otra de menor costo total y reconoció empates en los indicadores.

Estos hallazgos indican que los participantes utilizaron la información comparativa para interpretar distintas opciones de financiamiento.

No obstante, las entrevistas describen escenarios heterogéneos, por lo que no puede asumirse que todos los participantes resolvieron el mismo conjunto de tareas ni que identificaron correctamente todos los indicadores exigidos por E03.

La validación cuantitativa permanece pendiente de contrastar las respuestas con escenarios de referencia y una clave de resultados verificable.

#### Evaluación de la exportación de reportes PDF

El experimento E04 busca determinar la frecuencia y los motivos de exportación espontánea de reportes PDF después de completar simulaciones.

Los resúmenes disponibles no permiten identificar cuántas sesiones incluyeron una exportación espontánea ni verificar los eventos `simulation_completed` y `pdf_exported` correspondientes.

Por tanto, no se presenta un porcentaje de exportación. La funcionalidad requiere un análisis posterior de eventos y una interpretación de los motivos de uso o desuso.

#### Evaluación del segmento inmobiliario

Las entrevistas anteriores con Carlos Pebe y Selene Carhuayo proporcionan evidencia cualitativa favorable sobre la navegación, consulta de leads y utilidad de la información financiera para el seguimiento comercial.

También se identificaron oportunidades relacionadas con la reactivación de solicitudes descartadas y el acceso desde dispositivos móviles.

Sin embargo, el experimento E05 exige que ambos asesores completen correctamente una tarea de consulta y actualización de leads sin asistencia y dentro de un máximo de tres minutos por participante.

Las entrevistas previas no aportan una medición uniforme que permita establecer el cumplimiento de este criterio.

#### Evaluación del guardado de escenarios y retorno

El experimento E06 evalúa el uso espontáneo del guardado y el retorno de compradores en días distintos.

La hipótesis establece dos condiciones: que al menos el 25 % de las sesiones móviles con simulaciones completadas guarde un escenario y que al menos el 20 % de los compradores con escenarios los guarde en dos o más días distintos.

La evaluación requiere un periodo de observación de dos semanas y un mínimo de quince sesiones móviles con simulaciones completadas, excluyendo las sesiones de demostración y las pruebas del equipo.

No se dispone en este análisis de un conjunto verificado de eventos y registros longitudinales que permita contrastar ambos umbrales. Por tanto, E06 permanece sin resultado concluyente.

#### Matriz de interpretación experimental

| Experimento | Criterio original | Evidencia disponible | Estado |
|---|---|---|---|
| E01 — Simulación | Al menos 4 de 5 completan sin asistencia | Cuatro entrevistas con percepción favorable; registros de asistencia incompletos | No determinado |
| E02 — Comprensión financiera | Al menos 4 de 5 obtienen 5/6 respuestas correctas | Diferencias de comprensión identificadas; respuestas sin puntuación verificable | No determinado |
| E03 — Comparación | Al menos 4 de 5 identifican ambas alternativas y empates | Observaciones de comparación; escenarios heterogéneos | No determinado |
| E04 — Exportación PDF | Caracterizar frecuencia y motivos de uso | Eventos de exportación no verificados | Pendiente de medición |
| E05 — Gestión de leads | Ambos asesores completan la tarea sin ayuda en ≤3 minutos | Entrevistas cualitativas previas sin tiempos comparables | No determinado |
| E06 — Guardado y retorno | Umbrales de 25 % y 20 % | Sin registros longitudinales verificados | Pendiente de medición |

Los estados anteriores describen la suficiencia de evidencia, no el éxito o fracaso de las funcionalidades. No se aceptan ni rechazan hipótesis exclusivamente a partir de impresiones favorables de los participantes.

#### Oportunidades de mejora identificadas

| Hallazgo | Mejora propuesta | Preguntas relacionadas |
|---|---|---|
| Dudas sobre conceptos financieros | Incorporar explicaciones breves y contextualizadas | ERQ-02 |
| Incertidumbre sobre el Bono del Buen Pagador | Explicar condiciones y requisitos de elegibilidad | ERQ-02 |
| Necesidad de interpretar correctamente importes y empates | Reforzar la explicación visual de comparaciones | ERQ-03, ERQ-06 |
| Interés en atributos adicionales de las viviendas | Evaluar información complementaria, como área en metros cuadrados | ERQ-03 |
| Observaciones sobre la presentación visual | Evaluar mejoras de colores y legibilidad | ERQ-06 |
| Interés en recuperar solicitudes descartadas | Evaluar un flujo de reactivación de leads | ERQ-08 |
| Interés inmobiliario en acceso móvil | Evaluar adaptación del portal de asesores | ERQ-09 |

Las mejoras identificadas constituyen propuestas de evolución del producto. Su implementación deberá priorizarse considerando el riesgo, impacto, esfuerzo y evidencia disponible.

#### Limitaciones y conclusión

Los resultados se encuentran limitados por una muestra de compradores incompleta, la utilización de escenarios diferentes, la ausencia de registros uniformes de desempeño y la falta de métricas verificadas para ciertos experimentos.

La validación cualitativa sugiere que HipoSim facilita la exploración y comparación de alternativas hipotecarias para los participantes entrevistados. No obstante, revela diferencias en la comprensión de los conceptos financieros y necesidades adicionales de contextualización.

Se recomienda completar la quinta entrevista, revisar las grabaciones y los instrumentos de evaluación, y contrastar las métricas de uso con los registros originales antes de establecer conclusiones cuantitativas.

Estos aprendizajes permiten revisar provisionalmente las prioridades del Question Backlog, proceso desarrollado en la siguiente sección.

### **8.4.2. Re-scored and Re-prioritized Question Backlog**

#### Objetivo de la repriorización

Después de revisar las observaciones de las entrevistas To-Be, se actualiza provisionalmente el Question Backlog de HipoSim con el propósito de orientar las siguientes actividades de aprendizaje experimental.

Se mantiene el modelo de priorización definido en 8.1.4:

**Total Score = (6 - C) + R + IM + IN**

Donde C representa Confidence, R representa Risk, IM representa Impact e IN representa Interest. Cada dimensión se valora de 1 a 5.

Una menor confianza aumenta la necesidad de investigar una pregunta. En caso de empate se consideran, sucesivamente, riesgo, impacto, interés y dependencias.

Las valoraciones actualizadas son juicios de priorización basados en los hallazgos disponibles. No deben interpretarse como métricas experimentales ni resultados estadísticos.

#### Cambios en el conocimiento disponible

Las entrevistas aportan evidencia cualitativa adicional sobre la experiencia de simulación y el uso de la comparación hipotecaria. Por ello se propone elevar provisionalmente la confianza de ERQ-01 y ERQ-03 de 2 a 3.

Este ajuste expresa una mayor familiaridad con el comportamiento observado, pero no constituye confirmación de sus hipótesis.

Las demás preguntas mantienen sus valoraciones iniciales debido a que no se dispone de evidencia nueva suficiente para justificar un cambio de puntuación. En particular, las dificultades de comprensión identificadas en ERQ-02 justifican conservar su elevada prioridad.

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
| ERQ-01 | 19 | 18 | -1 | Observaciones favorables de facilidad de simulación |
| ERQ-03 | 19 | 18 | -1 | Evidencia cualitativa adicional de comparación |
| ERQ-02 | 18 | 18 | 0 | Persisten dificultades de comprensión financiera |
| ERQ-05 | 18 | 18 | 0 | Sin mediciones adicionales de tiempos y asistencia |
| ERQ-04 | 17 | 17 | 0 | Sin datos verificados de exportación espontánea |
| ERQ-06 a ERQ-12 | Sin cambios | Sin cambios | 0 | No existe evidencia adicional suficiente para recalificar |

La disminución de un punto en ERQ-01 y ERQ-03 representa una actualización del nivel de confianza para fines de planificación, no una reducción de su impacto o riesgo.

#### Interpretación de prioridades

Las preguntas de mayor prioridad siguen concentradas en las funcionalidades esenciales de HipoSim: simulación hipotecaria, comparación de escenarios, comprensión financiera y gestión de leads.

ERQ-02 conserva especial relevancia porque las entrevistas muestran dificultades concretas para interpretar la TCEA y otros indicadores. Se recomienda diseñar y evaluar explicaciones contextuales antes de considerar que la información presentada es plenamente comprensible.

ERQ-04 mantiene una necesidad elevada de aprendizaje por la ausencia de datos sobre la utilización espontánea del reporte PDF.

Las preguntas ERQ-11 y ERQ-12 permanecen con prioridad media y requieren registros reales de comportamiento para contrastar las hipótesis de retención y conversión.

Las preguntas de mejora visual y seguimiento comercial se mantienen en el backlog, aunque su evaluación puede organizarse después de completar las mediciones relacionadas con las funciones principales.

#### Próximas acciones de experimentación

| Acción | Preguntas vinculadas | Evidencia necesaria |
|---|---|---|
| Completar y verificar las sesiones de compradores | ERQ-01, ERQ-02, ERQ-03 | Tareas, tiempos, ayudas y respuestas individuales |
| Evaluar explicaciones de indicadores financieros | ERQ-02 | Cuestionario de comprensión repetible |
| Analizar el uso espontáneo de PDF | ERQ-04 | Eventos de simulación y exportación por sesión |
| Medir la gestión de leads con asesores | ERQ-05 | Ejecución de tareas, errores y tiempos |
| Verificar guardado y retorno | ERQ-11 | Eventos y registros longitudinales excluyendo pruebas |
| Verificar conversiones a contacto | ERQ-12 | Eventos reales y denominadores consistentes |

#### Conclusión de la repriorización

La actualización del Question Backlog mantiene como prioridad la validación de las funcionalidades principales y la reducción de incertidumbres relacionadas con las decisiones financieras de los compradores.

Los resultados cualitativos permiten orientar las siguientes investigaciones, pero no reemplazan los criterios de éxito de las Experiment Cards.

La repriorización deberá revisarse nuevamente cuando se disponga de la quinta entrevista, las mediciones experimentales faltantes y los eventos de uso verificados.

## **8.5. Continuous Learning**

### **8.5.1. Shareback Session Artifacts: Learning Workflow**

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


### **8.6.2. Summary using Gees FrameWork**
