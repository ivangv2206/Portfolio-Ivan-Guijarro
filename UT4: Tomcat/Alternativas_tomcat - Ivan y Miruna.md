# Alternativas a Apache Tomcat en Ubuntu

| | |
| :--- | :--- |
| **Autores** | Miruna Georgiana Matei (Miuu) Iván Guijarro |
| **Sistema operativo** | Ubuntu 24.04 LTS |
| **Servicios analizados** | Apache Tomcat 10.1 (paquete `tomcat10`) y Eclipse Jetty 12 |


## Fase 1: Análisis comparativo
| Campo | Apache Tomcat | Eclipse Jetty | WildFly / Eclipse GlassFish |
| :--- | :--- | :--- | :--- |
| **Alcance de especificación** | **Contenedor Web:** Implementa Jakarta Servlet, Jakarta Server Pages (JSP), Expression Language (EL), WebSocket y Authentication. No incluye el stack completo de Jakarta EE. | **Servidor HTTP y Contenedor Web modular:** Implementa Jakarta Servlet y WebSocket (con soporte opcional para JSP). En Jetty 12 permite ejecutar distintos entornos (`ee8`, `ee9`, `ee10`, `ee11`) simultáneamente en una misma instancia. | **Servidor de Aplicaciones Jakarta EE:** Implementa el perfil Web (`Web Profile`) o la plataforma completa (`Full Platform`), incluyendo CDI, JPA, EJB, JMS, JTA, JAX-RS, Batch y seguridad empresarial. |
| **Estructura de configuración** | **Centralizada en XML:** Basada en el directorio `conf/`, donde destacan `server.xml` (conectores, motores, hosts), `web.xml` (valores globales de servlets), `context.xml` y `tomcat-users.xml`. | **Modular y desacoplada:** Separa los binarios (`JETTY_HOME`) de la instancia (`JETTY_BASE`). Se configura activando módulos individuales que generan archivos clave-valor `.ini` en `start.d/`, complementados con XML opcionales. | **Unificada / Gestionada:** WildFly centraliza toda la configuración en un único archivo (`standalone.xml` o `domain.xml`). Tanto WildFly como GlassFish ofrecen consola web de administración y herramientas CLI (`jboss-cli` / `asadmin`). |
| **Ventaja principal** | **Equilibrio y madurez:** Estabilidad probada en producción durante décadas, curva de aprendizaje baja, enorme comunidad y rendimiento sólido para aplicaciones web tradicionales. | **Ligereza y modularidad:** Huella de memoria muy reducida, arranque ultrarrápido, carga estricta solo de los módulos necesarios y diseño pensado para embeberse directamente en microservicios o contenedores. | **Baterías incluidas (Stack empresarial):** Proporciona de forma nativa transacciones distribuidas, colas de mensajería, pools de conexiones gestionados y clustering sin tener que empaquetar esas librerías dentro del `.war`. |
| **Cuándo NO conviene elegirlo** | Cuando la aplicación depende nativamente de especificaciones empresariales pesadas (EJB, JMS, transacciones JTA distribuidas) o cuando buscas microservicios embebidos mínimos. | Cuando el equipo requiere paneles visuales de administración integrados de serie o cuando la aplicación necesita servicios empresariales completos de Jakarta EE sin añadir dependencias externas. | Cuando vas a desplegar aplicaciones web estándar, APIs REST ligeras o trabajas en servidores/contenedores con recursos limitados (RAM/CPU), ya que su consumo base y complejidad operativa penalizan el despliegue. |

## Fase 2: Instalación en Ubuntu y despliegue del WAR (Miruna)
## Fase 3: Equivalencias de configuración y prueba de recursos (Miruna)
## Fase 4: Criterios de decisión
La elección entre **Apache Tomcat**, **Eclipse Jetty** y un servidor **Jakarta EE completo** (WildFly o GlassFish) no depende de cuál sea "mejor" en términos absolutos, sino del equilibro entre los requisitos de la aplicación, los recursos disponibles y la capacidad operativa del equipo.

### 1. Cuándo mantener Apache Tomcat
Apache Tomcat sigue siendo la opción por defecto más equilibrada cuando se cumplen las siguientes condiciones:
* **Aplicaciones web estándar basadas en Servlets/JSP:** Proyectos que únicamente necesitan un contenedor web robusto sin requerir APIs empresariales complejas del estándar Jakarta EE (como EJB o mensajería JMS)
* **Despliegues tradicionales en servidores o VMs:** Entornos donde los tiempos de arranque de unos pocos segundos y un consumo moderado de memoria no suponen un cuello de botella.
* **Madurez operativa y estandarización del equipo:** Cuando el equipo de sistemas y desarrollo ya domina su estructura de configuración (`server.xml`, `content.xml`), su gestión de logs y us ecosistema de monitorización, minimizando riesgos en producción.

### 2. Cuándo optar por Eclipse Jetty
Conviene sustituir Tomcat por Eclipse Jetty (o adoptarlo desde el inicio) en escenarios donde la eficiencia y la modularidad son prioritarias:

* **Microservicios, contenedores (Docker/Kubernetes) y entornos Cloud:** Cuando la aplicación debe arrancar en milisegundos para escalar horizontalmente de forma dinámica y se busca reducir al mínimo la memoria residente (RSS) por instancia
* **Arquitecturas embebidas:** Proyectos en los que el servidor HTTP se empaqueta dentro del propio ejecutable de la aplicación en lugar de desplegar archivos `.war` en un servidor preinstalado en el sistema operativo.
* **Control granular y convivencia de versiones:** Entornos donde interesa activar estrictamente los protocolos necesarios (HTTP/2, WebSocket, SSL) sin arrastrar componentes superfluos, o donde se necesita ejecutar aplicaciones de distintas generaciones (`ee8`, `ee10`, `ee11`) sobre una misma base aislada (`JETTY_HOME` / `JETTY_BASE`).

### 3. Cuándo escalar a un servidor Jakarta EE completo (WildFly / GlassFish)
El salto a un servidor de aplicaciones completo solo se justifica cuando la complejidad funcional de la plataforma compensa su mayor consumo de recursos y curva de administración:

* **Dependencia nativa de servicios empresariales:** Aplicaciones que requieren **transacciones distribuidas (JTA)** entre múltiples fuentes de datos, **colas de mensajería asíncrona (JMS)**, **Enterprise JavaBeans (EJB)** o procesamiento por lotes integrado sin tener que empaquetar librerías de terceros dentro de cada `.war`
* **Gestión centralizada de múltiples aplicaciones:** Organizaciones que operan decenas de servicios empresariales interconectados y necesitan administración centralizada (consolas web, CLI automatizable, gestión unificada de pools de conexiones y seguridad corporativa).
* **Alta disponibilidad y clustering avanzado:** Entornos críticos que demandan replicación de sesiones en memoria y balanceo de carga nativo proporcionado directamente por el servidor de aplicaciones.

### Resumen rápido de decisión
| Escenario / Prioridad principal | Tecnología recomendada | Justificación breve |
| :--- | :--- | :--- |
| App web clásica (Servlet/JSP) y estabilidad operativa | **Apache Tomcat** | Equilibrio óptimo entre sencillez, rendimiento y madurez. |
| Contenedores, microservicios, baja RAM o arranque rápido | **Eclipse Jetty** | Arquitectura modular, mínima huella de memoria y desacoplamiento `HOME`/`BASE`.|
| Transacciones distribuidas (JTA), mensajería (JMS) o gestión en clúster | **WildFly / GlassFish** | Incluye todo el stack empresarial Jakarta EE listo para usar. |
