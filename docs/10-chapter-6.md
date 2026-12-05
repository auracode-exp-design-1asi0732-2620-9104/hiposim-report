# **Capítulo VI: Product Verification & Validation**

## **6.1. Testing Suites & Validation**

Para garantizar la confiabilidad de HipoSim, estructuramos nuestra estrategia de verificación y validación alrededor de las funcionalidades que aportan mayor valor al comprador de primera vivienda y al asesor inmobiliario: el cálculo del crédito hipotecario, la presentación de sus indicadores financieros, la aplicación de beneficios estatales y el intercambio de simulaciones exclusivamente mediante consentimiento. Nuestro criterio central es comprobar tanto la exactitud de los resultados como la integridad de los datos personales utilizados durante estos procesos.

Distinguimos cuatro niveles de prueba complementarios. Las **pruebas unitarias** se concentran en reglas y componentes aislados; las **pruebas de integración** examinan la comunicación entre capas y productos; los escenarios de **Behavior-Driven Development (BDD)** traducen los criterios de aceptación en comportamientos verificables; y las **pruebas de sistema** evalúan los recorridos completos que experimentan los usuarios. Este enfoque mantiene la trazabilidad con las historias de usuario y las historias técnicas del Capítulo III, la arquitectura del Capítulo IV y los avances de implementación del Capítulo V.

La solución abarca una Landing Page desarrollada con HTML5, CSS3 y JavaScript; el portal web del asesor, desarrollado con Vue 3, Vite, PrimeVue, Pinia y axios; una aplicación Android nativa con Kotlin, Jetpack Compose, Hilt, Navigation Compose y ViewModel con StateFlow; y una API diseñada con ASP.NET Core, Entity Framework Core y PostgreSQL. Al cierre del Sprint 3 los cuatro productos están publicados: el Landing Page en GitHub Pages, el portal del asesor en Vercel, la API con PostgreSQL en Render y la aplicación Android en Firebase App Distribution. El móvil y el portal web consumen la API desplegada.

<div style="page-break-after: always;"></div>

| Nivel de verificación | Componentes y procesos prioritarios | Historias relacionadas | Criterio de aceptación |
|---|---|---|---|
| Unit Testing | Método francés, conversión de tasas, cálculo de indicadores, validación de entradas y elegibilidad al BBP | US01, US02, US04, US05, US15, SP02 | Reglas matemáticas y de negocio correctas de manera aislada |
| Integration Testing | Autenticación, servicio de simulación, persistencia, consentimiento, API y clientes web/móvil | TS02, TS06, TS07, TS08, US21–US25 | Intercambio de datos coherente y aplicación de permisos entre componentes |
| Behavior-Driven Development | Simulación sin registro, validación de cuota inicial, aplicación del BBP, gestión autorizada de leads y administración de parámetros | US01, US05, US09, US10, US11, US15, US21, US23–US25 | Cumplimiento de escenarios expresados en lenguaje del dominio |
| System Testing | Navegación del sitio, resultados hipotecarios, acceso móvil y recorrido comprador–asesor | US14–US20, US13, US26, US21–US25 | Recorridos funcionales y seguros, con manejo comprensible de errores |

Conforme a las verificaciones documentadas en `docs/bdd-and-static-analysis.md` del repositorio backend, el **30 de noviembre de 2026** se ejecutaron las suites de la API sobre `develop`, con el SDK de .NET 9.0.321. Los resultados fueron los siguientes:

| Producto | Suite | Pruebas aprobadas | Pruebas fallidas |
|---|---|---:|---:|
| API | `HipoSim.FinancialEngine.Tests` | 121 | 0 |
| API | `HipoSim.Simulations.Tests` | 123 | 0 |
| API | `HipoSim.Api.Tests` | 187 | 0 |
| **Total API** | | **431** | **0** |
| Herramientas Python | `python -m unittest discover -s tools/tests` | 40 | 0 |

**Verificación complementaria de los clientes.** La aplicación Android dispone de un pipeline de integración continua que ejecuta `ktlintCheck`, `lintDebug`, `testDebugUnitTest` y `assembleDebug`. Se verificó una ejecución satisfactoria asociada a la integración del consumo de parámetros financieros del PR móvil #30. Por su parte, el frontend web cuenta con un workflow que ejecuta ESLint, comprobación de tipos TypeScript, pruebas unitarias y de componentes con Vitest y compilación de producción. La existencia de estos workflows acredita los controles configurados; sus resultados deben asociarse a ejecuciones específicas antes de afirmar su aprobación.

Las **431 pruebas de la API** finalizaron satisfactoriamente. Adicionalmente, las 40 pruebas de las herramientas Python se ejecutaron sin fallos. Estas últimas se presentan por separado debido a que corresponden a otro entorno de ejecución.

La aplicación Android registró previamente 292 pruebas unitarias, además de pruebas de interfaz instrumentadas. El portal web dispone de pruebas unitarias y de componentes. Estos resultados corresponden a las evidencias documentadas de sus respectivas suites y no se incluyen en el conteo actualizado del backend.

**Fuente técnica:** `docs/bdd-and-static-analysis.md`, secciones 3 y 4, repositorio `hiposim-backEnd`.

<div style="page-break-after: always;"></div>

### **6.1.1. Core Entities Unit Tests**

Organizamos las pruebas unitarias alrededor de las entidades y servicios de mayor criticidad financiera: `Property`, `Simulation`, `AmortizationEntry`, `FinancialIndicatorResult`, `StateBenefit` y `AdminParameter`, así como los componentes de cálculo `FinancialEngine` y `BenefitsEngine`. El aislamiento de estas reglas impide que errores de interfaz, comunicación o almacenamiento oculten defectos de cálculo. En el cliente Android, las pruebas de lógica y estado se separan de las pruebas de interfaz para comprobar los cambios de estado del `ViewModel` sin depender de la navegación completa.

La principal regla de simulación corresponde al método de amortización francés, con cuotas periódicas calculadas a partir del capital financiado, la tasa efectiva periódica y el plazo. Usamos la siguiente expresión como referencia de consistencia del motor financiero:

\[
C=P\frac{i(1+i)^n}{(1+i)^n-1}
\]

Donde `C` es la cuota periódica, `P` representa el capital financiado, `i` es la tasa efectiva del periodo y `n` corresponde al número de cuotas. Para convertir una tasa efectiva anual (`TEA`) a una tasa mensual efectiva, aplicamos:

\[
i=(1+TEA)^{1/12}-1\]

La fórmula supone un escenario de amortización regular, sin gracia ni cargos adicionales integrados en la cuota. Los seguros, comisiones y otros cargos se consideran por separado en el cálculo del costo efectivo total cuando corresponden. La TCEA no debe tratarse como equivalente a la TEA si existen costos adicionales.

<div style="page-break-after: always;"></div>

**Matriz de casos unitarios del núcleo funcional**

| ID | Clase o componente | Comportamiento bajo prueba | Datos y condición | Resultado esperado | Referencia |
|---|---|---|---|---|---|
| UT-01 | `Property` / validación de entrada | Validar el valor de la vivienda | Precio igual a cero o negativo | Rechazo del dato de entrada; no se inicia el cálculo | US01, TS06 |
| UT-02 | `Simulation` | Verificar la cuota inicial mínima | Cuota inicial inferior al 10 % del precio | Error de validación que informa el mínimo permitido | US01, TS06 |
| UT-03 | `Simulation` | Aceptar el límite de cuota inicial | Cuota inicial exactamente del 10 % | Entrada aceptada cuando los restantes datos son válidos | US01 |
| UT-04 | `FinancialEngine` | Convertir TEA a tasa efectiva mensual | TEA positiva expresada en forma decimal | Resultado consistente con `(1 + TEA)^(1/12) - 1` | US01, SP02 |
| UT-05 | `FinancialEngine` | Obtener la cuota francesa sin periodo de gracia | Capital positivo, tasa válida y 240 cuotas | Cuota positiva y consistente con el cálculo de referencia | US01, SP02 |
| UT-06 | `AmortizationEntry` | Distribuir capital e intereses | Primera cuota de un cronograma regular | Interés calculado sobre el saldo inicial y amortización igual a cuota menos interés | US02 |
| UT-07 | `Simulation` | Liquidar el préstamo al final del plazo | Cronograma completo del crédito | Saldo final igual a cero, considerando el ajuste de redondeo de la última cuota | US02 |
| UT-08 | `StateBenefit` / `BenefitsEngine` | Aplicar el Bono del Buen Pagador | Vivienda elegible y bono activado | Reducción del capital financiado y recálculo de la cuota | US05, US15 |
| UT-09 | `StateBenefit` / `BenefitsEngine` | Rechazar beneficio fuera de rango | Vivienda que no cumple el rango configurado | No se aplica el bono ni se altera el préstamo original | US05 |
| UT-10 | `FinancialIndicatorResult` | Comprobar coherencia de indicadores | Escenario válido con costos financieros | VAN, TIR y TCEA generados a partir de flujos consistentes | US04 |
| UT-11 | `Simulation` / `FinancialEngine` | Calcular gracia parcial | Tres meses de gracia parcial | Pago de intereses durante los tres primeros meses y cuota posterior recalculada | US03 |
| UT-12 | `Simulation` / `FinancialEngine` | Calcular gracia total | Tres meses de gracia total | Ausencia de pagos iniciales y capitalización de intereses | US03 |
| UT-13 | Lógica de autorización y consentimiento | Impedir la creación de un lead no autorizado | Consentimiento ausente o falso | No se habilita el envío ni se genera un lead | US21, TS08 |
| UT-14 | Estado de sesión Android | Restringir una operación de usuario registrado | Comprador sin sesión activa | Se solicita autenticación antes de compartir una simulación | US13, US21, US26 |

Para establecer un caso de referencia reproducible empleamos los datos de simulación definidos en la documentación de la API: vivienda de **S/ 280 000**, cuota inicial de **S/ 42 000**, TEA de **8,5 %**, plazo de **240 meses** y ausencia de periodo de gracia. El capital inicial, antes de cualquier subsidio, es **S/ 238 000**. Si el escenario es elegible y el beneficio aplicado asciende a **S/ 18 200**, el capital pasa a **S/ 219 800**. Estas igualdades constituyen verificaciones determinísticas del cálculo del principal; la cuota, los indicadores y el cronograma deben contrastarse con el motor de referencia y con la definición efectiva de seguros y redondeos.

También utilizamos pruebas de límites: cuota inicial exactamente igual al mínimo, precio de vivienda en los extremos de un rango de beneficio, tasas válidas muy bajas, plazos en sus valores extremos admitidos y redondeo de centavos. En las verificaciones del cronograma comprobamos las invariantes `cuota = interés + amortización`, `saldo final = saldo inicial - amortización` y la conservación del capital amortizado. La comparación con el proyecto de referencia **AutoFinance Pro** forma parte de la historia técnica SP02 y permite detectar diferencias introducidas al portar las fórmulas financieras a C#.

Los casos UT-01 a UT-12 están cubiertos por las suites `HipoSim.FinancialEngine.Tests` y `HipoSim.Simulations.Tests` de la API, incluidos los de gracia parcial y total (UT-11 y UT-12), que fijan la cuota esperada de los ejemplos del contrato. Los casos UT-13 y UT-14 están cubiertos por las pruebas unitarias de la aplicación Android, donde los casos de uso de envío a inmobiliarias y de guardado de escenarios rechazan la operación sin sesión o sin consentimiento.

<div style="page-break-after: always;"></div>

### **6.1.2. Core Integration Tests**

Definimos nuestras pruebas de integración a partir de las dependencias entre el motor de cálculo, los servicios de aplicación, los controladores REST, el acceso a PostgreSQL y los clientes que consumen los endpoints. El objetivo es detectar discrepancias que no son visibles durante las pruebas unitarias, tales como transformaciones incorrectas de datos, pérdida de consentimiento, problemas de autenticación, filtrado insuficiente de leads o respuestas incompatibles con los modelos del frontend.

El contrato REST diseñado en la sección 5.2.6 constituye la base de las verificaciones. Las peticiones de simulación utilizan `POST /api/simulations`; el registro y el inicio de sesión utilizan `POST /api/auth/register` y `POST /api/auth/login`; mientras que el flujo comercial utiliza `POST /api/leads`, `GET /api/leads`, `GET /api/leads/{id}` y `PATCH /api/leads/{id}/status`.

