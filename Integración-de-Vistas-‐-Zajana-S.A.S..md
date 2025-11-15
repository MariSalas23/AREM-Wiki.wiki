# Vista de Negocio

## Objetivo

Mostrar cómo opera la organización y qué procesos soportan los objetivos estratégicos.

## Diagramas

### BPMN de Procesos Clave

![Procesos Clave](https://github.com/MariSalas23/AREM-Wiki/blob/main/procesos-clave.drawio.png?raw=true)

### BPMN de Migración

![Mejora](https://github.com/MariSalas23/AREM-Wiki/blob/main/mejora-BPMN.drawio.png?raw=true)


***


# Vista de Información

## Objetivo

Describir qué datos son usados y cómo fluyen entre procesos y sistemas.

## Diagrama

### Entidad - Relación (ERD)

![ERD](https://github.com/MariSalas23/AREM-Wiki/blob/main/ERD.drawio.png?raw=true)


***


# Vista de Aplicaciones

## Objetivo

Mostrar qué sistemas existen, qué hacen y cómo se comunican.

## Diagramas

![C1](https://github.com/MariSalas23/AREM-Wiki/blob/main/c1.drawio.png?raw=true)
![C2](https://github.com/MariSalas23/AREM-Wiki/blob/main/c2.drawio.png?raw=true)
![C2](https://github.com/MariSalas23/AREM-Wiki/blob/main/c2-mejora.drawio.png?raw=true)


***


# Vista de Infraestructura

## Objetivo

Ilustrar la tecnología que soporta las aplicaciones y los servicios.

## Diagramas

### Diagrama de infraestructura

![Diagrama de infraestructura](https://github.com/MariSalas23/AREM-Wiki/blob/main/infraestructura.drawio.png?raw=true)
![Diagrama de infraestructura](https://github.com/MariSalas23/AREM-Wiki/blob/main/infraestructura-mejora.drawio.png?raw=true)


***


# Vista de Seguridad

## Objetivo

Asegurar que la arquitectura considere la protección de activos.

## Tablas

### STRIDE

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



