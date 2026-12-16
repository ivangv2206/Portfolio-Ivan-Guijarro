# Alternativas a Apache Tomcat en Ubuntu

| | |
| :--- | :--- |
| **Autores** | Iván Guijarro y Miruna Georgiana Matei (Miuu)|
| **Sistema operativo** | Ubuntu 24.04 LTS |
| **Servicios analizados** | Apache Tomcat 10.1 (paquete `tomcat10`) y Eclipse Jetty 12 |


## Fase 1: Análisis comparativo (Iván)
| Campo | Apache Tomcat | Eclipse Jetty | WildFly / Eclipse GlassFish |
| :--- | :--- | :--- | :--- |
| **Alcance de especificación** | **Contenedor Web:** Implementa Jakarta Servlet, Jakarta Server Pages (JSP), Expression Language (EL), WebSocket y Authentication. No incluye el stack completo de Jakarta EE. | **Servidor HTTP y Contenedor Web modular:** Implementa Jakarta Servlet y WebSocket (con soporte opcional para JSP). En Jetty 12 permite ejecutar distintos entornos (`ee8`, `ee9`, `ee10`, `ee11`) simultáneamente en una misma instancia. | **Servidor de Aplicaciones Jakarta EE:** Implementa el perfil Web (`Web Profile`) o la plataforma completa (`Full Platform`), incluyendo CDI, JPA, EJB, JMS, JTA, JAX-RS, Batch y seguridad empresarial. |
| **Estructura de configuración** | **Centralizada en XML:** Basada en el directorio `conf/`, donde destacan `server.xml` (conectores, motores, hosts), `web.xml` (valores globales de servlets), `context.xml` y `tomcat-users.xml`. | **Modular y desacoplada:** Separa los binarios (`JETTY_HOME`) de la instancia (`JETTY_BASE`). Se configura activando módulos individuales que generan archivos clave-valor `.ini` en `start.d/`, complementados con XML opcionales. | **Unificada / Gestionada:** WildFly centraliza toda la configuración en un único archivo (`standalone.xml` o `domain.xml`). Tanto WildFly como GlassFish ofrecen consola web de administración y herramientas CLI (`jboss-cli` / `asadmin`). |
| **Ventaja principal** | **Equilibrio y madurez:** Estabilidad probada en producción durante décadas, curva de aprendizaje baja, enorme comunidad y rendimiento sólido para aplicaciones web tradicionales. | **Ligereza y modularidad:** Huella de memoria muy reducida, arranque ultrarrápido, carga estricta solo de los módulos necesarios y diseño pensado para embeberse directamente en microservicios o contenedores. | **Baterías incluidas (Stack empresarial):** Proporciona de forma nativa transacciones distribuidas, colas de mensajería, pools de conexiones gestionados y clustering sin tener que empaquetar esas librerías dentro del `.war`. |
| **Cuándo NO conviene elegirlo** | Cuando la aplicación depende nativamente de especificaciones empresariales pesadas (EJB, JMS, transacciones JTA distribuidas) o cuando buscas microservicios embebidos mínimos. | Cuando el equipo requiere paneles visuales de administración integrados de serie o cuando la aplicación necesita servicios empresariales completos de Jakarta EE sin añadir dependencias externas. | Cuando vas a desplegar aplicaciones web estándar, APIs REST ligeras o trabajas en servidores/contenedores con recursos limitados (RAM/CPU), ya que su consumo base y complejidad operativa penalizan el despliegue. |

## Fase 2: Instalación en Ubuntu y despliegue del WAR (Miruna)
### 2.1. Requisitos y planificación

Jetty 12 necesita Java 17 o superior (Ubuntu 24.04 incluye Java 21). Se usa el entorno **ee10** (Jakarta EE 10, Servlet 6.0), el mismo nivel que el Tomcat 10.1 instalado, de modo que el mismo WAR funciona en ambos.

La instalación separa la distribución de la configuración:

| Variable | Ruta | Contenido | Quién puede escribir |
| :--- | :--- | :--- | :--- |
| `JETTY_HOME` | `/opt/jetty` | Distribución de Jetty (librerías, módulos, `start.jar`), solo lectura | `root` |
| `JETTY_BASE` | `/var/lib/jetty` | Configuración de la instancia, aplicaciones y registros | `jetty` |

Tomcat y Jetty usan el puerto 8080 por defecto, por lo que se detiene Tomcat mientras se trabaja con Jetty:

```bash
java -version
sudo systemctl stop tomcat10
```

### 2.2. Usuario de sistema sin privilegios

```bash
sudo useradd --system --user-group --no-create-home --shell /usr/sbin/nologin jetty
id jetty
```