| ID | Integración | Solicitud o evento | Verificación esperada | Historias |
|---|---|---|---|---|
| IT-01 | Controlador de simulación → motor financiero | `POST /api/simulations` con datos válidos | HTTP 200 y respuesta con cuota, indicadores y cronograma consistentes | US01, US02, US04, TS06 |
| IT-02 | Validación → API | Cuota inicial inferior al 10 % o campos obligatorios ausentes | HTTP 400 con información de validación; no se persiste una simulación inválida | US01, TS06 |
| IT-03 | Registro → servicio de usuarios → base de datos | `POST /api/auth/register` con usuario nuevo | HTTP 201 y usuario disponible para autenticación | US13, TS07 |
| IT-04 | Restricción de unicidad → base de datos | Registro de correo electrónico ya existente | HTTP 409; no se duplica el usuario | TS07 |
| IT-05 | Autenticación → emisión de token | Credenciales correctas e incorrectas | HTTP 200 con JWT válido o HTTP 401, según el caso | US22, US26, TS07 |
| IT-06 | Comprador → API de leads → persistencia | `POST /api/leads` con consentimiento expreso | HTTP 201, lead generado y consentimiento asociado a la operación | US21, TS08 |
| IT-07 | Validación de privacidad → API de leads | Solicitud de envío sin consentimiento | HTTP 400 y ausencia de lead registrado | US21, TS08 |
| IT-08 | Asesor → API de leads → autorización | `GET /api/leads` con token del asesor | HTTP 200 y solamente los leads permitidos para su inmobiliaria | US23, TS08 |
| IT-09 | Middleware de autenticación → API | Consulta de leads sin token | HTTP 401 y ausencia de datos personales en la respuesta | US23, TS08 |
| IT-10 | Portal Vue → API | Apertura de bandeja, ficha y actualización de estado | Datos mostrados y actualizados de acuerdo con la respuesta del servicio | US23, US24, US25 |
| IT-11 | Aplicación Android → API | Simulación autenticada o anónima, según la operación | Estado del `ViewModel` y resultados compatibles con el contrato REST | US01, US04, US26 |
| IT-12 | Entity Framework Core → PostgreSQL | Escritura y lectura de una simulación o lead | Persistencia y recuperación sin alterar importes, propietarios ni permisos | TS02, TS08 |

**Contrato representativo de simulación**

```json
{
  "propertyPrice": 280000.00,
  "downPayment": 42000.00,
  "annualEffectiveRate": 0.085,
  "termInMonths": 240,
  "gracePeriodMonths": 0,
  "graceType": "none",
  "applyGoodPayerBonus": true
}
```

La respuesta satisfactoria debe identificar la simulación, informar el capital financiado y la cuota, devolver los indicadores de evaluación y proporcionar el cronograma correspondiente. El resultado no puede considerarse correcto solamente por recibir HTTP 200: los importes deben conservar sus relaciones matemáticas, la elegibilidad al beneficio debe respetar los parámetros vigentes y la estructura del JSON debe resultar compatible con la interfaz consumidora.

El flujo de integración más importante combina el envío voluntario de una simulación por parte del Comprador con la consulta posterior del Asesor. Verificamos este contrato en dos sentidos: un consentimiento válido habilita la creación del lead y su visualización dentro del ámbito autorizado; la ausencia de consentimiento impide el registro y la divulgación. Asimismo, una inmobiliaria no debe acceder a contactos pertenecientes a otra organización mediante el cambio de identificadores o la modificación de parámetros en la solicitud.

Las verificaciones IT-01 a IT-12 están automatizadas en `HipoSim.Api.Tests`, que levanta la API completa con `WebApplicationFactory` y comprueba los códigos de respuesta, la autorización por rol y la conformidad de cada respuesta con el contrato OpenAPI. Además, en el Sprint 3 agregamos pruebas para `POST /api/scenarios` y `GET /api/scenarios` (US06), `POST /api/events` (TS09) y `GET /api/simulations/{id}/report` (TS03, con respuestas 200, 403 y 404). Los recorridos de la aplicación móvil contra la API desplegada se documentan en el Capítulo V.

<div style="page-break-after: always;"></div>

### **6.1.3. Core Behavior-Driven Development**

Adoptamos BDD como mecanismo de comunicación entre requisitos, implementación y verificación. Cada escenario describe un comportamiento observable por el usuario o por el consumidor del servicio, sin incorporar detalles internos del código ni decisiones particulares de diseño de pantallas. La nomenclatura y el formato Gherkin permiten relacionar directamente las especificaciones con las historias de usuario del Product Backlog.

Los escenarios siguientes expresan las reglas principales de HipoSim con la estructura **Dado–Cuando–Entonces**. El texto es compatible con el dialecto español de Gherkin y mantiene los identificadores funcionales utilizados en el informe.

**Simulación hipotecaria sin registro: US01, US15 y TS06**

```gherkin
# language: es
@US01 @US15 @TS06 @simulation
Característica: Simulación hipotecaria básica
  Como comprador de primera vivienda
  Quiero calcular el costo estimado de mi crédito
  Para evaluar una alternativa antes de registrarme

  Escenario: Simulación válida sin cuenta de usuario
    Dado que el comprador no ha iniciado sesión
    Y que el precio de la vivienda es S/ 280000
    Y que la cuota inicial es S/ 42000
    Y que el plazo es de 240 meses
    Cuando solicita la simulación hipotecaria
    Entonces el sistema genera un cronograma de amortización
    Y presenta una cuota mensual estimada
    Y no exige el registro de una cuenta

  Escenario: Cuota inicial inferior al mínimo permitido
    Dado que el precio de la vivienda es S/ 280000
    Y que la cuota inicial es S/ 20000
    Cuando el comprador solicita la simulación
    Entonces el sistema rechaza los parámetros ingresados
    Y comunica que la cuota inicial mínima es del 10 por ciento
```
<div style="page-break-after: always;"></div>

**Bono del Buen Pagador: US05 y US15**

```gherkin
# language: es
@US05 @US15 @benefits
Característica: Evaluación del Bono del Buen Pagador
  Como comprador de primera vivienda
  Quiero evaluar el beneficio estatal aplicable
  Para conocer cómo afecta al monto financiado

  Escenario: Aplicación de un bono a una vivienda elegible
    Dado que la vivienda cumple los rangos vigentes del beneficio
    Y que el comprador solicita aplicar el Bono del Buen Pagador
    Cuando el sistema procesa la simulación
    Entonces el monto financiado disminuye según el bono aplicable
    Y la cuota mensual se recalcula con el nuevo capital

  Escenario: Vivienda fuera del rango admitido
    Dado que la vivienda no cumple los rangos vigentes del beneficio
    Cuando el comprador solicita aplicar el Bono del Buen Pagador
    Entonces el sistema informa que la vivienda no es elegible
    Y conserva el monto financiado sin subsidio
```

**Consentimiento para compartir la simulación: US21 y TS08**

```gherkin
# language: es
@US21 @TS08 @privacy
Característica: Intercambio autorizado de simulaciones
  Como comprador registrado
  Quiero decidir si comparto mi simulación con una inmobiliaria
  Para recibir contacto comercial solamente cuando lo autorice

  Escenario: Envío voluntario de la simulación
    Dado que el comprador tiene una sesión válida
    Y que dispone de una simulación completada
    Y que autoriza expresamente compartirla con una inmobiliaria
    Cuando solicita el envío de su simulación
    Entonces el sistema registra el consentimiento asociado al envío
    Y crea el lead para la inmobiliaria autorizada

  Escenario: Envío sin consentimiento
    Dado que el comprador tiene una simulación completada
    Y que no autoriza compartir sus datos
    Cuando intenta enviar su simulación a una inmobiliaria
    Entonces el sistema rechaza el envío
    Y no crea un lead
    Y no revela información financiera del comprador
```
<div style="page-break-after: always;"></div>

**Acceso y seguimiento de leads: US22, US23, US24, US25 y TS08**

```gherkin
# language: es
@US22 @US23 @US24 @US25 @TS08 @leads
Característica: Gestión segura de interesados inmobiliarios
  Como asesor de inmobiliaria
  Quiero consultar y dar seguimiento a los interesados autorizados
  Para atender sus solicitudes manteniendo la confidencialidad

  Escenario: Consulta de leads de la inmobiliaria autorizada
    Dado que el asesor ha iniciado sesión correctamente
    Y que existen leads autorizados para su inmobiliaria
    Cuando consulta su bandeja de interesados
    Entonces el sistema presenta los leads de su inmobiliaria
    Y no muestra los leads asociados a otras inmobiliarias

  Escenario: Actualización de seguimiento de un lead propio
    Dado que el asesor ha iniciado sesión correctamente
    Y que el lead pertenece a su inmobiliaria
    Cuando actualiza el estado de seguimiento del lead
    Entonces el sistema conserva el nuevo estado
    Y permite consultar el cambio realizado

  Escenario: Consulta sin autenticación
    Dado que el asesor no dispone de una sesión válida
    Cuando solicita la bandeja de interesados
    Entonces el sistema deniega el acceso
    Y no expone datos personales ni financieros
```

<div style="page-break-after: always;"></div>

**Administración de parámetros: US09, US10 y US11**

```gherkin
# language: es
@US09 @US10 @US11 @parameters
Característica: Administración de parámetros del simulador
  Como administrador de HipoSim
  Quiero actualizar y previsualizar la tasa de referencia y los rangos del bono
  Para mantener vigentes los valores sin publicar un cambio por error

  Escenario: Actualización de la TEA de referencia
    Dado que el administrador ingresa una TEA válida con su documento de respaldo
    Cuando confirma la actualización
    Entonces el sistema guarda el nuevo valor con su fecha de vigencia
    Y registra el cambio en el historial

  @pending
  Escenario: Uso de la TEA guardada en las nuevas simulaciones
    Dado que el administrador actualizó la TEA de referencia
    Cuando se solicita una nueva simulación
    Entonces el sistema la calcula con la TEA guardada

  Escenario: TEA negativa o igual a cero
    Dado que el administrador ingresa una TEA negativa o igual a cero
    Cuando intenta confirmar la actualización
    Entonces el sistema rechaza el valor
    Y mantiene la TEA vigente

  Escenario: Nuevos tramos del bono
    Dado que la normativa cambia
    Cuando el administrador ajusta los rangos de precio y los montos del bono
    Entonces las nuevas simulaciones evalúan la elegibilidad con los nuevos tramos

  Escenario: Previsualización sin publicar el cambio
    Dado que la TEA vigente es 8,85 %
    Y que el administrador propone una TEA de 9 %
    Cuando solicita una previsualización
    Entonces el sistema muestra la cuota anterior de S/ 1908,88 y la cuota nueva de S/ 1928,22 de la simulación estándar
    Y no publica el cambio

  Escenario: Acceso restringido al administrador
    Dado que quien llama no ha iniciado sesión o tiene el rol de comprador o de asesor
    Cuando intenta cambiar o previsualizar un parámetro
    Entonces el sistema deniega el acceso
    Y no guarda ningún cambio
```

La simulación estándar de la previsualización corresponde a una vivienda de **S/ 280 000**, con cuota inicial de **S/ 42 000**, plazo de **240 meses** y Bono del Buen Pagador. Las cuotas del ejemplo no incluyen seguros.

El uso de la TEA guardada en las nuevas simulaciones forma parte del criterio de aceptación de US09 y **todavía no está implementado**: `POST /api/simulations` calcula con la TEA que envía el cliente, por eso ese escenario se marca como `@pending`. Los demás escenarios de este bloque tienen pruebas automatizadas (xUnit) en la API. El archivo `tests/acceptance/features/parameters.feature` y el documento `docs/bdd-and-static-analysis.md` del repositorio de la API detallan las pruebas que corresponden a cada escenario.

Los escenarios BDD de HipoSim se encuentran especificados en archivos `.feature` mediante Gherkin. En el backend se documentaron escenarios para simulación hipotecaria, periodo de gracia, generación de reportes PDF y administración de parámetros financieros.

El archivo `parameters.feature`, actualizado el 30 de noviembre de 2026, incorpora **13 escenarios de aceptación** relacionados con US09, US10 y US11: doce etiquetados como `@implemented` y uno como `@pending`. Los comportamientos implementados cuentan con trazabilidad hacia pruebas xUnit, incluidas las clases `ParametersEndpointTests`, `ParameterUpdatesTests` y `ParameterPreviewTests`.

