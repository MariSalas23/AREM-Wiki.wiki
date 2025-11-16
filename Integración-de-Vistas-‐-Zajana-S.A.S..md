# Zajana S.A.S.

El producto principal de la empresa es Macia, una solución que integra y consolida información proveniente de múltiples fuentes para generar scores analíticos que permiten evaluar empleo, desempleo, capacidad de pago, mantenimiento, cobranza, nómina, pagos de seguridad social, facturas y otros aspectos financieros relevantes. Estos scores facilitan determinar la factibilidad de que una persona cumpla con sus obligaciones crediticias y pague de manera oportuna. Por ello, los clientes objetivo son bancos, FinTech, empresas de cobranzas, constructoras, universidades y asociaciones.


***


# Vista de Negocio

## Objetivo

Mostrar cómo opera la organización y qué procesos soportan los objetivos estratégicos.

## Descripción

La vista de negocio presenta una mirada estratégica y operativa del funcionamiento de Zajana S.A.S., enfocándose en los procesos que habilitan la propuesta de valor del producto Macia. Esta capa permite identificar cómo se articulan las áreas de la organización para transformar necesidades del mercado en soluciones concretas, garantizando el cumplimiento de objetivos como la integración de información financiera, la confiabilidad de los scores analíticos y la eficiencia en el desarrollo de soluciones tecnológicas.

Para modelar estos procesos, se utiliza BPMN (Business Process Model and Notation), un lenguaje visual estandarizado que facilita la representación clara de las actividades, decisiones y roles involucrados en los procesos clave. BPMN permite capturar tanto el flujo de trabajo operativo como las responsabilidades asociadas, lo que resulta fundamental para identificar cuellos de botella, oportunidades de mejora y alineación entre negocio y tecnología.

## Diagramas

### BPMN de Procesos Clave

**Oportunidades de negocio y definición de producto**

En el primer diagrama se describe los actores clave que intervienen en la identificación de oportunidades y la definición inicial del producto. Se detallan los roles relacionados con la comunicación de necesidades, la priorización de funcionalidades y la aprobación estratégica, destacando el papel articulador entre las áreas de producto y el comité directivo.

**Diseño y desarrollo de la solución**

En el segundo diagrama se consolida los actores responsables de la fase de diseño y desarrollo. La tabla evidencia cómo las áreas de producto y tecnología interactúan en actividades de ajuste de requerimientos, implementación, aseguramiento de calidad y verificación arquitectónica, reflejando un esquema de colaboración orientado a la alineación técnica y de negocio.

**Fuentes de información y autorización**

En el tercer diagrama se documentan los actores vinculados a la validación y supervisión de fuentes de información. La tabla muestra cómo el área administrativa-financiera y el equipo de producto aseguran el cumplimiento normativo y la pertinencia de los datos, garantizando que la información externa utilizada responda a las necesidades del negocio.