![Terminal con `java -version` y `id jetty`](./imgs/captura1.jpg)

### 2.3. Descarga de la distribución (`JETTY_HOME`)

Se obtiene la última versión estable de la rama 12.0 desde Maven Central y se descomprime en `/opt`, con un enlace simbólico `/opt/jetty`:

```bash
JETTY_VERSION=$(curl -s https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/maven-metadata.xml \
  | grep -oE "<version>12\.0\.[0-9]+</version>" | sed -E 's/<[^>]+>//g' | sort -V | tail -1)
echo "Versión: $JETTY_VERSION"

cd /tmp
wget https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/$JETTY_VERSION/jetty-home-$JETTY_VERSION.tar.gz
sudo tar -xzf jetty-home-$JETTY_VERSION.tar.gz -C /opt/
sudo ln -sfn /opt/jetty-home-$JETTY_VERSION /opt/jetty
ls -l /opt/
```

![Terminal con la versión elegida y `ls -l /opt/` mostrando el enlace `jetty`](./imgs/captura2.jpg)


### 2.4. Creación de la instancia (`JETTY_BASE`) y módulos

```bash
sudo mkdir -p /var/lib/jetty
sudo chown jetty:jetty /var/lib/jetty
cd /var/lib/jetty

sudo -u jetty java -jar /opt/jetty/start.jar \
  --add-modules=server,http,ee10-deploy,ee10-jsp,console-capture,requestlog
```

Si Jetty pregunta si descarga algún archivo, se responde `y`.

| Módulo | Función |
| :--- | :--- |
| `server` | Servidor base y *pool* de hilos |
| `http` | Conector HTTP (puerto 8080 por defecto) |
| `ee10-deploy` | Despliegue automático de WAR desde `webapps/` (entorno ee10) |
| `ee10-jsp` | Compilación de JSP (basada en Jasper) |
| `console-capture` | Guarda la salida del servidor en ficheros de `logs/` |
| `requestlog` | Registro de accesos en `logs/` |

```bash
ls -l /var/lib/jetty
ls /var/lib/jetty/start.d
```

![Salida de `--add-modules` y contenido de `/var/lib/jetty` (`start.d`, `webapps`, `logs`...)](./imgs/captura3.jpg)

### 2.5. Arranque en primer plano y despliegue del WAR

Antes de arrancar, se comprueba que existe la carpeta de aplicaciones y que el puerto 8080 está libre:

```bash
ls -ld /var/lib/jetty/webapps
sudo ss -tlnp | grep 8080
```

En una terminal se arranca Jetty. Esta terminal queda ocupada mientras el servidor esté en marcha:

```bash
cd /var/lib/jetty
sudo -u jetty java -jar /opt/jetty/start.jar
```

Como el módulo `console-capture` redirige la salida a ficheros, en pantalla solo se muestra la ruta del registro (`/var/lib/jetty/logs/AAAA_MM_DD.jetty.log`). El registro se consulta en una segunda terminal:

```bash
ls /var/lib/jetty/logs
sudo tail -n 30 /var/lib/jetty/logs/*.jetty.log
```

En esa misma segunda terminal se copia el WAR de las prácticas anteriores. Jetty lo detecta y lo despliega en caliente, con la ruta `/hola` tomada del nombre del archivo:

```bash
sudo cp ~/hola.war /var/lib/jetty/webapps/
sudo chown jetty:jetty /var/lib/jetty/webapps/hola.war
sleep 5
sudo grep -E "Started|hola" /var/lib/jetty/logs/*.jetty.log
```

En el registro aparecen las líneas de arranque del servidor (`Started ...`) y de despliegue de la aplicación `/hola`.

![Registro de Jetty con el despliegue de `/hola` y el arranque del servidor](./imgs/captura4.jpg)

### 2.6. Verificación

```bash
curl -I http://localhost:8080/hola/
```

Y desde el navegador: `http://localhost:8080/hola/`.

![Navegador (o `curl`) con la aplicación `/hola` respondiendo desde Jetty](./imgs/captura5.jpg)

**Evidencia de que responde Jetty:** la página `hola` contiene un texto fijo que menciona Tomcat, así que se crea una segunda aplicación mínima que muestra el servidor que la ejecuta. Sirve igual para Tomcat y para Jetty:

```bash
mkdir -p ~/info/WEB-INF && cd ~/info
cat > index.jsp <<'EOF'
<%@ page contentType="text/html; charset=UTF-8" %>
<h1>Servidor: <%= application.getServerInfo() %></h1>
<p>Servlet API: <%= application.getMajorVersion() %>.<%= application.getMinorVersion() %></p>
<p>Java: <%= System.getProperty("java.version") %></p>
EOF
jar -cvf ../info.war *

sudo cp ~/info.war /var/lib/jetty/webapps/
sudo chown jetty:jetty /var/lib/jetty/webapps/info.war
sleep 3
curl http://localhost:8080/info/
```