Los archivos `.feature` no se ejecutan automáticamente mediante Reqnroll o SpecFlow. La etiqueta `@implemented` identifica escenarios cuya verificación está relacionada con pruebas xUnit documentadas, por lo que no debe interpretarse como evidencia de una ejecución automatizada de Gherkin.

Esta trazabilidad permite relacionar los criterios de aceptación con las verificaciones técnicas sin confundir la especificación de comportamiento con su ejecución.

Las reglas de privacidad se consideran transversales: el consentimiento tiene que ser explícito, la identidad del comprador debe estar autenticada para compartir y el asesor solamente puede acceder a los leads para los que posee autorización. Así preservamos la finalidad informativa de HipoSim y el tratamiento responsable de los datos personales descrito en la Ley N.° 29733.

<div style="page-break-after: always;"></div>

### **6.1.4. Core System Tests**

Las pruebas de sistema abarcan el comportamiento completo de los productos digitales y los recorridos que conectan al visitante, al comprador registrado y al asesor. Evaluamos la navegación, la validación de formularios, la visualización financiera, los permisos, la experiencia responsiva y la comunicación con servicios externos al cliente. Priorizamos las rutas que afectan directamente una decisión económica o que pueden exponer información personal.

| ID | Producto o recorrido | Procedimiento funcional | Resultado esperado | Alcance documentado |
|---|---|---|---|---|
| ST-01 | Landing Page | Acceder al sitio publicado y recorrer Inicio, Producto, Beneficios y Preguntas | Navegación disponible mediante HTTPS, enlaces operativos y contenido responsivo | Landing Page publicada |
| ST-02 | Landing Page | Ejecutar una simulación básica sin registrarse | Presentación de cuota, préstamo neto y TCEA referencial sin solicitar cuenta | Función descrita en Sprint 1 |
| ST-03 | Landing Page | Cambiar entre español e inglés y navegar por las secciones | Traducciones visibles y conservación de la preferencia mediante `localStorage` | Función descrita en Sprint 1 |
| ST-04 | Landing Page + API | Enviar el formulario de contacto, primero incompleto y luego completo | Validación de los campos y registro del mensaje con `POST /api/contact-messages` | Verificado contra la API desplegada (US19) |
| ST-05 | Android | Consultar resultados y abrir el registro contextual | Estados y navegación coherentes, incluso con sesión simulada | Pantallas implementadas en Sprint 1 |
| ST-06 | Android + API | Registrarse, autenticarse y simular desde el móvil | Sesión real, cálculo devuelto por la API y resultados consistentes | Verificado contra la API desplegada |
| ST-07 | Android + API | Compartir una simulación tras aceptar el consentimiento | Lead generado solamente después de la autorización expresa | Verificado contra la API desplegada |
| ST-08 | Portal web + API | Iniciar sesión como asesor y consultar bandeja y ficha | Visualización de leads autorizados provenientes de la API | Verificado contra la API desplegada |
| ST-09 | Portal web + API | Actualizar el estado de un lead y consultar el seguimiento | Cambio persistente sin afectar leads de otras inmobiliarias | Verificado contra la API desplegada |
| ST-10 | Recorrido transversal | Intentar compartir sin consentimiento o consultar leads sin token | Operaciones rechazadas y ausencia de exposición de datos | Criterio de seguridad transversal |
| ST-11 | Web y Android | Interrumpir o hacer fallar una solicitud de servicio | Error comprensible y estado de interfaz coherente, sin confirmar una operación fallida | Criterio de robustez |
| ST-12 | Android | Ejecutar pruebas automatizadas de interfaz en emulador | Verificación de los flujos de interfaz incluidos en la suite móvil | Pruebas de interfaz instrumentadas de la suite móvil |
| ST-13 | Android + API | Simular con gracia parcial y total, guardar dos escenarios, compararlos y descargar el PDF | Cronograma con los meses de gracia marcados, escenarios listados, diferencias resaltadas y PDF con resumen y cronograma | Sprint 3 (US03, US06, US07 y US08) |
| ST-14 | Landing Page y Android | Usar los productos y revisar la tabla `usage_events` | Eventos anónimos registrados, sin datos personales | Sprint 3 (TS09, TS10a y TS10b) |



<div style="page-break-after: always;"></div>

## **6.2. Static Code Analysis & Verification**

Complementamos las pruebas con análisis estático en cada producto. En la aplicación Android y en el portal web, el análisis se ejecuta en cada Pull Request dentro de la integración continua; en la API se realizaron verificaciones documentadas durante los Sprints 3 y 4, utilizando herramientas del SDK de .NET 9.

### **6.2.1. Coding Standard & Code Conventions**

| Producto | Estándar | Herramienta que lo verifica |
|---|---|---|
| Aplicación Android | Convenciones oficiales de Kotlin y reglas de Compose | `ktlint` y Android Lint (`lintDebug`) |
| Portal web | Reglas de ESLint para Vue 3 y TypeScript | `npm run lint` y `npm run type-check` |
| API | Convenciones de C# de .NET y reglas de calidad CA | Analizadores de .NET en modo Recommended y `dotnet format` |
| Todos | Conventional Commits y GitFlow | Revisión de cada Pull Request |

### **6.2.2. Code Quality & Code Security**

El análisis estático de la API fue actualizado el **30 de noviembre de 2026** sobre el commit `f1a65a0` de `develop`, utilizando el SDK de .NET 9.0.321. Los resultados se contrastaron con la medición del 9 de noviembre para identificar cambios en la calidad del código.

| Verificación | 09/11/2026 | 30/11/2026 |
|---|---:|---:|
| Compilación por defecto: errores | 0 | 0 |
| Compilación por defecto: advertencias | 0 | 0 |
| Analizadores .NET Recommended | 179 advertencias | 258 advertencias |
| Hallazgos de `dotnet format` | 651 | 691 |
| Paquetes con vulnerabilidades conocidas | 0 | 0 |
| Paquetes en desuso | `xunit 2.9.2` | `xunit 2.9.2` |

La medición más reciente identificó **258 advertencias de analizadores**, principalmente relacionadas con convenciones de nomenclatura en las pruebas unitarias. Asimismo, `dotnet format` reportó **691 hallazgos**, distribuidos en 646 observaciones de espacios en blanco y 45 sugerencias de estilo y calidad.

**Clasificación y tratamiento de hallazgos**

| Hallazgo | Cantidad | Interpretación y decisión |
|---|---:|---|
| CA1707: guiones bajos en nombres de pruebas | 241 | Aceptado por corresponder a convenciones descriptivas de las pruebas. |
| CA1305: conversiones sin cultura explícita | 7 | Riesgo bajo; se recomienda utilizar `CultureInfo.InvariantCulture`. |
| CA1861: arreglos constantes | 3 | Aceptado en migraciones generadas por Entity Framework Core. |
| CA1848: registro de mensajes | 1 | Sugerencia de rendimiento aceptada. |
| Otras reglas CA | 6 | Observaciones de estilo o rendimiento sin fallos funcionales acreditados. |
| Espacios en blanco | 646 | Corrección recomendada mediante `dotnet format whitespace`. |
| Sugerencias de formato y estilo | 45 | Recomendaciones de calidad, sin impacto funcional demostrado. |

Entre ambas mediciones se sumaron 79 advertencias en modo Recommended; 75 de ellas son CA1707 de pruebas nuevas. En formato se sumaron 25 hallazgos de espacios en blanco y 15 sugerencias de estilo. Los 25 de espacios en blanco y 7 de las sugerencias están en el código y las pruebas de los parámetros de administración.

Las pruebas de seguridad funcional verifican el rechazo de solicitudes sin autenticación (HTTP 401) o sin autorización suficiente (HTTP 403). Asimismo, se documentaron controles de limitación de solicitudes y restricciones para evitar el registro de datos personales en los eventos de uso. Estas comprobaciones complementan la revisión de dependencias, aunque no sustituyen un análisis especializado de seguridad del código.

La ausencia de errores de compilación y de vulnerabilidades conocidas en los paquetes revisados constituye un resultado favorable. Sin embargo, los hallazgos de formato evidencian oportunidades de mejora en la uniformidad del código.

La revisión no incluyó herramientas específicas de análisis de seguridad como CodeQL o SonarCloud. Asimismo, los análisis estáticos de la API se ejecutaron manualmente y no formaban parte de su integración continua en el corte documentado.

**Fuente técnica:** `docs/bdd-and-static-analysis.md`, sección 2, repositorio `hiposim-backEnd`.

<div style="page-break-after: always;"></div>

## **6.3. Validation Interviews**

Las entrevistas de validación tienen como finalidad evaluar la experiencia de los usuarios al interactuar con las funcionalidades implementadas en HipoSim. Mediante estas entrevistas buscamos identificar dificultades de navegación, problemas de comprensión de los resultados financieros y oportunidades de mejora en la plataforma.

### **6.3.1. Diseño de entrevistas**

Para las entrevistas de validación se han elaborado preguntas dirigidas a los dos segmentos objetivo de HipoSim: compradores de primera vivienda y representantes de inmobiliarias.

Los participantes interactuarán con las funcionalidades correspondientes a su segmento y posteriormente responderán preguntas relacionadas con la facilidad de uso, claridad de la información, navegación y utilidad de la plataforma.

**Segmento objetivo: Compradores de primera vivienda**

1. ¿Qué impresión tuviste al ingresar por primera vez a HipoSim? ¿Comprendiste el propósito de la plataforma?
2. ¿Qué tan sencillo te resultó ingresar los datos para realizar una simulación hipotecaria?
3. ¿La aplicación te informó claramente cuando realizaste una simulación o guardaste un escenario?
4. ¿Qué términos financieros comprendiste y cuáles te resultaron difíciles de interpretar?
5. ¿Tuviste dificultades para regresar a una pantalla anterior, modificar los datos o realizar una nueva simulación?
6. ¿Encontraste fácilmente el cronograma de pagos y comprendiste la información presentada?
7. ¿Qué tan sencillo te resultó guardar y comparar diferentes escenarios hipotecarios?
8. Al comparar escenarios, ¿cómo identificaste cuál tenía la menor cuota mensual y cuál tenía el menor costo total?
9. ¿Encontraste errores, mensajes confusos o elementos visuales que dificultaran el uso de la aplicación?
10. ¿Qué mejorarías o agregarías en HipoSim para evaluar la compra de una vivienda?

**Segmento objetivo: Inmobiliarias**

1. ¿Qué impresión tuviste al ingresar por primera vez a la plataforma web de HipoSim?
2. ¿Te resultó sencillo identificar las funcionalidades disponibles en el menú de navegación?
3. ¿Qué tan fácil fue encontrar y revisar las solicitudes de los compradores interesados?
4. ¿La información presentada en cada solicitud te pareció suficiente para realizar un seguimiento comercial?
5. ¿Comprendiste los estados disponibles para gestionar las solicitudes de los compradores?
6. ¿Encontraste dificultades al actualizar el estado de una solicitud o registrar una nota de seguimiento?
7. ¿La información de la simulación hipotecaria te resultó clara y útil para conocer las necesidades del comprador?
8. ¿La plataforma te informó correctamente cuando realizaste una actualización?
9. ¿Encontraste errores o inconsistencias en la interfaz y sus funcionalidades?
10. ¿Qué funcionalidades o mejoras considerarías necesarias para utilizar HipoSim en tu trabajo?

Las respuestas obtenidas permitirán identificar oportunidades de mejora relacionadas con las heurísticas de usabilidad y evaluar si las funcionalidades implementadas responden a las necesidades de ambos segmentos objetivo.


<div style="page-break-after: always;"></div>

### **6.3.2. Registro de entrevistas**

En esta sección se documentan las entrevistas de validación realizadas con los segmentos objetivo de HipoSim, para evaluar la usabilidad, claridad y utilidad de sus funcionalidades.


#### **Segmento 1: Comprador de Primera Vivienda**

Se realizaron cuatro entrevistas presenciales los días 29 y 30 de noviembre de 2026, utilizando la aplicación móvil de HipoSim en un entorno local. Para facilitar la interacción y respetar la comodidad de los participantes, no se efectuaron grabaciones audiovisuales. Los resultados experimentales se desarrollan en el Capítulo VIII.

##### Entrevista #1: César Honorio