![Procesos Clave](https://github.com/MariSalas23/AREM-Wiki/blob/main/procesos-clave.drawio.png?raw=true)

### BPMN de Migración

El proceso actual de migración de datos a Snowflake presentó una dependencia crítica en un único perfil senior, cuya salida inesperada ocasionó retrasos significativos en la ejecución del proyecto. Esta situación evidenció una debilidad estructural en la gestión del conocimiento y la continuidad operativa. Como respuesta, se rediseñó el proceso incluyendo la asignación y capacitación de un suplente técnico, garantizando la disponibilidad de talento capacitado ante contingencias. Esta mejora fue incorporada en el modelo BPMN mediante un subproceso específico y una condición que activa la intervención del suplente en caso de ausencia del responsable principal. Con esta transformación, se espera una mayor agilidad en la ejecución, seguridad operativa al reducir la dependencia de individuos clave, y una mejor alineación con las buenas prácticas de arquitectura empresarial.

![Mejora](https://github.com/MariSalas23/AREM-Wiki/blob/main/mejora-BPMN.drawio.png?raw=true)


***


# Vista de Información

## Objetivo

Describir qué datos son usados y cómo fluyen entre procesos y sistemas.

## Descripción

La capa de información describe los datos esenciales que sustentan la operación y el análisis de riesgos de Zajana S.A.S.. Esta vista permite comprender cómo la organización recolecta, organiza y utiliza la información para entregar valor a sus clientes mediante el producto Macia. Al integrar múltiples fuentes de datos, tanto estructuradas como no tradicionales, se garantiza una evaluación más precisa de individuos y empresas, facilitando decisiones crediticias informadas y segmentadas.

Para representar esta estructura de datos, se utilizó un modelo Entidad-Relación (ERD) que identifica las entidades más relevantes (como clientes, productos, transacciones y empleadores), sus atributos clave y las relaciones entre ellas. Este modelo permite visualizar cómo fluye la información entre procesos y sistemas, qué datos son críticos para el cálculo de los diferentes scores analíticos y cómo se puede mejorar la integración, consistencia y trazabilidad de los datos en el ecosistema de Zajana.

## Diagrama

### Entidad - Relación (ERD)

Las principales entidades de datos que gestionan la operación son:

* **Clientes:**
   * **Datos de identificación:** Nombres, apellidos, número de documento, fecha de nacimiento.
   * **Datos de contacto:** Dirección, teléfono, correo electrónico.
   * **Perfil sociodemográfico:** Edad, género, estado civil, nivel educativo.
   * **Información laboral:** Ocupación, empleador, tipo de contrato, ingresos reportados.
   * **Historial crediticio:** Solicitudes previas, créditos aprobados, comportamiento de pago.

* **Productos de Crédito:**
   * Condiciones financieras.
   * Tasas de interés.
   * Plazos.
   * Características de cada producto.

* **Transacciones:**
   * Solicitudes ingresadas y su estado.
   * Desembolsos efectuados.
   * Pagos recibidos.
   * Movimientos de cartera (cuotas pendientes, intereses, refinanciaciones).

* **Cartera:**
   * Créditos activos con su saldo.
   * Antigüedad de la deuda.
   * Niveles de mora.

* **Empleadores y Personas Jurídicas:**
   * Identificación de la empresa (NIT, razón social).
   * Número de empleados registrados para aportes.
   * Ventas reportadas.
   * Estados financieros disponibles.

* **Indicadores de Riesgo:**
   * **Score de Desempleo:** Probabilidad de pérdida de capacidad de pago futura.
   * **Score UKAN:** Probabilidad de cumplimiento de nuevas obligaciones.
   * **Score de Mantenimiento:** Estabilidad financiera en los próximos 3 meses.
   * **Proyección de ingresos futuros:** Estimación del rango de ingresos en 12 meses.
   * **Califica PJ:** Puntaje para determinar el comportamiento futuro de las empresas a partir de la información no tradicional.

![ERD](https://github.com/MariSalas23/AREM-Wiki/blob/main/ERD.drawio.png?raw=true)


***


# Vista de Aplicaciones

## Objetivo

Mostrar qué sistemas existen, qué hacen y cómo se comunican.

## Descripción

Los diagramas C1 y C2 permiten visualizar cómo la arquitectura propuesta responde a las necesidades del cliente, orientándose a generar eficiencias operativas y administrativas mediante la centralización de procesos clave. Por un lado, en el modelo C1 se destaca la conexión directa entre el Portal de operaciones, el CRM y la API de facturación, articulando la gestión de usuarios, clientes y contratos con la administración financiera. Por su parte, el modelo C2 incorpora componentes como el API Gateway, la base de datos relacional y el sistema de observabilidad, evidenciando una estandarización funcional que habilita trazabilidad, control centralizado y reducción de duplicidades, mejorando la coordinación entre áreas técnicas y de negocio.

A continuación, se abordan en detalle los modelos C1 y C2, como parte del enfoque estructurado del modelo C4.

## Diagramas

El modelo C1 muestra cómo la plataforma articula a los distintos actores y sistemas que intervienen en su operación, reflejando una integración donde confluyen procesos operativos, tecnológicos y comerciales.

En el núcleo se encuentra el Portal de Operaciones, que funciona como punto de control para la gestión de clientes, usuarios y contratos. Desde allí, el operador administra la plataforma, crea registros y supervisa la operación general, asegurando coherencia en las distintas interacciones.
Por otro lado, el cliente accede al sistema mediante una página web que actúa como interfaz de usuario. Las consultas se canalizan a través de la API de Consulta Cliente, que redirige las solicitudes hacia la API de Respuesta, encargada de consolidar la información y generar los scores finales. Este flujo se complementa con la API de Fuentes, que integra datos externos para enriquecer los resultados y ofrecer una visión más completa y confiable.
El modelo contempla tres sistemas externos fundamentales: las fuentes de información, que aportan datos esenciales para el cálculo de scores; el sistema de notificaciones, encargado de informar a los clientes sobre eventos relevantes; y la API de Facturación, que registra el consumo de consultas y se vincula con la gestión financiera. Además, se integra Microsoft Dynamics 365 (CRM), que centraliza la relación con los clientes y garantiza la trazabilidad comercial de las interacciones. Por último, de acuerdo al diagrama se puede decir que la API de Facturación se representa como único canal para registrar consumos y habilitar la gestión financiera, lo que la convierte en un potencial cuello de botella dentro del flujo de procesos críticos.

![C1](https://github.com/MariSalas23/AREM-Wiki/blob/main/c1.drawio.png?raw=true)

En el nivel externo se incluyen el cliente, el operador (que gestiona la plataforma desde el Portal de Operaciones) y el desarrollador (encargado de la configuración), todos autenticados mediante Azure Entra ID. También se integran sistemas de terceros como fuentes de datos, el sistema de notificaciones (SendGrid) y Microsoft Dynamics 365 (CRM), que centraliza la gestión comercial.

Internamente, los contenedores se organizan en tres capas:
* **Presentación**, con los Frontends de Cliente y Portal (ASP.NET MVC) y contenido estático, gestionados por Azure Traffic Manager.
* **Integración**, mediante el API Gateway (Azure API Management), que enruta y protege las solicitudes.
* **Persistencia**, con una base de datos relacional SQL para clientes y consultas, y Cosmos DB para transacciones en formato JSON.

El backend actúa como núcleo del sistema, gestionando consultas externas, actualizaciones en el CRM, emisión de notificaciones y administración de datos, consolidando un flujo seguro y coherente entre todos los actores.

En este caso, se puede identificar como el backend concentra múltiples funciones críticas (consultas a fuentes externas, gestión de notificaciones, actualización del CRM y acceso a las bases de datos). Esta centralización lo convierte en un punto potencial de sobrecarga y vulnerabilidad. Además, aunque el modelo diferencia entre bases de datos relacional (SQL) y no relacional (Cosmos DB), ambas dependen del mismo backend y no se representa una capa intermedia de segmentación analítica. Esta ausencia deja dudas sobre la capacidad de aislar procesos de alto volumen, lo que implica riesgos de seguridad y posibles limitaciones de rendimiento en escenarios de mayor demanda.

![C2](https://github.com/MariSalas23/AREM-Wiki/blob/main/c2.drawio.png?raw=true)



![C2](https://github.com/MariSalas23/AREM-Wiki/blob/main/c2-mejora.drawio.png?raw=true)


***


# Vista de Infraestructura

## Objetivo

Ilustrar la tecnología que soporta las aplicaciones y los servicios.

## Descripción

La vista de infraestructura describe la tecnología que soporta las aplicaciones, los servicios y los procesos centrales de Zajana S.A.S. Esta vista muestra cómo los distintos componentes en la nube de Azure trabajan de manera integrada para garantizar disponibilidad, seguridad, procesamiento de datos y conectividad con plataformas externas. Incluye elementos de publicación web, backend, almacenamiento, integración, analítica, monitoreo y seguridad, los cuales permiten que la operación funcione de forma estable, escalable y controlada.

El diagrama de infraestructura representa gráficamente esta arquitectura tecnológica, visualizando cómo fluye la información entre las aplicaciones, los servicios de integración, las bases de datos, los componentes analíticos y las herramientas de seguridad. Esta representación facilita comprender cómo se conectan los servicios y cómo se garantiza la operación segura y eficiente del sistema.

## Diagramas

### Diagrama de infraestructura

La infraestructura muestra un entorno completo desplegado en Azure, donde las aplicaciones web están publicadas a través de Traffic Manager y Azure Front Door, con Static Web Apps como punto de acceso principal. El backend se gestiona mediante Azure API Management y Function Apps, mientras que los datos se almacenan en Azure SQL, Cosmos DB y Azure Storage, todos conectados mediante private endpoints dentro de una VNet. La arquitectura incluye servicios de integración como Dynamics 365, Logic Apps, API Connections y SendGrid, junto con un NAT Gateway para las salidas seguras. La observabilidad está soportada por Application Insights, Network Watcher, Log Analytics y Alertas. También incorpora un bloque de analítica con Synapse, Data Factory, Machine Learning y un VPN Gateway para acceder a fuentes externas. Finalmente, la seguridad y el gobierno se gestionan mediante Azure Purview, Defender for Cloud, Sentinel, Intune, Defender Endpoint y Entra ID para la administración de identidades.

El siguiente diagrama muestra la arquitectura tecnológica de Zajana S.A.S. desplegada en Azure, organizada en capas que garantizan seguridad, integración, disponibilidad y análisis avanzado de datos. Este modelo muestra cómo clientes y dispositivos acceden al sistema, cómo se enrutan las solicitudes y qué mecanismos de control aseguran la continuidad operativa.

![Diagrama de infraestructura](https://github.com/MariSalas23/AREM-Wiki/blob/main/infraestructura.drawio.png?raw=true)

Tras la mejora, los flujos de información se ven reforzados al estar filtrados por el firewall y canalizados a través de una VNET exclusiva para el buró. Esto significa que ahora todo el tráfico entre la capa de datos, la capa de buro y las fuentes de información externas está controlado, monitoreado y segmentado, disminuyendo la superficie de ataque y asegurando que solo se permitan comunicaciones autorizadas en los procesos de integración y análisis de datos.

A largo plazo, el objetivo de la migración es pasar de utilizar Cosmos DB, SQL, ML y Synapse a una sola herramienta llamada Snowflake. Esta es una plataforma de almacenamiento y análisis de datos en la nube que funciona como un Data Warehouse moderno. Entonces, es una solución eficiente para centralizar, procesar y analizar grandes volúmenes de información. Esto, permite la fusión de las capas de datos y buro en una sola, como se ve en la siguiente figura.

![Diagrama de infraestructura](https://github.com/MariSalas23/AREM-Wiki/blob/main/infraestructura-mejora.drawio.png?raw=true)


***


# Vista de Seguridad

## Objetivo

Asegurar que la arquitectura considere la protección de activos.

## Descripción

La vista de seguridad describe los controles, servicios y mecanismos que protegen los activos críticos de la arquitectura, garantizando confidencialidad, integridad, disponibilidad y trazabilidad. Esta vista muestra cómo la organización gestiona identidades, protege datos, monitorea eventos y aplica controles perimetrales para mitigar riesgos asociados al acceso no autorizado, a la exposición de información y a posibles vulnerabilidades dentro del ecosistema tecnológico. A través de herramientas como Defender for Cloud, Sentinel, Intune, autenticación multifactor y cifrado en tránsito y en reposo, la arquitectura asegura que los flujos de información y las operaciones de Zajana S.A.S. se mantengan protegidas bajo principios de seguridad por capas.

El diagrama de seguridad se complementa con el análisis STRIDE, un modelo que permite identificar amenazas como suplantación, manipulación de datos, repudio, divulgación de información, denegación de servicio y elevación de privilegios. Junto con esto, el checklist normativo evalúa el cumplimiento de leyes como la Ley 1581 de 2012, la Ley 1266 de 2008, el Decreto 1377 de 2013 y estándares como ISO 27001, verificando trazabilidad, finalidad del tratamiento, protección de datos sensibles, retención y auditoría. En conjunto, estos dos instrumentos permiten mapear riesgos, validar controles existentes y asegurar que la arquitectura opere conforme a las obligaciones legales y regulatorias aplicables al manejo de datos personales y financieros.

## Tablas

### STRIDE

La seguridad en Zajana se basa en una arquitectura desplegada sobre Microsoft Azure que combina controles de identidad, protección de datos y monitoreo continuo. El acceso a la plataforma se asegura mediante autenticación multifactor (MFA) con Microsoft Authenticator y validación de tokens JWT gestionados por Entra ID, lo que garantiza que solo usuarios legítimos puedan interactuar con los sistemas. Los flujos de información están protegidos a través de Azure Front Door y Azure Firewall, que filtran y balancean el tráfico, mientras que Azure API Management (APIM) controla la exposición de servicios con validación de claims y limitación de solicitudes. Los datos sensibles se almacenan en Cosmos DB, SQL Database y Azure Storage, todos con cifrado en reposo y accesibles únicamente mediante Private Endpoints, reduciendo el riesgo de exposición pública. La capa de seguridad se refuerza con Defender for Cloud e Intune, que vigilan la integridad de dispositivos y aplicaciones, y con Azure Sentinel, que centraliza la correlación de eventos y alertas de seguridad.

| Nombre del elemento        | Tipo                       | Descripción                                                                 | Proveedor       |
|-----------------------------|----------------------------|-----------------------------------------------------------------------------|-------------------|
| Cliente                     | Actor                      | Usuario externo que accede al sistema para solicitar o consultar certificados e información financiera. | Cliente           |
| Dispositivos Zajana         | Actor / Dispositivo        | Equipos de la empresa Zajana desde los cuales acceden administradores y analistas. | Zajana            |
| Administrador Zajana        | Actor                      | Usuario interno con permisos avanzados de gestión y emisión de certificados. | Zajana            |
| Backend (Azure Web App)     | Componente (Aplicación)    | Lógica de negocio que procesa solicitudes de usuarios y gestiona la emisión de certificados. | Azure       |
| Azure APIM (API Gateway)    | Componente (Infraestructura) | Punto central de acceso a las APIs, controla seguridad, validación de tokens y rate limiting. | Azure    |
| Azure Front Door + Firewall | Componente (Infraestructura) | Protección contra ataques DDoS y control de tráfico global, con reglas de firewall para acceso seguro. | Azure             |
| Cosmos DB y SQL Database    | Componente (Base de Datos) | Bases de datos que almacenan información financiera, usuarios y registros de certificados. | Azure            |
| Azure Storage               | Componente (Repositorio)   | Almacenamiento de documentos digitales y respaldos de certificados. | Azure            |
| VPN Gateway                 | Componente (Infraestructura) | Conexión segura entre dispositivos de Zajana y la nube. | Zajana            |
| Defender for Cloud          | Servicio de seguridad      | Supervisión y protección continua contra amenazas en la nube. | Azure             |
| Microsoft Authenticator     | Servicio de autenticación  | Provee MFA para proteger el acceso de usuarios internos y externos. | Azure  |
| Azure Sentinel              | Servicio de monitoreo      | Correlaciona eventos de seguridad y genera alertas de incidentes. | Azure    |

### Checklist-Normativa

Zajana SAS presenta un cumplimiento alto en materia de seguridad de la información y protección de datos personales. Sin embargo, la migración hacia Snowflake requiere ciertos ajustes para mantener la coherencia normativa y técnica del sistema. Se recomienda actualizar las políticas de tratamiento de datos y los avisos de privacidad, incorporando explícitamente el uso de Snowflake como nuevo entorno analítico, garantizando que las finalidades declaradas se mantengan sin alteración. Asimismo, se sugiere sincronizar las etiquetas automáticas de clasificación de Microsoft Purview con los esquemas y tablas de Snowflake, asegurando la consistencia en la gestión de datos personales y financieros. Finalmente, es importante configurar las políticas de retención y supresión de datos directamente en Snowflake, de modo que se mantenga el cumplimiento del principio de temporalidad y la alineación con las políticas de Purview. Con estas acciones, Zajana consolidará un entorno de datos unificado, seguro y totalmente conforme con las exigencias de la Superintendencia Financiera de Colombia y las leyes 1266 y 1581 de 2012.

| Nº | Categoría | Criterio de Cumplimiento | Nivel de Cumplimiento | Evidencia / Justificación | Recomendación |
|----|------------|---------------------------|------------------------|---------------------------|---------------------------|
| **1** | Finalidad del Tratamiento | Los datos se usan para trámites legítimos del Estado, tales como identidad, salud, impuestos y derechos civiles | **Alto** | Zajana SAS utiliza datos personales únicamente con fines comerciales y analíticos legítimos, en cumplimiento de su política de tratamiento de datos y política de privacidad publicada en su página web. Los datos se procesan en servicios de Azure para generar *scores* e información que facilita la toma de decisiones en evaluación de riesgo y otorgamiento de crédito. Todo esto, protegido por medidas de ciberseguridad como cifrado, Firewall, VNETs, NAT y DNS, junto con herramientas como Intune, Purview, Defender, Defender for Cloud, Sentinel, Log Analytics y similares. | Garantizar que durante la migración a Snowflake se mantengan las mismas condiciones de confidencialidad, cifrado y control de acceso declaradas en las políticas de tratamiento y privacidad. |
| **2** | Protección de Datos Sensibles | El sistema reconoce y maneja datos sensibles como historial crediticio o antecedentes de clientes | **Alto** | Zajana SAS trabaja con algunos datos sensibles como la afiliación a la EPS y su tratamiento se especifica en su política de tratamiento de datos personales, disponible en: [https://mareigua.co/politica-tratamiento-datos.html](https://mareigua.co/politica-tratamiento-datos.html). Sin embargo, su operación se centra en datos personales y datos semiprivados de carácter financiero/crediticio (Ley 1266/2008). | Asegurar que los mecanismos de cifrado y anonimización actuales se mantengan durante la migración de datos a Snowflake, especialmente en procesos de carga o replicación. |
| **3** | Seguridad y Control Normativo | Se declara que se está sujeto a normativas como la Ley 1581 de 2012 e ISO 27001 | **Alto** | Zajana SAS sigue los lineamientos de la Superintendencia Financiera de Colombia, específicamente la Ley de Hábeas Data 1266 de 2008, el artículo 15 de la Constitución Política de Colombia, Ley 1581 de 2012, Decreto reglamentario 1377 de 2013 y Decreto 1081 de 2015. Además, se encuentra certificada en ISO 27001. | Incluir la infraestructura y los procesos de Snowflake dentro del alcance de la certificación ISO 27001 y futuros controles de privacidad ISO 27701. |
| **4** | Trazabilidad Operativa | Se tiene registro de interacciones con entidades públicas | **Alto** | Zajana SAS mantiene registro de las interacciones con entidades públicas y proveedores mediante plataformas integradas en Azure, como Azure Monitor, Log Analytics y Sentinel (SIEM), que recopilan y correlacionan eventos de seguridad y operativos. Estas herramientas permiten conservar trazabilidad sobre conexiones, accesos, auditorías de datos y movimientos dentro de los servicios de nube. | Integrar la trazabilidad de Snowflake con Sentinel y Purview para mantener una cadena de custodia continua entre entornos Azure y Snowflake. |
| **6** | Clasificación de Datos | Se realiza diferenciación entre datos personales y sensibles para su respectivo tratamiento | **Alto** | Zajana SAS realiza la clasificación y tratamiento diferenciado de la información de acuerdo con su naturaleza: datos personales, semiprivados y sensibles, conforme a los principios establecidos en la Ley 1581 de 2012 y la Ley 1266 de 2008. La empresa no almacena datos sensibles, solo los utiliza en tránsito para generar los *scores*. Por ejemplo, no se guarda la información de la consulta, solo que se consultó a tal persona y el estado de la consulta (si fue exitosa o no). Se tiene Microsoft Purview para identificar y etiquetar datos personales, financieros o sensibles según reglas predefinidas. | Extender las etiquetas de clasificación y las políticas automatizadas de Purview hacia el entorno Snowflake, asegurando coherencia en el tratamiento de datos personales. |
| **9** | Retención y Supresión | Política de retención según finalidad y supresión o anonimización de datos | **Alto** | Zajana SAS no almacena datos personales ni sensibles de forma permanente, únicamente conserva metadatos de las consultas realizadas (por ejemplo, si una verificación fue exitosa o no), cumpliendo con el principio de finalidad y temporalidad establecido en la Ley 1581 de 2012. Los datos procesados se mantienen en tránsito para generar análisis o puntajes crediticios y son eliminados una vez finaliza el proceso. Además, se cuenta con Microsoft Purview para aplicar políticas de retención, cifrado y acceso. | Configurar en Snowflake políticas de retención automática mediante funcionalidades como *Time Travel* y *Fail-safe*, alineadas con las políticas de Purview. |
| **10** | Auditoría | Se realizan auditorías para verificar el cumplimiento de las políticas de protección de datos personales y la efectividad de los controles de seguridad de la información | **Alto** | Zajana SAS cuenta con procesos formales de auditoría interna y externa para garantizar el cumplimiento de normativas y mantener la certificación ISO 27001. Las auditorías internas son realizadas por un equipo independiente, mientras que las auditorías externas anuales con ICONTEC validan la conformidad del Sistema de Gestión de Seguridad de la Información (SGSI). También se apoya en consultoría legal especializada y herramientas como Defender for Cloud y Sentinel (SIEM) para monitoreo continuo y generación de evidencias de cumplimiento. | Continuar realizando auditorías periódicas y manteniendo la certificación ISO. |

### Hallazgos relevantes identificados

| Nº | Categoría | Brecha / Hallazgo | Impacto Potencial | Recomendación general |
|----|------------|------------------|-------------------|-----------------------|
| **1** | Finalidad del Tratamiento | Se quiere migrar al nuevo entorno Snowflake, lo que puede generar ambigüedad frente al cumplimiento del principio de finalidad. | **Medio** | Actualizar la política de tratamiento de datos y los avisos de privacidad para incluir explícitamente el uso de Snowflake como entorno de análisis y asegurar que las finalidades se mantengan coherentes con las declaradas. |
| **6** | Clasificación de Datos | Las etiquetas automáticas de Microsoft Purview no se sincronizan aún con los esquemas y tablas de Snowflake. | **Medio** | Extender las políticas de clasificación y etiquetado de Purview a Snowflake mediante la integración de APIs y conectores de descubrimiento de datos. |
| **9** | Retención y Supresión | Las políticas de retención actuales no se han configurado nativamente en Snowflake, lo que podría afectar el cumplimiento del principio de temporalidad. | **Medio** | Implementar controles automáticos de retención y eliminación utilizando las funciones *Time Travel* y *Fail-safe* de Snowflake, alineadas con Purview. |