![Respuesta de `/info/` mostrando `jetty/...` como servidor](./imgs/captura6.jpg)

Se detiene Jetty con `Ctrl+C` en la primera terminal.

### 2.7. Ejecución como servicio (systemd)

```bash
sudo tee /etc/systemd/system/jetty.service > /dev/null <<'EOF'
[Unit]
Description=Eclipse Jetty
After=network.target

[Service]
Type=simple
User=jetty
Group=jetty
WorkingDirectory=/var/lib/jetty
ExecStart=/usr/bin/java -Djetty.base=/var/lib/jetty -jar /opt/jetty/start.jar
Restart=on-failure
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now jetty
systemctl status jetty --no-pager
ls /var/lib/jetty/logs
```

![`systemctl status jetty` activo y listado de `/var/lib/jetty/logs`](./imgs/captura7.jpg)
## Fase 3: Equivalencias de configuración y prueba de recursos (Miruna)
### 3.1. Mapeo de conceptos Tomcat → Jetty

| Tomcat | Jetty | Notas |
| :--- | :--- | :--- |
| `conf/server.xml` (conectores, puertos, hilos) | `start.d/*.ini` en `JETTY_BASE` (por ejemplo `http.ini`, `server.ini`) | Los módulos (`modules/*.mod`) cargan los XML de `JETTY_HOME/etc` (por ejemplo `jetty-http.xml`), y sus parámetros se ajustan con propiedades en los `.ini`, sin editar el XML. |
| `<Connector port="8080">` | `jetty.http.port` | Módulo `http`. |
| `maxThreads` / `minSpareThreads` | `jetty.threadPool.maxThreads` / `jetty.threadPool.minThreads` | Se ajustan en el `.ini` del servidor. |
| `connectionTimeout` | `jetty.http.idleTimeout` | Tiempo de inactividad del conector. |
| `conf/web.xml` (valores por defecto) | `JETTY_HOME/etc/webdefault-ee10.xml` | Descriptor por defecto: servlet por defecto, servlet JSP, tipos MIME y archivos de bienvenida. Cada aplicación lo amplía con su `WEB-INF/web.xml`. |
| `conf/context.xml` | Descriptor de contexto `webapps/<app>.xml` (`WebAppContext`) y `WEB-INF/jetty-web.xml` | No hay un archivo global único: el contexto se define por aplicación, y los valores comunes de despliegue están en el módulo `ee10-deploy`. |
| `webapps/` | `JETTY_BASE/webapps/` | La ruta de contexto se toma del nombre del archivo, y `ROOT.war` se publica en `/`. Despliegue en caliente. |
| `logs/` (`catalina.out`) | `JETTY_BASE/logs/*.stderrout.log` | Módulo `console-capture`. |
| `logs/` (`localhost_access_log`) | `JETTY_BASE/logs/*.request.log` | Módulo `requestlog`. |
| `bin/` y `systemctl tomcat10` | `start.jar` (`--list-modules`, `--list-config`) y `systemctl jetty` | Jetty se arranca con `java -jar start.jar`. |
| Jasper (JSP) | Módulo `ee10-jsp` (basado en Jasper) | Ambos compilan los JSP a servlets. |
| Coyote + Catalina | Conector (`ServerConnector`) + cadena de manejadores + `WebAppContext` | Jetty es modular: solo se cargan los módulos habilitados. |

Se puede ver la configuración efectiva y los módulos activos con:

```bash
cd /var/lib/jetty
sudo -u jetty java -jar /opt/jetty/start.jar --list-modules=-all | head -30
sudo -u jetty java -jar /opt/jetty/start.jar --list-config | head -50
```

![Salida de `--list-modules` o `--list-config`](./imgs/captura8.jpg)

### 3.2. Cambio práctico: puerto HTTP de 8080 a 8085

```bash
sudo cat /var/lib/jetty/start.d/http.ini | grep -n "jetty.http.port"
sudo nano /var/lib/jetty/start.d/http.ini
```

Se descomenta o se añade la línea:

```
jetty.http.port=8080
```

```bash
sudo systemctl restart jetty
sleep 5
sudo ss -tlnp | grep java
curl -I http://localhost:8085/hola/
curl -I http://localhost:8080/hola/    # ya no responde
```

![`http.ini` con el puerto 8085 y la salida de `ss` y `curl` con `200` en el puerto 8085 y sin respuesta en el 8080](./imgs/captura9.jpg)

### 3.3. Medición de arranque y consumo de memoria