| Campo | Descripción |
|---|---|
| Nombre | César |
| Apellido | Honorio|
| Edad | 23 años |
| Evidencia | Registro descriptivo de entrevista presencial |
| Duración | 7:10 min |
| Resumen | Evaluó una simulación de S/ 280 000 y destacó la sencillez del formulario y la comparación de cuotas. Presentó dudas sobre la TCEA y los requisitos del Bono del Buen Pagador. Se identificó la necesidad de incorporar explicaciones financieras más claras. |

##### Entrevista #2: Gustavo Honorio

| Campo | Descripción |
|---|---|
| Nombre | Gustavo |
| Apellido | Honorio |
| Edad | 24 años |
| Evidencia | Registro descriptivo de entrevista presencial |
| Duración | 5:39 min |
| Resumen | Consideró la aplicación sencilla y cómoda. Comparó alternativas hipotecarias, identificó una cuota mensual de S/ 943,15 y reconoció empates entre valores mínimos. Valoró la claridad de los resultados y el resaltado mediante colores. |

##### Entrevista #3: Alec Azcarruz

| Campo | Descripción |
|---|---|
| Nombre | Alec |
| Apellido | Azcarruz |
| Edad | 25 años |
| Evidencia | Registro descriptivo de entrevista presencial |
| Duración | 6:41 min |
| Resumen | Realizó tres simulaciones y consideró claro el proceso de interacción. Comparó las cuotas de distintas viviendas, pero presentó dificultades para comprender la amortización, los intereses y la TCEA. Sugirió incluir explicaciones financieras y características de los inmuebles. |

##### Entrevista #4: Dannfer Marrufo

| Campo | Descripción |
|---|---|
| Nombre | Dannfer |
| Apellido | Marrufo |
| Edad | 21 años |
| Evidencia | Registro descriptivo de entrevista presencial |
| Duración | 9:27 min|
| Resumen | Destacó la facilidad de simulación y comparó alternativas según cuota mensual y costo total. Identificó que los valores mínimos podían corresponder a escenarios distintos y reconoció empates. Recomendó mejorar la presentación visual y los colores de la aplicación. |

**Síntesis de resultados:** Los cuatro entrevistados valoraron favorablemente la experiencia de uso y realizaron comparaciones hipotecarias. Dos expresaron dudas financieras y dos reconocieron empates de manera explícita. Estos hallazgos se analizan en la sección 8.4.1.

<div style="page-break-after: always;"></div>

#### **Segmento 2: Inmobiliarias**

<table>
    <thead>
        <tr>
            <th colspan="2">Entrevista #1</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Nombre</td>
            <td>Carlos Alexander </td>
        </tr>
        <tr>
            <td>Apellido</td>
            <td>Pebe Dueñas</td>
        </tr>
        <tr>
            <td>Edad</td>
            <td>31</td>
        </tr>
        <tr>
            <td>Evidencia</td>
            <td><div align="center">
    <img src="../assets/10-chapter-6/entrevistas-av2/seg2-carlos-pebe.png" width="350">
</div></td>
        </tr>
        <tr>
            <td>Link</td>
            <td>  <a href="<https://drive.google.com/file/d/1lBARHJ5aXndSZkgL7pgg14L03eFD84jq/view?usp=drive_link>">
        Entrevista Carlos Pebe
    </a></td>
        </tr>
        <tr>
            <td>Duración de la entrevista</td>
            <td>05:29 min</td>
        </tr>
        <tr>
            <td>Resumen</td>
            <td>
La entrevista con Carlos Pebe, de 31 años, asesor inmobiliario de Interbank, permitió evaluar la usabilidad y funcionalidad de la plataforma web **HipoSim** desde la perspectiva de un profesional con experiencia en el sector inmobiliario. El entrevistado destacó que la plataforma es **intuitiva, presenta funcionalidades simplificadas y facilita la interacción con los clientes**. Asimismo, identificó fácilmente las opciones del menú, el dashboard, la gestión de leads y las notificaciones.

Respecto a la gestión de solicitudes, señaló que resulta sencillo **consultar la información de los compradores, acceder a sus simulaciones hipotecarias, actualizar los estados y registrar notas de seguimiento**. No presentó dificultades durante estas actividades y confirmó que las actualizaciones de estado se reflejan correctamente en la plataforma. Además, consideró que la información financiera de las simulaciones es **clara y útil para conocer las necesidades del comprador antes de establecer una primera comunicación**.

El entrevistado considera que **HipoSim sería una herramienta de apoyo para facilitar el seguimiento de potenciales compradores y mejorar la comunicación con los clientes**. Durante la evaluación no identificó errores ni dificultades significativas, destacando que la información presentada es concisa, clara y suficiente para iniciar el contacto con el comprador. Finalmente, manifestó conformidad con el diseño visual y los colores utilizados, sin proponer cambios específicos en la interfaz.

#### Hallazgos importantes

- **Usabilidad:** la plataforma es intuitiva y sus funcionalidades son fáciles de identificar.
- **Navegación:** el dashboard, la gestión de leads y las notificaciones presentan una estructura sencilla.
- **Gestión de leads:** permite consultar fácilmente la información de los compradores y sus simulaciones hipotecarias.
- **Seguimiento de solicitudes:** no presentó dificultades al **actualizar estados o registrar notas de seguimiento**.
- **Información financiera:** los datos de las simulaciones permiten conocer las necesidades del comprador antes de establecer contacto.
- **Actualización de información:** los cambios de estado se reflejan correctamente en la plataforma.
- **Diseño visual:** manifestó conformidad con los colores y la presentación de la interfaz.
- **Errores identificados:** no reportó errores ni dificultades significativas durante la evaluación.
- **Validación de HipoSim:** considera que la plataforma facilita la **gestión de potenciales compradores, el seguimiento de solicitudes y la comunicación entre el asesor inmobiliario y el cliente**.</td>
  </tr>
    </tbody>
</table>

<div style="page-break-after: always;"></div>

<table>
    <thead>
        <tr>
            <th colspan="2">Entrevista #2</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Nombre</td>
            <td>Selene</td>
        </tr>
        <tr>
            <td>Apellido</td>
            <td>Carhuayo</td>
        </tr>
        <tr>
            <td>Edad</td>
            <td>28</td>
        </tr>
        <tr>
            <td>Evidencia</td>
            <td>
                <div align="center">
                    <img src="../assets/10-chapter-6/entrevistas-av2/seg2-selene-carhuayo.png" width="350">
                </div>
            </td>
        </tr>
        <tr>
            <td>Link</td>
            <td>
                <a href="<https://drive.google.com/file/d/1cDnaxrUroIwLSk7pDJxnPiv8eSgKwPRx/view?usp=sharing>">
                    Entrevista Selene
                </a>
            </td>
        </tr>
        <tr>
            <td>Duración de la entrevista</td>
            <td>08:08 min</td>
        </tr>
        <tr>
            <td>Resumen</td>
            <td>

La entrevista con Selene, de 28 años, asesora inmobiliaria de RE/MAX, permitió evaluar la usabilidad y funcionalidad de la plataforma web **HipoSim** desde la perspectiva de una profesional del sector inmobiliario. La entrevistada destacó que la plataforma es **intuitiva, fácil de utilizar y presenta información detallada y organizada**. Asimismo, identificó fácilmente las funcionalidades del dashboard, la gestión de leads y las notificaciones, resaltando la facilidad para consultar el historial de cada comprador y conocer el estado de sus solicitudes.

Respecto al seguimiento comercial, consideró que los **estados disponibles se ajustan al proceso real de atención de clientes**, destacando la importancia de poder retomar el contacto con compradores previamente descartados. Además, señaló que la información de las simulaciones hipotecarias es **clara y suficientemente detallada**, especialmente en aspectos como el valor de la vivienda, las cuotas, los porcentajes y los bonos, facilitando su comprensión para compradores con conocimientos financieros básicos. También valoró las actualizaciones de estado y las notificaciones, debido a que permiten organizar el seguimiento de varios clientes simultáneamente.

La entrevistada considera que **HipoSim sería una herramienta útil para simplificar la gestión comercial y mejorar la atención de los compradores**. Comparó favorablemente su facilidad de uso con otros portales inmobiliarios que utiliza en RE/MAX, los cuales presentan mayores dificultades tanto para asesores como para clientes. Durante la evaluación no identificó errores específicos, aunque mostró interés en el acceso desde dispositivos móviles y en el funcionamiento de las notificaciones. Finalmente, destacó la importancia de mantener un **dashboard sencillo e intuitivo que facilite la atención y reduzca las dificultades de uso**.

#### Hallazgos importantes

- **Usabilidad:** la plataforma es intuitiva, sencilla y fácil de comprender desde el primer ingreso.
- **Navegación:** identificó fácilmente el dashboard, la gestión de leads y las notificaciones.
- **Gestión de leads:** la información y el historial de cada comprador se presentan de manera detallada y organizada.
- **Seguimiento comercial:** los estados disponibles se ajustan al proceso de atención utilizado por los asesores inmobiliarios.
- **Reactivación de solicitudes:** destacó la importancia de **retomar el seguimiento de clientes previamente descartados**.
- **Información financiera:** las simulaciones presentan información clara sobre el valor de la vivienda, las cuotas, los porcentajes y los bonos.
- **Actualizaciones y notificaciones:** considera que son útiles para gestionar y realizar el seguimiento de varios compradores simultáneamente.
- **Accesibilidad:** mostró interés en el acceso desde dispositivos móviles y en las notificaciones asociadas.
- **Ventaja competitiva:** considera que HipoSim es **más sencillo de utilizar que otros portales inmobiliarios con los que trabaja actualmente**.
- **Errores identificados:** no reportó errores ni inconsistencias específicas durante la evaluación.
- **Validación de HipoSim:** considera que la plataforma facilita la **gestión comercial, el seguimiento de potenciales compradores y la comprensión de las simulaciones hipotecarias**, beneficiando tanto a los asesores como a los clientes.
  </td>
  </tr>
    </tbody>
</table>

**Validación complementaria de los productos**

Durante las entrevistas, ambos asesores interactuaron con la plataforma de gestión inmobiliaria de HipoSim, ejecutada en un entorno local. Se evaluaron el dashboard, la consulta de leads, los cambios de estado y el envío de informes. También se presentó la aplicación móvil dirigida a los compradores de primera vivienda, mostrando el proceso de simulación hipotecaria y la información financiera disponible. Ambos asesores manifestaron una valoración favorable de esta aplicación. Esta demostración complementó la validación de la plataforma inmobiliaria y permitió conocer su percepción sobre la solución integral de HipoSim.


<div style="page-break-after: always;"></div>

### **6.3.3. Evaluaciones según heurísticas**

La evaluación heurística de HipoSim tiene como finalidad identificar problemas de usabilidad que puedan afectar la experiencia de los compradores de primera vivienda y los asesores inmobiliarios.

Para esta evaluación se consideran los principios de usabilidad de Jakob Nielsen, con el propósito de identificar oportunidades de mejora en la navegación, presentación de información, consistencia visual y prevención de errores.

**Aplicación para evaluar:** HipoSim.

**Tareas por evaluar:**

- Realizar una simulación hipotecaria.
- Interpretar los indicadores financieros.
- Consultar el cronograma de pagos.
- Guardar diferentes escenarios hipotecarios.
- Comparar dos o tres escenarios guardados.
- Identificar las alternativas con menor cuota mensual y menor costo total.
- Descargar el reporte de una simulación.
- Consultar y gestionar las solicitudes de compradores interesados desde la plataforma web.


**Escala de severidad**

Para clasificar los problemas identificados durante la evaluación heurística se utiliza una escala de cuatro niveles. La severidad se determina considerando el impacto del problema en las tareas del usuario, su persistencia y la posibilidad de que genere errores de interpretación o impida completar una operación.

| Nivel | Clasificación | Descripción |
|---|---|---|
| 1 | Cosmético | Problema visual que no impide completar la tarea y cuya corrección tiene baja urgencia. |
| 2 | Menor | Dificultad de usabilidad que afecta la claridad o comodidad de la interacción, pero permite completar la tarea. |
| 3 | Mayor | Problema que puede ocasionar errores de interpretación, afectar decisiones del usuario o dificultar considerablemente una tarea. |
| 4 | Crítico | Problema que impide completar una tarea esencial o genera un riesgo grave para el uso correcto de la plataforma. |

La clasificación corresponde a una valoración heurística preliminar. Los resultados de las sesiones de validación podrán utilizarse posteriormente para revisar las prioridades de corrección.



**Tabla de resumen**

