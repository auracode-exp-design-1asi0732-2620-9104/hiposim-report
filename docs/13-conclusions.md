# **Conclusions**

## **Conclusions and recommendations**

### Conclusions

<p style="text-align: justify;">
  <b>1. Pertinencia de la propuesta de valor.</b> La investigación de los Capítulos I y II identificó la dificultad de los compradores de primera vivienda para comparar información hipotecaria dispersa, interpretar costos y conocer los beneficios estatales. HipoSim responde a esta problemática mediante un simulador referencial y herramientas de comparación; para las inmobiliarias, incorpora un flujo de seguimiento de interesados con consentimiento. Las entrevistas exploratorias sustentan la pertinencia de la propuesta, sin demostrar todavía su impacto en toda la población objetivo.
</p>

<p style="text-align: justify;">
  <b>2. Evolución del producto y calidad financiera.</b> El Sprint 3 amplió el alcance con periodos de gracia, escenarios guardados, comparación y exportación PDF. La evaluación heurística permitió identificar riesgos de interpretación asociados al redondeo y al resaltado de escenarios empatados; ambos hallazgos se registran como corregidos en el Capítulo VI. La distribución de importes y la consistencia de precisión entre pantallas permanecen como oportunidades de mejora. La administración de parámetros US09–US12 busca fortalecer la vigencia de tasas y beneficios y la trazabilidad de sus cambios, cuya implementación final debe acreditarse con evidencia específica.
</p>

<p style="text-align: justify;">
  <b>3. Verificación y mantenibilidad.</b> La arquitectura separa la Landing Page, Android, el portal web, la API ASP.NET Core y PostgreSQL. Según el Capítulo VII, al cierre del Sprint 3 se registraron 292 pruebas unitarias de Android y 303 pruebas de la API, complementadas con escenarios BDD y análisis estático. Estos resultados documentados fortalecen la confianza en el alcance evaluado, pero no reemplazan las pruebas de integración de los nuevos parámetros administrativos ni la validación integral de la versión final.
</p>

<p style="text-align: justify;">
  <b>4. DevOps y continuidad del servicio.</b> El informe registra el despliegue de demostración de la API en Render, la publicación web y la distribución interna de Android. La caducidad de la base gratuita registrada en 7.4.3 pone de manifiesto la necesidad de respaldos externos, comprobación de restauración y control de disponibilidad. DO1 y DO2 deben conectar la compilación y las pruebas con el despliegue automático desde main, sin considerar concluida su operación hasta contar con ejecuciones verificables de GitHub Actions y Render.
</p>

<p style="text-align: justify;">
  <b>5. Aprendizaje experimental.</b> Las seis tarjetas E01–E06 del Capítulo VIII traducen las necesidades de los usuarios en preguntas, medidas y criterios de éxito. Las valoraciones favorables de los dos asesores entrevistados aportan evidencia cualitativa preliminar para E05, no acreditan su umbral de tiempo. Para H1 y H2 se requiere contrastar conversión y finalización con condiciones comparables; para H3 y H4, medir simulaciones por usuario, guardado y retorno. Los eventos anónimos y las pruebas piloto permiten orientar estas mediciones, pero el informe base aún no contiene los resultados finales ni los KPIs de EXP2. No corresponde aceptar o rechazar hipótesis sin el análisis de 8.4.
</p>

<p style="text-align: justify;">
  <b>6. Responsabilidad ética y profesional.</b> Reconocimos que una estimación incorrecta, la alteración de parámetros o la exposición de información personal pueden generar consecuencias económicas y sociales para los hogares. La matriz ética relaciona estos riesgos con pruebas de regresión, consentimiento, autorización por rol, accesibilidad, auditoría, transparencia y continuidad. De acuerdo con el Student Outcome 4, la decisión de liberar el producto debe considerar también los efectos globales y ambientales; no atribuimos ahorros de emisiones ni cumplimiento normativo certificado sin evidencia.
</p>

<p style="text-align: justify;">
  <b>7. Balance del proyecto.</b> El ciclo de vida de HipoSim ha vinculado investigación, requisitos, diseño, implementación, verificación y experimentación. El aprendizaje obtenido permite priorizar la calidad financiera y la protección de datos por encima de la velocidad de publicación. La liberación final debe consolidar las evidencias pendientes de los Capítulos VI a VIII y contrastar las hipótesis Lean UX con las mediciones observadas, diferenciando los resultados demostrados de los objetivos propuestos.
</p>

<div style="page-break-after: always;"></div>

### Recommendations

1. Unificar el contrato financiero y verificar tasas, seguros, TCEA, bonos, redondeo y vigencia de parámetros en los clientes y la API. Registrar la fuente de los cambios y su previsualización e historial.
2. Validar US09–US12 con pruebas de valores inválidos, ausencia de token, rol no autorizado, vista previa sin persistencia y registro del historial. Mantener el consentimiento explícito y el aislamiento de leads por inmobiliaria.
3. Ejecutar DO1 sobre Pull Requests y cambios en `main`, condicionar DO2 a pruebas satisfactorias y conservar los resultados asociados al commit. Verificar `/health` y Swagger tras el despliegue.
4. Verificar PostgreSQL en Render, crear un respaldo con `pg_dump` y comprobar su restauración en una base aislada. Controlar la caducidad del plan gratuito y conservar el respaldo de forma privada, cifrada y fuera de Git.
5. Completar las entrevistas y la validación con ambos segmentos, resolver los hallazgos pendientes de 6.3.3 y comprobar accesibilidad y comprensión de indicadores.
6. Incorporar las mediciones reales de E01–E06 y EXP2 al análisis de 8.4; explicitar tamaño de muestra, denominadores, condiciones y limitaciones. Ajustar el Question Backlog y el roadmap a partir de los resultados, sin generalizar los pilotos.
7. Mantener la simulación como herramienta educativa, no como oferta bancaria; minimizar datos y eventos, proteger credenciales y evaluar consumo de recursos. Documentar incidentes, mitigaciones y decisiones de liberación.
8. Consolidar el registro de versiones, la revisión de Pull Requests, evidencias audiovisuales y enlaces; revisar la exportación PDF final antes de entregar.

<div style="page-break-after: always;"></div>

## **Video About-the-Team**

<p style="text-align: justify;">
  El video About-the-Team de AuraCode presentará la retrospectiva del trabajo colaborativo en HipoSim, con escenas reales de desarrollo, revisión de requisitos, pruebas, experimentación y despliegue. Cada integrante explicará su aporte y su relación con los criterios 4.c.1 y 4.c.2 del Student Outcome 4, utilizando evidencias de las actividades que efectivamente realizó.
</p>

| Secuencia propuesta | Duración objetivo | Contenido |
|---|---|---|
| Retrospectiva grupal | 5 minutos | Problema, evolución de los productos, coordinación, evidencia de trabajo y aprendizajes |
| Testimonios individuales | 1 minuto por integrante | Actividades realizadas, responsabilidad ética, decisiones de impacto y competencias |
| Registro final | Pendiente | Captura representativa, marcas de tiempo reales y enlaces de Microsoft Stream y YouTube |

La pauta no sustituye la grabación ni los testimonios. Los enlaces y la duración efectiva se registrarán cuando esté disponible el video final.