Se comparan Tomcat y Jetty con la misma aplicación (`hola`) y con un solo servidor activo cada vez. Se definen dos funciones auxiliares en la terminal:

```bash
# Tiempo hasta que el servidor acepta conexiones (sin hacer ninguna petición HTTP)
arranque() {   # uso: arranque <servicio> <puerto>
  sudo systemctl stop "$1"; sleep 2
  local ini fin
  ini=$(date +%s.%N)
  sudo systemctl start "$1"
  until (echo > /dev/tcp/127.0.0.1/"$2") 2>/dev/null; do sleep 0.05; done
  fin=$(date +%s.%N)
  echo "$ini $fin" | awk -v s="$1" '{printf "%s: %.2f s hasta aceptar conexiones\n", s, $2-$1}'
}

# Memoria residente (RSS) del proceso Java de un usuario
rss() {        # uso: rss <usuario>
  local pid
  pid=$(pgrep -u "$1" -x java | head -1)
  ps -o rss= -p "$pid" | awk -v u="$1" '{printf "%s: RSS = %.1f MB\n", u, $1/1024}'
}
```

Procedimiento:

```bash
# --- Tomcat (puerto 8080) ---
sudo systemctl stop jetty
arranque tomcat10 8080
sleep 10; rss tomcat                                  # en reposo
curl -s -o /dev/null http://localhost:8080/hola/
sleep 2;  rss tomcat                                  # tras una petición

# --- Jetty (puerto 8085) ---
sudo systemctl stop tomcat10
arranque jetty 8085
sleep 10; rss jetty                                   # en reposo
curl -s -o /dev/null http://localhost:8085/hola/
sleep 2;  rss jetty                                   # tras una petición
```

El consumo se mide también con `top` o `ps` (columna RSS, en KB). Se repite el procedimiento 3 veces y se anotan los valores.

![Terminal con las salidas de `arranque` y `rss` de Jetty y Tomcat](./imgs/captura10.jpg)

**Resultados:**

| Medida | Tomcat 10.1 | Jetty 12 | Diferencia (Jetty respecto a Tomcat) |
| :--- | :--- | :--- | :--- |
| Arranque hasta aceptar conexiones (s) | 2,25 | 3,07 | +0,82 s (+36 %) |
| RSS en reposo (MB) | 159,2 | 111,0 | −48,2 MB (−30 %) |
| RSS tras una petición (MB) | 160,4 | 135,1 | −25,3 MB (−16 %) |
| Aplicaciones cargadas | `hola`, ROOT, Manager y Host Manager| `hola`, `info`| |

**Análisis:**

- **Arranque:** Tomcat arrancó más rápido que Jetty: 2,25 s frente a 3,07 s, unos 0,8 s de diferencia. Jetty tiene que cargar sus módulos, preparar el directorio temporal y desempaquetar las aplicaciones antes de abrir el puerto.
- **Memoria en reposo:** Jetty consumió 111,0 MB frente a 159,2 MB de Tomcat, un 30 % menos, a pesar de que Tomcat tiene cargadas más aplicaciones (Manager y Host Manager).
- **Memoria tras una petición:** Tomcat apenas varió (de 159,2 a 160,4 MB, +1,2 MB), mientras que Jetty subió de 111,0 a 135,1 MB (+24,1 MB). Una posible explicación es que Jetty inicializa y compila el JSP en la primera petición después de arrancar, mientras que Tomcat conserva en su directorio de trabajo los JSP ya compilados. Con esta prueba no se puede confirmar. Aun así, Jetty sigue por debajo de Tomcat (135,1 MB frente a 160,4 MB).
- **Limitaciones:** cada valor es una única medición y ambos servidores usan la configuración de memoria por defecto de la JVM. Las aplicaciones cargadas no coinciden: Tomcat carga cuatro (`hola`, ROOT, Manager y Host Manager) y Jetty dos (`hola` e `info`), por lo que la comparación es aproximada. En la prueba solo se solicitó `hola`, de modo que el JSP de `info` no llegó a compilarse en Jetty. El tiempo de arranque mide hasta que el puerto acepta conexiones, no hasta que la aplicación ha respondido.
- **Conclusión:** Jetty, por ser modular y cargar solo lo que se le pide, tiene una huella de memoria menor en reposo y tras la primera petición. Eso lo hace interesante para entornos con poca memoria o contenedores pequeños. En esta prueba, sin embargo, no arrancó más rápido que Tomcat.

### 3.4. Restauración del entorno

```bash
sudo systemctl start tomcat10
```

Si se quiere conservar Jetty a la vez, se deja en el puerto 8085, y Tomcat en el 8080.

## Fase 4: Criterios de decisión (Iván)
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