La siguiente tabla presenta los problemas identificados durante la revisión de la aplicación móvil HipoSim. La severidad se asignó considerando el impacto potencial de cada problema sobre la comprensión financiera, la consistencia visual y la ejecución de las tareas del comprador.

| #Orden | Problema | Severidad (1–4) | Heurística evaluada | Estado |
|---|---|---|---|---|
| #1 | Redondeo de los importes monetarios en la comparación de escenarios. | 3 (Mayor) | Consistencia y estándares | Corregido |
| #2 | Resaltado de un único escenario cuando existen valores mínimos empatados. | 3 (Mayor) | Consistencia y estándares | Corregido |
| #3 | Distribución de importes extensos en varias líneas al comparar tres escenarios. | 2 (Menor) | Diseño estético y minimalista | Pendiente |
| #4 | Diferencia de precisión monetaria entre la lista de escenarios y la pantalla de comparación. | 2 (Menor) | Consistencia y estándares | Pendiente |

**Justificación de las severidades**

- **Problema #1, severidad 3:** el redondeo podía ocultar diferencias pequeñas entre escenarios, afectando la interpretación de importes financieros.
- **Problema #2, severidad 3:** el resaltado de una sola alternativa podía inducir al comprador a identificar incorrectamente el escenario con menor valor.
- **Problema #3, severidad 2:** la distribución de importes en varias líneas dificulta la lectura, pero no se ha acreditado que impida completar la comparación.
- **Problema #4, severidad 2:** la diferencia de formato entre pantallas afecta la consistencia y puede generar dudas; su impacto efectivo deberá contrastarse durante las pruebas con usuarios.

Los niveles reflejan la valoración inicial del equipo y no constituyen resultados cuantitativos de las entrevistas.

<div style="page-break-after: always;"></div>

**Heurísticas y recomendaciones**

**Problema #1: Redondeo de los importes monetarios en la comparación de escenarios.**

- **Heurística evaluada:** Consistencia y estándares.
- **Descripción del problema:** Los importes correspondientes a las cuotas mensuales, costos totales y diferencias monetarias se presentaban redondeados, dificultando la identificación de diferencias pequeñas entre escenarios hipotecarios.
- **Recomendación:** Presentar los importes monetarios con dos decimales para facilitar una comparación precisa.
- **Solución implementada:** Se modificó el formato monetario de la pantalla de comparación para conservar los céntimos en las cuotas mensuales, costos totales y diferencias.
- **Estado:** Corregido y validado mediante pruebas unitarias y de interfaz.

**Evidencia:**


<div align="center">
    <img src="../assets/10-chapter-6/heuristic-evaluation/Heuristica1.png" width="350">
</div>

<div style="page-break-after: always;"></div>

**Problema #2: Resaltado de un único escenario cuando existen valores mínimos empatados.**

- **Heurística evaluada:** Consistencia y estándares.
- **Descripción del problema:** Cuando dos escenarios presentaban el mismo valor mínimo, la interfaz resaltaba únicamente uno de ellos. Esto podía generar una interpretación incorrecta sobre cuál era la alternativa más conveniente.
- **Recomendación:** Resaltar todos los escenarios que compartan el menor valor de un indicador. Cuando todos los escenarios presenten el mismo valor, evitar destacar alguno de ellos.
- **Solución implementada:** Se actualizó la lógica de comparación para reconocer los valores mínimos empatados y conservar una presentación neutral cuando todos los valores sean iguales.
- **Estado:** Corregido y validado mediante pruebas unitarias y de interfaz.

**Evidencia:**


<div align="center">
    <img src="../assets/10-chapter-6/heuristic-evaluation/Heuristica2.png" width="350">
</div>


<div style="page-break-after: always;"></div>

**Problema #3: Distribución de importes extensos en varias líneas.**

- **Heurística evaluada:** Diseño estético y minimalista.
- **Descripción del problema:** Al comparar tres escenarios hipotecarios, algunos importes monetarios ocupan varias líneas debido al espacio disponible en las columnas de la pantalla.
- **Recomendación:** Mejorar la distribución de las columnas y adaptar el tamaño de los textos para mantener la legibilidad de los resultados.
- **Estado:** Pendiente de mejora.

**Evidencia:**


<div align="center">
    <img src="../assets/10-chapter-6/heuristic-evaluation/Heuristica2.png" width="350">
</div>

<div style="page-break-after: always;"></div>

**Problema #4: Diferencia de precisión monetaria entre pantallas.**

- **Heurística evaluada:** Consistencia y estándares.
- **Descripción del problema:** La lista de escenarios guardados presenta importes monetarios redondeados, mientras que la pantalla de comparación presenta los valores con dos decimales.
- **Recomendación:** Unificar el formato monetario utilizado en ambas pantallas para mantener la consistencia de la información financiera.
- **Estado:** Pendiente de mejora.

**Evidencia:**

<div align="center">
    <img src="../assets/10-chapter-6/heuristic-evaluation/Heuristica4.png" width="350">
</div>

<div align="center">
    <img src="../assets/10-chapter-6/heuristic-evaluation/Heuristica2.png" width="350">
</div>


<div style="page-break-after: always;"></div>

## **6.4. Auditoría de Experiencias de Usuario**

En esta sección se registra la auditoría cruzada de experiencias de usuario entre equipos del curso. AuraCode audita el producto de otro equipo (auditoría realizada) con el formato de evaluación de User Experience según heurísticas del Anexo D del enunciado, que cubre usabilidad, diseño inclusivo y arquitectura de información, y la escala de severidad de 1 a 4.

### **6.4.1. Auditoría realizada**

#### **6.4.1.1. Información del grupo auditado**

| Campo | Detalle |
|---|---|
| Nombre del equipo (startup) | IoTech |
| Nombre del producto | QualiTrack |
| NRC | 9104 |
| Integrantes | Calvo Yalan, Renato Guillermo; Becerra Ttito, Felix Orlando; Quiroz Caceres, Adrian; Huapaya Galindo, Dyron; Ruiz Madrid, Billy Jake |
| Productos auditados | Landing Page y Frontend Web Application (pantallas públicas y con sesión iniciada como Quality manager) |
| URL de los productos | Landing Page: https://experimentos-1asi0732-2620-9104.github.io/Qualitrack-LandingPage/ <br> Web Application: https://qualitrack-iotech.web.app |

#### **6.4.1.2. Cronograma de auditoría realizada**

| Actividad | Fecha | Hora | Modalidad | Responsable de AuraCode |
|---|---|---|---|---|
| Definición de alcance y tareas a evaluar | 2026-12-02 | 10:59 | Sin reunión: alcance definido a partir de las URL del informe del Avance 2 de IoTech | Bautista Rivera, Jose Diego |
| Sesión de evaluación: Landing Page y pantallas públicas | 2026-12-02 | 11:04 a 11:11 | Remota, sobre los productos publicados | Bautista Rivera, Jose Diego |
| Sesión de evaluación: aplicación web con sesión iniciada | 2026-12-02 | 11:34 a 11:39 | Remota, con la cuenta de prueba de rol Quality manager facilitada por Huapaya Galindo, Dyron | Bautista Rivera, Jose Diego |
| Consolidación y envío del informe | 2026-12-02 | Según la hora del correo | Correo electrónico a IoTech | Bautista Rivera, Jose Diego |

#### **6.4.1.3. Contenido de auditoría realizada**

**UX Heuristics & Principles Evaluation** (Usability, Inclusive Design e Information Architecture)

| Campo | Detalle |
|---|---|
| Carrera | Ingeniería de Software |
| Curso | Diseño de Experimentos de Ingeniería de Software |
| NRC | 9104 |
| Profesor | Noriega Melendez, Julio Manuel |
| Auditor | AuraCode (Bautista Rivera, Jose Diego) |
| Cliente(s) | IoTech: Huapaya Galindo, Dyron |
| Site o app a evaluar | QualiTrack: Landing Page y Frontend Web Application |

**Tareas a evaluar.** El alcance de esta evaluación incluye la revisión de la usabilidad de las siguientes tareas:

1. Conocer la propuesta de valor y las características en el Landing Page, en escritorio y en celular.
2. Navegar entre secciones del Landing Page desde el menú, en escritorio y en celular.
3. Comparar los planes mensual y anual.
4. Pasar del Landing Page a la aplicación web con los botones "Comenzar", "Empieza ahora" y "Obtener Plan".
5. Cambiar el idioma (ES/EN) en el Landing Page y en la aplicación web.
6. Iniciar sesión (validación de campos vacíos) y abrir la recuperación de contraseña.
7. Crear una cuenta de QA Manager / Supervisor (validación de campos vacíos).
8. Revisar el estado del laboratorio en el dashboard, en inglés y en español.
9. Revisar las alertas activas, abrir el detalle de una alerta y consultar los perfiles ambientales que definen sus límites.
10. Consultar los lotes de producción y el detalle de un lote.
11. Consultar el inventario de materias primas y el personal del laboratorio.
12. Revisar las notificaciones, el generador de reportes y el registro de auditoría.

No están incluidas en esta versión de la evaluación las siguientes tareas:

1. Acciones que modifican datos del laboratorio: atender o resolver alertas, liberar o rechazar lotes, registrar equipos, materiales o personal, cambiar umbrales y generar reportes.
2. La aplicación móvil, que IoTech distribuye por Firebase App Distribution solo a su grupo de testers.
3. El envío real de formularios públicos: no se creó ninguna cuenta ni se solicitó ningún código de recuperación.

**Tabla resumen**

| # | Problema | Severidad | Heurística o principio violado |
|---|---|---|---|
| 1 | En el celular, el menú hamburguesa del Landing Page no se abre. | 3 | Usability: Libertad y control del usuario |
| 2 | El botón del menú en celular no se puede usar con teclado ni tiene nombre accesible. | 3 | Inclusive Design: Proporciona experiencias comparables |
| 3 | Los botones del Landing Page llevan a una versión antigua de la aplicación web. | 3 | Usability: Consistencia y estándares |
| 4 | El enlace "Cómo Funciona" del pie de página no lleva a ningún contenido. | 2 | Information Architecture: Is it usable? |
| 5 | Los textos alternativos de las imágenes describen escenas distintas y están en inglés. | 2 | Inclusive Design: Proporciona experiencias comparables |
| 6 | Jerarquía de encabezados irregular (tres `h1`) y sin región `main`. | 2 | Inclusive Design: Prioriza el contenido |
| 7 | El registro no muestra los requisitos de la contraseña ni pide aceptar Términos y Privacidad. | 2 | Usability: Prevención de errores |
| 8 | El ahorro anual anunciado (15 %) no coincide con los precios mostrados. | 1 | Usability: Consistencia y estándares |
| 9 | El teléfono de contacto parece un número de ejemplo y no se puede marcar desde el enlace. | 1 | Information Architecture: Is it findable? |
| 10 | El pie de página muestra "ClosedSource" como titular, no IoTech ni QualiTrack. | 1 | Usability: Consistencia y estándares |
| 11 | El registro de auditoría no muestra ningún registro, aunque hay acciones registradas en las alertas. | 3 | Usability: Visibilidad del estado del sistema |
| 12 | Las variables de las alertas aparecen como códigos internos sin traducir (HUMIDITY, AIR_QUALITY). | 2 | Usability: Relación entre el sistema y el mundo real |
| 13 | Las alertas muestran solo el límite crítico, así que una desviación de advertencia parece estar dentro del límite. | 2 | Usability: Visibilidad del estado del sistema |
| 14 | Hay alertas activas duplicadas para el mismo equipo, variable y valor. | 2 | Usability: Consistencia y estándares |
| 15 | Un mismo equipo aparece en ambientes distintos según la alerta o la pantalla. | 2 | Usability: Consistencia y estándares |
| 16 | En pantallas angostas, el panel de notificaciones se sale por la izquierda y corta el texto. | 2 | Inclusive Design: Proporciona experiencias comparables |
| 17 | El panel de notificaciones repite el mismo mensaje varias veces. | 1 | Usability: Diseño estético y minimalista |
| 18 | El gráfico de telemetría usa coma decimal mientras el resto de la interfaz usa punto. | 1 | Usability: Consistencia y estándares |
| 19 | En lotes, el orden "Newest first" convive con un selector "Order: Ascending" deshabilitado. | 1 | Usability: Consistencia y estándares |

<div style="page-break-after: always;"></div>

**Descripción de problemas**

**Problema #1: En el celular, el menú hamburguesa del Landing Page no se abre.**

- **Severidad:** 3.
- **Heurística violada:** Usability: Libertad y control del usuario.
- **Problema:** con un ancho de 375 px, al tocar el ícono de menú no aparece ninguna opción (Inicio, Características, Beneficios, Nosotros, Planes) y el usuario solo puede desplazarse. El script agrega la clase `active` al elemento `nav.navbar`, pero la hoja de estilos solo muestra el menú cuando la tiene el contenedor `.menu-wrapper`, que sigue oculto.
- **Recomendación:** aplicar la clase `active` a `.menu-wrapper`, o ajustar el selector del CSS, y comprobarlo en un celular real.

<div align="center">
    <img src="../assets/10-chapter-6/ux-audit/02-landing-movil-menu-no-abre.jpg" width="260">
</div>

**Problema #2: El botón del menú en celular no se puede usar con teclado ni tiene nombre accesible.**

- **Severidad:** 3.
- **Heurística violada:** Inclusive Design: Proporciona experiencias comparables.
- **Problema:** el ícono de menú es un `div` sin `role`, sin `tabindex` y sin `aria-label`. No recibe el foco del teclado y un lector de pantalla no lo anuncia, así que la navegación en celular queda fuera de alcance para quien no usa el tacto.
- **Recomendación:** usar un `button` con `aria-label` y `aria-expanded`, y actualizar este último al abrir y cerrar el menú.

**Problema #3: Los botones del Landing Page llevan a una versión antigua de la aplicación web.**

- **Severidad:** 3.
- **Heurística violada:** Usability: Consistencia y estándares.
- **Problema:** "Comenzar", "Empieza ahora", "Obtener Plan Estándar" y "Obtener Plan Enterprise" apuntan a https://qualitrack-experimentos-2620.web.app/, publicada por última vez el 19 de septiembre de 2026. El informe de IoTech indica que la aplicación vigente es https://qualitrack-iotech.web.app, publicada el 1 de diciembre de 2026. La versión antigua todavía ofrece crear una cuenta de "Lab Operator", opción que la vigente ya no tiene, por lo que el visitante entra a un producto distinto del que se describe.
- **Recomendación:** apuntar todos los botones a la URL vigente y retirar o redirigir el despliegue antiguo.

<div align="center">
    <img src="../assets/10-chapter-6/ux-audit/04-web-antigua-enlazada-desde-landing.jpg" width="520">
</div>

<div align="center">
    <img src="../assets/10-chapter-6/ux-audit/03-web-actual-inicio.jpg" width="520">
</div>

<div style="page-break-after: always;"></div>

**Problema #4: El enlace "Cómo Funciona" del pie de página no lleva a ningún contenido.**

- **Severidad:** 2.
- **Heurística violada:** Information Architecture: Is it usable?
- **Problema:** el enlace tiene `href="#"`; al pulsarlo, la página vuelve al inicio en lugar de mostrar una explicación del funcionamiento.
- **Recomendación:** crear la sección correspondiente o quitar el enlace.

<div align="center">
    <img src="../assets/10-chapter-6/ux-audit/06-landing-pie.jpg" width="520">
</div>

**Problema #5: Los textos alternativos de las imágenes describen escenas distintas y están en inglés.**

- **Severidad:** 2.
- **Heurística violada:** Inclusive Design: Proporciona experiencias comparables.
- **Problema:** la imagen principal muestra a dos farmacéuticas revisando inventario con una tabla de apuntes, pero su texto alternativo dice "A pharmaceutical scientist in a white lab coat monitors industrial equipment...". En la sección de beneficios, la imagen de una sola farmacéutica de brazos cruzados se describe como "A quality assurance team in a pharmaceutical facility monitors production parameters on multiple screens...". Además, los textos alternativos están en inglés aunque la página esté en español.
- **Recomendación:** describir lo que realmente muestra cada imagen y traducir el texto alternativo junto con el resto del contenido.

<div align="center">
    <img src="../assets/10-chapter-6/ux-audit/01-landing-inicio.jpg" width="520">
</div>

<div align="center">
    <img src="../assets/10-chapter-6/ux-audit/07-landing-beneficios-alt.jpg" width="520">
</div>

<div style="page-break-after: always;"></div>

**Problema #6: Jerarquía de encabezados irregular (tres `h1`) y sin región `main`.**

- **Severidad:** 2.
- **Heurística violada:** Inclusive Design: Prioriza el contenido.
- **Problema:** la página tiene tres `h1` ("El Futuro de la Gestión de Calidad Farmacéutica", "Lo que ofrecemos" y "Nuestro Equipo") y salta niveles de encabezado. Tampoco tiene un elemento `main`, solo `header`, `nav` y `footer`, de modo que quien navega con lector de pantalla no obtiene un esquema claro del contenido.
- **Recomendación:** dejar un único `h1`, ordenar los niveles sin saltos y envolver el contenido principal en `main`.

**Problema #7: El registro no muestra los requisitos de la contraseña ni pide aceptar Términos y Privacidad.**

- **Severidad:** 2.
- **Heurística violada:** Usability: Prevención de errores.
- **Problema:** el formulario "Crear Cuenta" solo indica que los campos son obligatorios después de enviarlo vacío y no informa de antemano qué reglas debe cumplir la contraseña. Tampoco incluye un enlace ni una casilla para aceptar los Términos de Servicio y la Política de Privacidad, aunque el Landing Page sí los publica.
- **Recomendación:** mostrar las reglas de la contraseña bajo el campo desde el inicio y agregar la aceptación de Términos y Privacidad antes de crear la cuenta.

<div align="center">
    <img src="../assets/10-chapter-6/ux-audit/05-web-registro-validacion.jpg" width="520">
</div>

**Problema #8: El ahorro anual anunciado (15 %) no coincide con los precios mostrados.**

- **Severidad:** 1.
- **Heurística violada:** Usability: Consistencia y estándares.
- **Problema:** con la opción "Anual", el Plan Estándar cuesta $1,990 frente a 12 × $199 = $2,388, y el Plan Enterprise $5,990 frente a 12 × $599 = $7,188. En ambos casos el ahorro es de 16.7 %, pero la página indica "Ahorra 15% anualmente".
- **Recomendación:** corregir el porcentaje o los precios para que coincidan.

**Problema #9: El teléfono de contacto parece un número de ejemplo y no se puede marcar desde el enlace.**

- **Severidad:** 1.
- **Heurística violada:** Information Architecture: Is it findable?
- **Problema:** el pie de página muestra "+51 (1) 234-5678", con la forma de un número de relleno, y no es un enlace `tel:`, por lo que en el celular no se puede llamar con un toque.
- **Recomendación:** publicar un número real, o retirarlo, y usar un enlace `tel:`.

**Problema #10: El pie de página muestra "ClosedSource" como titular, no IoTech ni QualiTrack.**

- **Severidad:** 1.
- **Heurística violada:** Usability: Consistencia y estándares.
- **Problema:** el aviso indica "Copyright © 2026 ClosedSource", un nombre que no aparece en el resto del producto, donde la startup es IoTech y el producto QualiTrack.
- **Recomendación:** usar el nombre de la startup en el aviso de derechos.

<div style="page-break-after: always;"></div>

**Problema #11: El registro de auditoría no muestra ningún registro, aunque hay acciones registradas en las alertas.**

- **Severidad:** 3.
- **Heurística violada:** Usability: Visibilidad del estado del sistema.
- **Problema:** en Reports & KPIs, la pestaña "Audit log" muestra "No audit records found for the selected criteria." sin ningún filtro aplicado, y el resultado no cambia al pulsar "Search..." con los filtros vacíos. Sin embargo, el laboratorio sí tiene acciones registradas: por ejemplo, la alerta #7 indica que Andrea Salazar Vega la tomó el 1 de octubre de 2026, y su detalle lista acciones automáticas ejecutadas. El mensaje sugiere un problema de filtros cuando no hay ninguno, y la trazabilidad que promete el Landing Page no se puede consultar.
- **Recomendación:** mostrar por defecto los registros más recientes, y, si la lista está vacía, explicar si se debe a que no hay datos o a un error al cargarlos.

<div align="center">
    <img src="../assets/10-chapter-6/ux-audit/11-web-registro-auditoria-vacio.jpg" width="380">
</div>

**Problema #12: Las variables de las alertas aparecen como códigos internos sin traducir (HUMIDITY, AIR_QUALITY).**

- **Severidad:** 2.
- **Heurística violada:** Usability: Relación entre el sistema y el mundo real.
- **Problema:** en el bloque "Alertas por atender" del dashboard, las variables se muestran como "HUMIDITY", "LUMINOSITY" y "AIR_QUALITY", con mayúsculas y guion bajo, incluso con la interfaz en español. En la página de alertas la misma variable sí aparece como "Humidity" o "Air quality", por lo que el dashboard es inconsistente con el resto del producto.
- **Recomendación:** traducir las variables con el mismo diccionario que usa la página de alertas.

<div align="center">
    <img src="../assets/10-chapter-6/ux-audit/08-web-alertas-codigos-sin-traducir.jpg" width="420">
</div>

**Problema #13: Las alertas muestran solo el límite crítico, así que una desviación de advertencia parece estar dentro del límite.**

- **Severidad:** 2.
- **Heurística violada:** Usability: Visibilidad del estado del sistema.
- **Problema:** la alerta #7 (Temperature · Contenedor PT-B1) muestra "limit 30 °C" y, a la vez, "Last deviation 25.1 °C". En el perfil ambiental del contenedor el rango normal es de 15 a 25 °C y el crítico llega a 30 °C, así que 25.1 °C es una desviación de advertencia; pero como la tarjeta solo muestra el límite crítico, el usuario ve una "desviación" por debajo del límite y no entiende por qué lo es. Ocurre lo mismo en otras alertas, como "Last deviation 601 ppm" con "limit 900 ppm".
- **Recomendación:** mostrar el rango normal y el crítico, e indicar el nivel (advertencia o crítico) de cada desviación.

<div align="center">
    <img src="../assets/10-chapter-6/ux-audit/09-web-detalle-alerta-limite.jpg" width="420">
</div>

<div style="page-break-after: always;"></div>

**Problema #14: Hay alertas activas duplicadas para el mismo equipo, variable y valor.**

- **Severidad:** 2.
- **Heurística violada:** Usability: Consistencia y estándares.
- **Problema:** la lista de alertas activas tiene dos tarjetas "Temperature · Contenedor MP-A1" (alertas #13 y #14), ambas con 27 °C, límite de 25 °C y abiertas "yesterday", y dos tarjetas "Humidity · Refrigerador CF-01" (#16 y #17), ambas con 82 %RH y abiertas hace 21 horas. Cada una tiene su propio botón "Register attention", por lo que dos personas podrían atender el mismo problema por separado.
- **Recomendación:** agrupar las desviaciones de un mismo equipo y variable en una sola alerta abierta.

<div align="center">
    <img src="../assets/10-chapter-6/ux-audit/10-web-alertas-duplicadas.jpg" width="420">
</div>

**Problema #15: Un mismo equipo aparece en ambientes distintos según la alerta o la pantalla.**

- **Severidad:** 2.
- **Heurística violada:** Usability: Consistencia y estándares.
- **Problema:** "Contenedor PT-B1" figura en "ALM-PT-01 · Almacén de producto terminado" en la alerta de temperatura #7, pero en "ALM-MP-01 · Almacén de materias primas" en su alerta de humedad y en la pantalla de perfiles ambientales. Lo mismo ocurre con "Refrigerador CF-01", que aparece en "CAD-FRIO-01 · Cámara de cadena de frío" y en "ALM-MP-01". Si el equipo cambió de ambiente, la interfaz no lo indica, y el usuario no sabe dónde está físicamente.
- **Recomendación:** mostrar la ubicación vigente del equipo y, si fue trasladado, indicar en la alerta el ambiente en que se encontraba cuando se abrió.

**Problema #16: En pantallas angostas, el panel de notificaciones se sale por la izquierda y corta el texto.**

- **Severidad:** 2.
- **Heurística violada:** Inclusive Design: Proporciona experiencias comparables.
- **Problema:** con un ancho de ventana de 603 px, el panel que se abre desde la campana mide 380 px y empieza 95 px fuera de la pantalla, así que el título "Notifications" y el inicio de cada mensaje quedan cortados.
- **Recomendación:** limitar el ancho del panel al de la ventana o mostrarlo a pantalla completa en dispositivos angostos.

<div align="center">
    <img src="../assets/10-chapter-6/ux-audit/12-web-notificaciones-cortadas.jpg" width="380">
</div>

<div style="page-break-after: always;"></div>

**Problema #17: El panel de notificaciones repite el mismo mensaje varias veces.**

- **Severidad:** 1.
- **Heurística violada:** Usability: Diseño estético y minimalista.
- **Problema:** de las 15 notificaciones visibles en el panel, solo 11 son distintas; por ejemplo, "The alert of Temperature in Cámara de cadena de frío deviated again (critical): 21.5 °C." aparece cuatro veces entre las 19 y las 21 horas previas. La repetición oculta las notificaciones nuevas y favorece que se ignoren.
- **Recomendación:** agrupar las desviaciones repetidas de una misma alerta en una sola notificación con un contador.

**Problema #18: El gráfico de telemetría usa coma decimal mientras el resto de la interfaz usa punto.**

- **Severidad:** 1.
- **Heurística violada:** Usability: Consistencia y estándares.
- **Problema:** en el dashboard, el eje del gráfico muestra "26,80" y "26,70", mientras que la lectura y el resumen del mismo bloque muestran "26.7 °C" y "Máx 26.8 °C", en inglés y en español. Además, la escala del eje va de 26.70 a 26.80 °C, por lo que una variación de 0.1 °C se ve como una caída brusca.
- **Recomendación:** usar el mismo formato numérico del idioma elegido en todo el bloque y fijar una escala mínima para que variaciones pequeñas no parezcan abruptas.

<div align="center">
    <img src="../assets/10-chapter-6/ux-audit/13-web-grafico-decimales.jpg" width="420">
</div>

**Problema #19: En lotes, el orden "Newest first" convive con un selector "Order: Ascending" deshabilitado.**

- **Severidad:** 1.
- **Heurística violada:** Usability: Consistencia y estándares.
- **Problema:** en Production Batches, el criterio "Sort by: Newest first" ya define el orden, pero junto a él aparece "Order: Ascending" deshabilitado, lo que sugiere un orden contrario al que se muestra.
- **Recomendación:** ocultar el selector de orden cuando el criterio ya lo incluye, o dejar un solo control.

<div align="center">
    <img src="../assets/10-chapter-6/ux-audit/14-web-lotes-orden.jpg" width="380">
</div>

**Aspectos positivos observados**

- La aplicación web valida los campos vacíos de inicio de sesión y registro con mensajes claros junto a cada campo.
- El cambio de idioma funciona en el Landing Page y en la aplicación web, incluido el atributo `lang` del documento y el título de la pestaña.
- Los botones para mostrar la contraseña tienen nombre accesible ("Mostrar contraseña") y los campos tienen etiqueta y `autocomplete`.
- Las pantallas públicas de la aplicación web se adaptan a 375 px sin desplazamiento horizontal.
- Las tarjetas de alertas muestran el valor, el límite, la variación y el responsable de un vistazo, con color según la severidad.
- El detalle de una alerta guía el siguiente paso con acciones correctivas sugeridas y exige notas de al menos 10 caracteres para resolverla.
- El inventario rotula cada cantidad (stock utilizable, balance físico y stock mínimo) y el generador de reportes describe el contenido de cada tipo de reporte antes de generarlo.


### **6.4.2. Auditoría recibida**

Esta sección documenta la evaluación heurística recibida sobre HipoSim, correspondiente al proceso de auditoría cruzada del curso Diseño de Experimentos de Ingeniería de Software. El informe recibido, actualizado el 30 de noviembre de 2026, examina la Landing Page, la aplicación móvil Android y el portal web de asesores.

Se registran los hallazgos, sus niveles de severidad y las recomendaciones de mejora, diferenciando la evaluación externa de las verificaciones y subsanaciones realizadas por AuraCode.

#### **6.4.2.1. Información del grupo auditor**

| Campo | Detalle |
|---|---|
| Equipo auditado | AuraCode |
| Producto auditado | HipoSim |
| NRC | 9104 |
| Equipo que remitió el documento | TuxSquad, sujeto a confirmación de autoría |
| Documento recibido | Evaluación heurística de UX – HipoSim (AV2) |
| Versión del documento | 30 de noviembre de 2026 |
| Productos evaluados | Landing Page, aplicación Android y portal web inmobiliario |
| Integrantes auditores | Pendiente de confirmación |
| Representantes de AuraCode | Pendiente de registro |

El archivo recibido está identificado como una auditoría de TuxSquad, pero su contenido menciona a AuraCode como auditor. Esta discrepancia de identificación deberá aclararse antes de la entrega definitiva.

#### **6.4.2.2. Cronograma de auditoría recibida**

| Actividad | Fecha | Modalidad | Evidencia |
|---|---|---|---|
| Evaluación inicial del informe AV2 | No especificada | Revisión documental | Hallazgos identificados a partir del informe y sus capturas |
| Verificación complementaria de los productos | Hasta el 30/11/2026 | Evaluación funcional reportada | Sección 5 del documento recibido |
| Actualización del informe de auditoría | 30/11/2026 | Documental | Versión actualizada del informe |
| Recepción por AuraCode | Pendiente de registrar | Transferencia del documento | Archivo de auditoría recibido |
| Revisión y respuesta de AuraCode | En proceso | Análisis documental y técnico | Sección 6.4.2.4 |

Las fechas de las sesiones y los participantes deberán completarse con la evidencia proporcionada por el grupo auditor. No se consideran ejecutadas las actividades que carezcan de registro verificable.

#### **6.4.2.3. Contenido de auditoría recibida**

La evaluación recibida utiliza tres familias de principios: Usability, Inclusive Design e Information Architecture. Los problemas se clasifican mediante una escala de severidad de cuatro niveles, desde problemas superficiales hasta problemas graves que requieren atención antes del lanzamiento.

El documento identifica dieciséis hallazgos, distribuidos entre los productos evaluados.

**Tabla resumen de hallazgos recibidos**

| Código | Problema identificado | Severidad | Producto |
|---|---|---|---|
| H-01 | Uso de la etiqueta TCEA para una tasa referencial que no incorpora todos los costos | 4 | Landing y app |
| H-02 | Descripciones contradictorias sobre seguros incluidos en la cuota | 3 | Landing y app |
| H-03 | Falta de evidencia concluyente del envío real del formulario de contacto | 3 | Landing |
| H-04 | Dificultad de interpretación de TCEA, VAN y TIR | 3 | App |
| H-05 | Accesibilidad insuficientemente acreditada | 3 | Todos |
| H-06 | Falta de claridad sobre funciones y datos de demostración | 3 | Portal |
| H-07 | Ausencia de registro público y recuperación de acceso documentada | 2 | Portal |
| H-08 | Mock-ups con funcionalidades fuera del alcance implementado | 2 | Portal |
| H-09 | Diferencia de precisión monetaria entre pantallas | 2 | App |
| H-10 | Importes extensos distribuidos en varias líneas | 2 | App |
| H-11 | Inconsistencia entre «Historial» y «Mis escenarios» | 2 | App |
| H-12 | Uso del término «cotización» para una simulación referencial | 2 | App |
| H-13 | Instrucciones de comparación con legibilidad limitada | 2 | App |
| H-14 | Superposición del mensaje de guardado sobre enlaces legales | 1 | App |
| H-15 | Etiquetas y botones afectados por fuentes ampliadas | 2 | App |
| H-16 | Reporte PDF incompleto en modo demostración | 3 | App |

**Interpretación de resultados**

La evaluación identifica un problema de severidad crítica, seis problemas mayores, ocho problemas menores y un problema superficial.

El hallazgo H-01 tiene especial relevancia porque afecta la interpretación de información financiera. Los hallazgos H-02 y H-04 también requieren atención debido a su relación con la claridad de los resultados y la comprensión de los indicadores.

Los hallazgos H-09 y H-10 coinciden con problemas de presentación previamente identificados por AuraCode en la sección 6.3.3. Los hallazgos sobre terminología financiera son consistentes con las dificultades de comprensión registradas en las entrevistas de compradores y analizadas en el Capítulo VIII.

El informe recibido contiene evidencias de pantallas Android y verificaciones funcionales realizadas en modo de demostración. Por esta razón, las observaciones deben interpretarse según el entorno y la versión evaluados, sin asumir que los mismos problemas persisten necesariamente en todas las compilaciones posteriores.

#### **6.4.2.4. Resumen de modificaciones para subsanar hallazgos**

A partir de los hallazgos recibidos, AuraCode estableció una matriz de seguimiento. La siguiente tabla resume el estado de cada hallazgo al 5 de diciembre de 2026. El detalle de cada modificación, con su commit, se presenta más abajo en «Avance de las modificaciones».

| Código | Acción de subsanación o verificación | Producto | Estado al 5 de diciembre de 2026 |
|---|---|---|---|
| H-01 | Rotular la tasa como TEA referencial y retirar las promesas de costos que el cálculo no incluye. | Landing y app | Corregido en el Landing (`4de5170`) y en la app (`d2f7861`). La verificación de los cálculos de tasas sigue pendiente. |
| H-02 | Unificar las descripciones de los componentes incluidos en la cuota. | Landing y app | Corregido (`4de5170`): el Landing describe la cuota como «capital e interés, sin seguros», igual que la app. |
| H-03 | Comprobar el envío efectivo del formulario y documentar el resultado. | Landing | Implementado: el formulario envía el mensaje a `POST /api/contact-messages`. Falta adjuntar la captura del envío y de su registro. |
| H-04 | Incorporar explicaciones financieras más claras y mejorar la jerarquía visual. | App | Integrado mediante los PR móviles #35 y #36; comprobación visual en emulador Android API 37 con capturas de Resultados e Indicadores avanzados. |
| H-05 | Registrar pruebas de contraste, accesibilidad y lectores de pantalla. | Todos | Parcial: contraste verificado en la app con prueba automática (`651fd8d`). Faltan Lighthouse en el Landing y el portal, y la prueba con lector de pantalla. |
| H-06 | Precisar el modo de datos usado durante las entrevistas con asesores. | Portal | Pendiente documental |
| H-07 | Documentar solicitud y recuperación de acceso al portal. | Portal | Corregido (`288f8bb`): el inicio de sesión enlaza a «Solicita tu acceso» y explica la recuperación de la contraseña. |
| H-08 | Identificar las funcionalidades conceptuales y diferenciarlas del alcance real. | Portal (diseño) | Pendiente |
| H-09 | Comprobar y unificar la precisión monetaria entre pantallas. | App | Implementado (`dce05ef`). El total a pagar de las tarjetas de Escenarios sigue sin decimales. |
| H-10 | Mejorar la distribución de importes extensos en la comparación. | App | Integrado mediante los PR móviles #35 y #36; comprobación visual de tres escenarios de S/ 800 000 con desplazamiento horizontal. |
| H-11 | Unificar los nombres de las opciones de navegación. | App | Implementado (`d2f7861`) |
| H-12 | Reemplazar «cotización» por «simulación» en el flujo de envío. | App | Implementado (`d2f7861`) |
| H-13 | Mejorar contraste y legibilidad de las instrucciones de comparación. | App | Implementado (`d2f7861`) |
| H-14 | Evitar que los avisos temporales oculten los enlaces legales. | App | Integrado mediante los PR móviles #35 y #36; comprobación visual de aviso «Escenario guardado» y enlaces legales visibles. |
| H-15 | Ajustar botones y etiquetas para fuentes ampliadas. | App | Parcial (`052ae9d`): corregidas las etiquetas de la barra inferior. Los botones largos siguen ocupando tres líneas con la fuente al máximo. |
| H-16 | Diferenciar el PDF de demostración del informe generado por la API y verificar su contenido. | App | Integrado mediante los PR móviles #35 y #36. Se descargó y abrió el PDF demo desde Android; falta comprobar el reporte completo con la API real. |

**Relación con las correcciones existentes**

Las mejoras sobre precisión monetaria y empates documentadas en la sección 6.3.3 constituyen avances previos de la aplicación móvil. No obstante, la corrección del redondeo durante la comparación no demuestra que todos los importes se presenten con el mismo formato en las distintas pantallas.

Asimismo, las entrevistas documentadas en la sección 6.3.2 permiten contextualizar las recomendaciones sobre interpretación de indicadores financieros, aunque sus valoraciones cualitativas no constituyen por sí solas resultados de pruebas técnicas de accesibilidad o exactitud financiera.

**Criterio de cierre**

Un hallazgo se considerará subsanado únicamente cuando se disponga de evidencia de la modificación, verificación del comportamiento esperado y referencia al archivo, prueba, commit o artefacto correspondiente.

Las observaciones que dependan de entornos de demostración deberán comprobarse también contra las versiones conectadas a la API antes de declarar su resolución.

La matriz se actualiza conforme se obtienen evidencias verificables de las subsanaciones.

**Avance de las modificaciones**

Al 3 de diciembre de 2026, AuraCode corrigió en la aplicación móvil los hallazgos H-01, H-05, H-09, H-11, H-12, H-13 y H-15. Estos cambios se integraron en `develop` de `hiposim-app-mobile` mediante los Pull Requests #32, #33 y #34. El 4 de diciembre se incorporaron al código fuente las modificaciones del bloque 3 en `fix/ux-audit-block3-screens`. El 5 de diciembre fueron integradas en `develop` mediante el [PR móvil #35](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-app-mobile/pull/35) y luego en `main` mediante el [PR móvil #36](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-app-mobile/pull/36). Se realizaron comprobaciones visuales manuales en emulador Android API 37, modo demostración; la validación del PDF real contra la API sigue pendiente.

**Correcciones en la aplicación móvil**

| Código | Modificación realizada | Commit | Estado |
|---|---|---|---|
| H-01 | «TCEA» pasa a «TEA referencial» en Resultados, Registro, Escenarios y Comparar, y se ajusta la descripción del término. | `d2f7861` (PR #32) | Rotulado corregido. No cubre la verificación de los cálculos de tasas, que sigue pendiente. |
| H-05 | No se cambió ningún color: el turquesa y el ámbar solo se usan como relleno, nunca como color de texto. Se agrega la prueba automática `ColorContrastTest`, que exige 4.5:1 (WCAG AA) en cada par de texto y fondo del tema. | `651fd8d` (PR #34) | Parcial. Contraste verificado con prueba automática; falta la prueba con lector de pantalla. |
| H-09 | La cuota mensual se muestra con 2 decimales en Resultados, Registro y Escenarios («S/ 2,067» pasa a «S/ 2,066.94»). La cuota inicial se muestra con 1 decimal («15%» pasa a «15.0%»). | `dce05ef` (PR #33) | Implementada. En las tarjetas de Escenarios, «Total a pagar» sigue sin decimales. |
| H-11 | La pestaña «Historial» pasa a «Escenarios», coherente con el título «Mis escenarios». | `d2f7861` (PR #32) | Implementada |
| H-12 | «Enviar cotización a inmobiliarias» pasa a «Compartir mi simulación con una inmobiliaria». En Registro, «Tu cotización está lista» pasa a «Tu simulación está lista». | `d2f7861` (PR #32) | Implementada |
| H-13 | El texto «Elige 2 o 3 escenarios para compararlos» pasa a tamaño de cuerpo y color de texto principal. | `d2f7861` (PR #32) | Implementada |
| H-15 | La pestaña «Inmobiliarias» pasa a «Agencias». Las etiquetas de la barra inferior se limitan a una línea con puntos suspensivos y ya no se parten a mitad de palabra con la fuente al máximo («Inmobili / arias» pasa a «Agenc...»). | `052ae9d` (PR #33) | Implementada para las etiquetas. Los botones largos siguen ocupando tres líneas con la fuente al máximo. |
| H-04 | Se priorizan la cuota mensual y el total a pagar en `ResultsScreen.kt`. VAN y TIR se agrupan en «Indicadores avanzados»; la explicación del VAN utiliza `bodyMedium` y color de texto principal. Se mantienen las cifras y los cálculos existentes. | `15f1afc` y `803f655` (PR #35 y #36) | Integrado y comprobado visualmente en emulador; capturas de resultados e indicadores avanzados. |
| H-10 | `CompareScenariosScreen.kt` establece un ancho mínimo de columna ajustado a la escala de fuente y permite el desplazamiento horizontal de toda la tabla. Las diferencias monetarias se muestran en una línea y se añade una instrucción de desplazamiento en ambos idiomas. | `15f1afc` y `803f655` (PR #35 y #36) | Integrado; comprobado visualmente con tres escenarios de S/ 800 000 y desplazamiento horizontal. |
| H-14 | `ResultsScreen.kt` ubica el `SnackbarHost` debajo de la barra superior, dentro del flujo de diseño y fuera de la superposición de `Scaffold`, para no cubrir el pie legal. | `15f1afc` y `803f655` (PR #35 y #36) | Integrado; comprobación visual de aviso de guardado y enlaces legales visibles. |
| H-16 | `FakeReportService.kt` incorpora una advertencia bilingüe de demostración; se conserva la generación del PDF real mediante la API. Se agrega una prueba unitaria del texto y la codificación. | `15f1afc` y `803f655` (PR #35 y #36) | PDF demo comprobado mediante prueba aislada y desde la aplicación en emulador; falta probar el informe real conectado a la API. |

**Correcciones en el Landing Page y en el portal web**

| Código | Modificación realizada | Commit | Estado |
|---|---|---|---|
| H-01 | El simulador del Landing rotula la tasa como «TEA referencial» (antes «TCEA estimada») y la nota al pie aclara que no incluye seguros ni comisiones. Se retiran del título, la descripción, la sección de funcionamiento, las preguntas frecuentes y el aviso legal las referencias a «TCEA real», seguros y gastos notariales calculados, y tasas promedio de la SBS. Textos en español e inglés. | [`4de5170`](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-LandingPage/commit/4de5170) ([PR #3](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-LandingPage/pull/3)) | Implementada y publicada en GitHub Pages |
| H-02 | La cuota del Landing se describe como «capital e interés, sin seguros» (antes «incluye desgravamen»), igual que la app. | [`4de5170`](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-LandingPage/commit/4de5170) ([PR #3](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-LandingPage/pull/3)) | Implementada y publicada en GitHub Pages |
| H-07 | El inicio de sesión del portal enlaza a «Solicita tu acceso» (formulario de contacto del Landing) y explica que el equipo de HipoSim restablece la contraseña a pedido. Se agrega una prueba de la vista. | [`288f8bb`](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-webApp/commit/288f8bb) ([PR #5](https://github.com/auracode-exp-design-1asi0732-2620-9104/hiposim-webApp/pull/5)) | Implementada en `master`; falta la captura del portal publicado |

**Evidencia antes y después**

Las capturas de los bloques previos provienen de un celular físico (versión anterior) y de un emulador (Pixel 9 Pro, API 37, versión de `develop` posterior a los tres Pull Requests en modo de demostración). Para el bloque 3 se conservan las referencias visuales previas y se incorporan capturas tomadas en emulador Android API 37, en modo demostración. Estas imágenes acreditan los comportamientos visibles observados, no pruebas de integración con la API real.

| Pantalla (hallazgos) | Antes | Después |
|---|---|---|
| Resultados (H-01, H-09, H-11, H-12) | <img src="../assets/10-chapter-6/ux-audit-fixes/resultados-antes.jpg" width="170"> | <img src="../assets/10-chapter-6/ux-audit-fixes/resultados-despues-formatos.png" width="170"> |
| Registro (H-01, H-12) | <img src="../assets/10-chapter-6/ux-audit-fixes/H-01-H-12-registro-antes.jpg" width="170"> | <img src="../assets/10-chapter-6/ux-audit-fixes/H-01-H-12-registro-despues.png" width="170"> |
| Escenarios (H-01, H-09, H-13) | <img src="../assets/10-chapter-6/ux-audit-fixes/H-13-escenarios-antes.jpg" width="170"> | <img src="../assets/10-chapter-6/ux-audit-fixes/H-13-escenarios-despues.png" width="170"> |
| Comparar (H-01) | <img src="../assets/10-chapter-6/ux-audit-fixes/H-01-comparar-antes.jpg" width="170"> | <img src="../assets/10-chapter-6/ux-audit-fixes/H-01-comparar-despues.png" width="170"> |
| Resultados con la fuente del sistema al máximo (H-15) | <img src="../assets/10-chapter-6/ux-audit-fixes/H-15-barra-fuente-max-antes.jpg" width="170"> | <img src="../assets/10-chapter-6/ux-audit-fixes/H-15-barra-fuente-max-despues.png" width="170"> |
| Barra de composición con la fuente al máximo (H-05) | No aplica | <img src="../assets/10-chapter-6/ux-audit-fixes/H-05-composicion-fuente-max-despues.png" width="170"> |
| Resultados (H-04) | <img src="../assets/10-chapter-6/ux-audit-fixes/resultados-despues-formatos.png" width="170"> (versión previa) | <img src="../assets/10-chapter-6/ux-audit-fixes/H-04-resultados-superior-despues.png" width="170"> <img src="../assets/10-chapter-6/ux-audit-fixes/H-04-indicadores-avanzados-despues.png" width="170"> |
| Comparar (H-10) | <img src="../assets/10-chapter-6/ux-audit-fixes/H-01-comparar-despues.png" width="170"> (referencia de diseño previo) | <img src="../assets/10-chapter-6/ux-audit-fixes/H-10-comparacion-inicio-despues.png" width="170"> <img src="../assets/10-chapter-6/ux-audit-fixes/H-10-comparacion-scroll-despues.png" width="170"> |
| Resultados y enlaces legales (H-14) | No se dispone de una captura reproducible del aviso superpuesto anterior. | <img src="../assets/10-chapter-6/ux-audit-fixes/H-14-snackbar-enlaces-legales-despues.png" width="170"> |
| Reporte PDF (H-16) | No se dispone de captura anterior desde el APK. | <img src="../assets/10-chapter-6/ux-audit-fixes/H-16-pdf-demo-desde-android.png" width="170"> (modo demo; falta reporte de API) |

**Verificación visual manual del bloque 3**

El 5 de diciembre de 2026 se recorrieron las pantallas de la aplicación en un emulador Android API 37, utilizando el modo demostración. En H-04 se observó que la cuota mensual y el total a pagar tienen prioridad visual y que VAN y TIR aparecen en «Indicadores avanzados», con explicación del VAN desde el lado del prestamista. En H-10 se seleccionaron tres escenarios de vivienda de S/ 800 000, variando cuota inicial y plazo; se comprobó que la tabla permite desplazamiento horizontal y que los importes de comparación conservan dos decimales. En H-14 el aviso «Escenario guardado» quedó visible mientras los enlaces «Términos y Condiciones» y «Política de Privacidad» permanecieron descubiertos. En H-16 se descargó y abrió desde Android un PDF de demostración con una advertencia explícita en español e inglés.

Estas comprobaciones acreditan comportamiento visual y apertura del archivo demo en el entorno probado. No acreditan que se hayan ejecutado pruebas instrumentadas, ni verifican la descarga del reporte financiero generado por la API real. Las referencias a imágenes corresponden a archivos que deben existir en `assets/10-chapter-6/ux-audit-fixes/` antes de incorporar el informe.

**Comprobación aislada del PDF de demostración (H-16)**

Se ejecutó de forma independiente la función Kotlin `demoPdf` con un identificador sintético. El archivo PDF resultante se abrió correctamente con un lector de PDF y se verificó la extracción de ambos avisos, incluido el texto con tildes en español. La siguiente imagen es un recorte del render de ese archivo de prueba local, no una captura del APK ni evidencia de la API real.

<p align="center"><img src="../assets/10-chapter-6/ux-audit-fixes/H-16-demo-prueba-local.png" width="480" alt="Render del PDF generado en prueba local aislada de Kotlin"></p>

Para el bloque 3 se modificaron las pruebas de interfaz de Resultados y Comparar y se añadió una prueba unitaria del PDF. El 5 de diciembre, la verificación local detectó un error de compilación en `CompareScenariosScreen.kt` (lectura de `maxWidth` fuera de su ámbito), corregido en el commit `803f655`. Después de esa corrección, `ktlintCheck`, `lintDebug`, `testDebugUnitTest` y la compilación de las pruebas de interfaz se ejecutaron sin errores. Los PR #35 y #36 ya están integrados. Las capturas manuales documentan los cambios visibles H-04, H-10 y H-14, así como la descarga del PDF demo H-16. Sigue pendiente acreditar la ejecución de pruebas instrumentadas de interfaz en emulador y comprobar la descarga del reporte completo desde una aplicación conectada a la API real. No se presentan estas capturas como una validación con usuarios ni como prueba de exactitud financiera.
