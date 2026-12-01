# UT4 — Apache Tomcat
## Documento conjunto de apuntes y prácticas

> Compilación de los archivos Markdown de la carpeta `UT4: Tomcat` del repositorio Portfolio-Ivan-Guijarro. Se excluyen `diario_ut4.md` y `ejercicios_ut4.md`.
>
> Fuente: [Repositorio original — UT4: Tomcat](https://github.com/ivangv2206/Portfolio-Ivan-Guijarro/tree/main/UT4%3A%20Tomcat)

## Índice
1. [Introducción y arquitectura de Tomcat](#1-introducción-y-arquitectura-de-tomcat)
2. [Instalación de Tomcat 11 en Ubuntu](#2-instalación-de-tomcat-11-en-ubuntu)
3. [Despliegue de una aplicación web WAR](#3-despliegue-de-una-aplicación-web-war)
4. [Herramientas de administración](#4-herramientas-de-administración)
5. [Integración con Apache HTTP Server](#5-integración-con-apache-http-server)
6. [Tomcat en contenedores Docker](#6-tomcat-en-contenedores-docker)
7. [Pruebas de funcionamiento y rendimiento](#7-pruebas-de-funcionamiento-y-rendimiento)
8. [Configuración de seguridad](#8-configuración-de-seguridad)

---

## 1. Introducción y arquitectura de Tomcat

Apache Tomcat es un servidor web y contenedor de aplicaciones Java que ejecuta tecnologías web como Servlets y JavaServer Pages (JSP). Recibe peticiones, gestiona sesiones y ejecuta la lógica de las aplicaciones web.

### Componentes principales

- **Catalina:** motor y contenedor de servlets/JSP. Gestiona el ciclo de vida de las aplicaciones, procesa las peticiones y coordina los componentes web.
- **Coyote:** conector de red que recibe peticiones HTTP/HTTPS a través de un puerto TCP (habitualmente 8080 para HTTP) y las entrega a Catalina.
- **Jasper:** motor JSP. Traduce y compila páginas JSP a servlets Java; puede recompilarlas cuando detecta cambios.
- **Tomcat Manager:** aplicación administrativa para desplegar, iniciar, detener, recargar y retirar aplicaciones web.
- **Host Manager:** herramienta para gestionar hosts virtuales (dominios) dentro de una instancia de Tomcat.

### Flujo de una petición

1. Coyote recibe la petición HTTP/HTTPS.
2. Catalina la procesa mediante su estructura de contenedores.
3. El `Engine` procesa la petición; el `Host` identifica el dominio y el `Context` la aplicación.
4. Se selecciona el servlet/JSP correspondiente.
5. La aplicación genera la respuesta, que vuelve al cliente a través del conector.

### Directorios principales

| Directorio | Función |
|---|---|
| `bin/` | Scripts para arrancar y detener Tomcat (`startup.sh`, `shutdown.sh`, etc.). |
| `conf/` | Configuración global: `server.xml`, `web.xml`, `context.xml` y otros. |
| `webapps/` | Aplicaciones desplegadas y archivos WAR. |
| `lib/` | Bibliotecas JAR compartidas por Tomcat. |
| `logs/` | Registros del servidor y aplicaciones, útiles para diagnosticar errores. |

---

## 2. Instalación de Tomcat 11 en Ubuntu

### 2.1 Instalar Java

Tomcat 11 requiere una versión moderna de Java. En el procedimiento original se utiliza OpenJDK 21:

```bash
sudo apt update
sudo apt install openjdk-21-jdk -y
```

### 2.2 Crear un usuario dedicado

Por seguridad, Tomcat no debe ejecutarse como `root`. Creamos un grupo y un usuario sin acceso de inicio de sesión:

```bash
sudo groupadd tomcat
sudo useradd -s /bin/false -g tomcat -d /opt/tomcat tomcat
```

### 2.3 Descargar y extraer Tomcat

El documento original instala Apache Tomcat 11.0.27 en `/opt/tomcat`:

```bash
cd /tmp
sudo mkdir -p /opt/tomcat
sudo tar -xzvf apache-tomcat-11.0.27.tar.gz -C /opt/tomcat --strip-components=1
```

> Nota: antes de ejecutar la extracción, debe descargarse el archivo `apache-tomcat-11.0.27.tar.gz` desde la distribución oficial de Tomcat. El comando `wget` del documento fuente apuntaba a la página general de Apache, no al archivo comprimido.

### 2.4 Configurar permisos

```bash
cd /opt/tomcat
sudo chgrp -R tomcat /opt/tomcat
sudo chmod -R g+r conf
sudo chmod g+x conf
sudo chown -R tomcat webapps/ work/ temp/ logs/
sudo chmod +x bin/*.sh
```

### 2.5 Crear un servicio systemd

Crear el archivo de servicio:

```bash
sudo nano /etc/systemd/system/tomcat.service
```

Después de completar la configuración del servicio, recargar systemd, iniciar Tomcat y habilitar el arranque automático:

```bash
sudo systemctl daemon-reload
sudo systemctl start tomcat
sudo systemctl enable tomcat
sudo systemctl status tomcat
```

La comprobación final consiste en abrir el navegador y acceder a la IP de la máquina por el puerto 8080, por ejemplo `http://localhost:8080`.

---

## 3. Despliegue de una aplicación web WAR

### 3.1 Crear una aplicación JSP de ejemplo

Crear la estructura:

```bash
mkdir -p /tmp/hola-mundo/WEB-INF
cd /tmp/hola-mundo
nano index.jsp
```

Contenido de `index.jsp`:

```jsp
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<head><title>Práctica Despliegue Tomcat</title></head>
<body>
    <h1>¡Hola Mundo desde Apache Tomcat!</h1>
    <p>Fecha y hora del servidor: <%= new java.util.Date() %></p>
</body>
</html>
```

Empaquetar la aplicación en un WAR:

```bash
jar -cvf /tmp/hola-mundo.war *
```

### 3.2 Desplegar el WAR

Comprobar que Tomcat está activo y copiar el WAR al directorio `webapps`:

```bash
systemctl status tomcat
sudo cp /tmp/hola-mundo.war /opt/tomcat/webapps/
```

Con el despliegue automático habilitado (`autoDeploy="true"` y `unpackWARs="true"` en `server.xml`), Tomcat detecta el WAR, lo descomprime en `webapps/hola-mundo/` y crea el contexto `/hola-mundo`.

### 3.3 Qué sucede durante el despliegue

1. El proceso de fondo del `Host` detecta el nuevo archivo WAR en `webapps/`.
2. Tomcat lo descomprime si `unpackWARs` está activo.
3. Crea un contexto web asociado al nombre del archivo (en este caso `/hola-mundo`).
4. Aplica la configuración global y la específica de la aplicación, como `META-INF/context.xml` y `WEB-INF/web.xml`.
5. Crea un cargador de clases de la aplicación y carga sus bibliotecas desde `WEB-INF/lib` y clases desde `WEB-INF/classes`.
6. Inicializa listeners, filtros y servlets configurados.
7. Registra el despliegue en los logs y deja la aplicación disponible.

Acceso de prueba:

`http://localhost:8080/hola-mundo/`

La página muestra el saludo y la fecha/hora generada por el servidor JSP.

---

## 4. Herramientas de administración

Tomcat incluye aplicaciones administrativas que requieren usuarios y roles explícitos.

### 4.1 Acceso

Editar `conf/tomcat-users.xml` y definir los roles/usuarios necesarios antes de `</tomcat-users>`. Después, reiniciar Tomcat.

- **Manager:** `http://localhost:8080/manager/html`
- **Host Manager:** `http://localhost:8080/host-manager/html`

### 4.2 Tomcat Web Application Manager

| Campo | Descripción |
|---|---|
| URL gráfica | `/manager/html` |
| URL para scripts | `/manager/text` |
| Ubicación | `<CATALINA_BASE>/webapps/manager` |
| Roles | `manager-gui`, `manager-script`, `manager-jmx`, `manager-status` |
| Ámbito | Ciclo de vida de aplicaciones dentro de un host |

Funciones:
- **Deploy:** desplegar aplicaciones desde un WAR o una ruta del servidor.
- **Start / Stop:** iniciar o detener una aplicación sin eliminar sus archivos.
- **Reload:** recargar el contexto de una aplicación para aplicar cambios de clases o bibliotecas.
- **Undeploy:** retirar la aplicación y eliminar sus archivos del directorio `webapps`.
- **Estado y diagnóstico:** consultar sesiones, métricas de JVM e hilos; expirar sesiones inactivas.

### 4.3 Tomcat Virtual Host Manager

| Campo | Descripción |
|---|---|
| URL gráfica | `/host-manager/html` |
| URL para scripts | `/host-manager/text` |
| Ubicación | `<CATALINA_BASE>/webapps/host-manager` |
| Roles | `admin-gui`, `admin-script` |
| Ámbito | Hosts virtuales/dominios a nivel de `Engine` |

Funciones:
- Crear hosts virtuales para varios dominios en una misma instancia.
- Configurar el nombre de dominio (FQDN), `appBase`, `AutoDeploy`, `DeployOnStartup` y `UnpackWARs`.
- Iniciar, detener o eliminar hosts.
- Gestionar la configuración de los hosts.

Los hosts creados dinámicamente pueden residir solo en memoria y desaparecer al reiniciar. Para hacerlos persistentes, deben declararse en `conf/server.xml` mediante elementos `<Host>` y configurarse los dominios en DNS o en el archivo `hosts`.

### 4.4 Diferencias

| Criterio | Web Application Manager | Virtual Host Manager |
|---|---|---|
| Nivel | Aplicación/contexto | Dominio/host virtual |
| Rol gráfico | `manager-gui` | `admin-gui` |
| Uso habitual | Subir WAR y recargar aplicaciones | Crear y administrar dominios |
| Persistencia | Aplicaciones en disco (`webapps`) | Configuración dinámica en memoria, salvo persistencia explícita |

---

## 5. Integración con Apache HTTP Server

Apache puede actuar como **proxy inverso** delante de Tomcat. El cliente accede a Apache por el puerto 80 y Apache reenvía internamente las peticiones a Tomcat por el puerto 8080.

### 5.1 Activar módulos

```bash
sudo a2enmod proxy
sudo a2enmod proxy_http
```

### 5.2 Configurar el VirtualHost

Editar:

```bash
sudo nano /etc/apache2/sites-available/000-default.conf
```

Añadir dentro del bloque `<VirtualHost *:80>`:

```apache
ProxyPreserveHost On
ProxyPass /hola-mundo http://127.0.0.1:8080/hola-mundo
ProxyPassReverse /hola-mundo http://127.0.0.1:8080/hola-mundo
```

- `ProxyPreserveHost On`: conserva la cabecera `Host` original del cliente.
- `ProxyPass`: dirige la ruta pública hacia Tomcat.
- `ProxyPassReverse`: ajusta las cabeceras de redirección de Tomcat para que el cliente no reciba referencias al puerto interno.

Validar y reiniciar Apache:

```bash
sudo apache2ctl configtest
sudo systemctl restart apache2
```

### 5.3 Verificar

Asegurarse de que Tomcat sigue activo y acceder a:

`http://localhost/hola-mundo/`

También se puede comprobar desde terminal:

```bash
curl -I http://localhost/hola-mundo/
```

Una respuesta `HTTP/1.1 200 OK` indica que la petición se ha atendido correctamente a través de Apache.

---

## 6. Tomcat en contenedores Docker

### 6.1 Descargar la imagen

```bash
docker pull tomcat:latest
```

### 6.2 Preparar una aplicación

```bash
mkdir -p ~/tomcat-webapps/hola-mundo
echo "<h1>Hola Mundo desde Tomcat en Docker</h1>" > ~/tomcat-webapps/hola-mundo/index.html
```

### 6.3 Ejecutar el contenedor

```bash
docker run -d --name tomcat-contenedor \
  -p 8081:8080 \
  -v ~/tomcat-webapps:/usr/local/tomcat/webapps \
  tomcat:latest
```

El puerto 8081 del anfitrión se mapea al 8080 del contenedor. El directorio local se monta como `webapps` dentro de Tomcat.

Acceso:

`http://localhost:8081/hola-mundo/`

### 6.4 Tomcat nativo frente a Docker

| Criterio | Tomcat nativo | Tomcat en Docker |
|---|---|---|
| Aislamiento | Comparte sistema, bibliotecas y Java con el anfitrión | Aislamiento mediante namespaces/cgroups y runtime del contenedor |
| Instalación | Instalación manual y actualización en el servidor | Se actualiza recreando el contenedor desde una imagen |
| Persistencia | Configuración y aplicaciones persistentes en disco | Sistema efímero; usar volúmenes o bind mounts |
| Red | Usa directamente los puertos del anfitrión | Requiere mapeo explícito, por ejemplo `-p 8081:8080` |
| Portabilidad | Requiere replicar configuración o máquinas | Fácil de transportar y escalar |

---

## 7. Pruebas de funcionamiento y rendimiento

### 7.1 Línea base con ApacheBench

Instalar la herramienta:

```bash
sudo apt update && sudo apt install -y apache2-utils
```

Ejecutar la prueba:

```bash
ab -n 3000 -c 250 -k http://localhost:8080/hola-mundo/
```

- `-n 3000`: 3000 peticiones totales.
- `-c 250`: 250 peticiones concurrentes.
- `-k`: habilita HTTP Keep-Alive.

Registrar las métricas principales: peticiones completadas/fallidas, tiempo total, peticiones por segundo, tiempo por petición, tiempos de conexión, percentiles y tasa de transferencia.

### 7.2 Ajustar `server.xml`

Antes de modificarlo, realizar una copia de seguridad:

```bash
cp conf/server.xml conf/server.xml.bak
```

Ejemplo de conector HTTP ajustado:

```xml
<Connector port="8080"
           protocol="org.apache.coyote.http11.Http11NioProtocol"
           connectionTimeout="10000"
           maxThreads="400"
           minSpareThreads="50"
           acceptCount="200"
           maxConnections="10000"
           compression="on"
           compressionMinSize="1024"
           compressibleMimeType="text/html,text/xml,text/plain,text/css,text/javascript,application/javascript,application/json"
           redirectPort="8443" />
```

Parámetros:
- `maxThreads="400"`: máximo de hilos que procesan peticiones.
- `minSpareThreads="50"`: hilos disponibles en reserva.
- `acceptCount="200"`: cola de espera cuando los hilos están ocupados.
- `maxConnections="10000"`: límite de conexiones TCP simultáneas.
- `connectionTimeout="10000"`: tiempo de espera de conexión en milisegundos.
- `compression="on"`: activa compresión de respuestas compatibles.
- `compressionMinSize="1024"`: tamaño mínimo para comprimir.
- `compressibleMimeType`: tipos MIME que pueden comprimirse.

Reiniciar Tomcat y repetir la misma prueba, con iguales condiciones, para que la comparación sea válida.

### 7.3 Resultados de la práctica

| Métrica | Antes | Después | Variación |
|---|---:|---:|---:|
| Peticiones completadas | 3000 | 3000 | 0 % |
| Peticiones fallidas | 0 | 0 | 0 % |
| Tiempo total | 2.546 s | 3.664 s | +43,9 % |
| Peticiones por segundo | 1178.41/s | 818.86/s | -30,5 % |
| Tiempo medio por petición | 212.149 ms | 305.302 ms | +43,9 % |
| Tiempo medio concurrente | 0.849 ms | 1.221 ms | +43,8 % |
| Tiempo medio de conexión | 14 ms (máx. 1063 ms) | 1 ms (máx. 21 ms) | -92,9 % |
| Percentil 80 | 265 ms | 165 ms | -37,7 % |
| Percentil 95 | 1098 ms | 2026 ms | +84,5 % |
| Percentil 99 | 2021 ms | 2998 ms | +48,3 % |
| Tasa de transferencia | 515.56 KB/s | 358.25 KB/s | -30,5 % |

### 7.4 Conclusiones

- La configuración redujo notablemente el tiempo de establecimiento de conexiones y mejoró el percentil 80.
- El rendimiento global disminuyó y los percentiles altos empeoraron. En la máquina virtual, Tomcat (400 hilos) y ApacheBench (250 clientes) compiten por CPU; el aumento de hilos puede provocar sobrecarga y cambios de contexto.
- La página de prueba era pequeña (201 bytes), por debajo del umbral de compresión de 1 KB, por lo que GZIP no redujo el volumen transferido.
- Más hilos o conexiones no garantizan más rendimiento: los ajustes deben medirse en el entorno real.

---

## 8. Configuración de seguridad

### 8.1 Roles y usuarios

Editar:

```bash
sudo nano /opt/tomcat/conf/tomcat-users.xml
```

Añadir antes de `</tomcat-users>` los roles necesarios, por ejemplo:

```xml
<role rolename="manager-gui"/>
<role rolename="manager-script"/>
<role rolename="admin-gui"/>
<user username="admin" password="CAMBIAR_POR_UNA_CONTRASEÑA_SEGURA"
      roles="manager-gui,manager-script,admin-gui"/>
```

> Importante: sustituir la contraseña de ejemplo por una contraseña robusta y no reutilizar credenciales reales en documentación pública.

### 8.2 Restringir el Manager por IP

Editar:

```bash
sudo nano /opt/tomcat/webapps/manager/META-INF/context.xml
```

Tomcat limita por defecto el acceso remoto a las aplicaciones administrativas. La regla `RemoteAddrValve` permite mantener el acceso solo desde localhost o añadir una IP administrativa autorizada:

```xml
<Context antiResourceLocking="false" privileged="true">
  <CookieProcessor className="org.apache.tomcat.util.http.Rfc6265CookieProcessor"
                   sameSiteCookies="strict" />
  <Valve className="org.apache.catalina.valves.RemoteAddrValve"
         allow="127\\.\\d+\\.\\d+\\.\\d+|::1|0:0:0:0:0:0:0:1" />
</Context>
```

No ampliar el acceso a redes completas salvo que sea necesario y esté protegido.

### 8.3 HTTPS con keystore PKCS12

Crear un certificado autofirmado y un keystore:

```bash
sudo keytool -genkey -alias tomcat -keyalg RSA -keysize 2048 \
  -storetype PKCS12 -keystore /opt/tomcat/conf/tomcat.p12 \
  -validity 365 -storepass changeit \
  -dname "CN=localhost, OU=Desarrollo, O=Practica, L=Madrid, ST=Madrid, C=ES"
```

Ajustar permisos:

```bash
sudo chmod 640 /opt/tomcat/conf/tomcat.p12
sudo chown root:tomcat /opt/tomcat/conf/tomcat.p12
```

Editar `server.xml`:

```bash
sudo nano /opt/tomcat/conf/server.xml
```

Añadir un conector HTTPS en el puerto 8443:

```xml
<Connector port="8443"
           protocol="org.apache.coyote.http11.Http11NioProtocol"
           maxThreads="150"
           SSLEnabled="true"
           scheme="https"
           secure="true">
    <SSLHostConfig>
        <Certificate certificateKeystoreFile="conf/tomcat.p12"
                     certificateKeystorePassword="changeit"
                     certificateKeystoreType="PKCS12"
                     type="RSA" />
    </SSLHostConfig>
</Connector>
```

Reiniciar y comprobar los puertos:

```bash
sudo systemctl restart tomcat
ss -tlnp | grep -E "8080|8443"
```

Probar en el navegador:

- `https://localhost:8443/`
- `https://localhost:8443/manager/html`

Un certificado autofirmado genera una advertencia del navegador porque no está emitido por una autoridad certificadora de confianza.

### 8.4 Security Manager

El Java Security Manager restringía permisos de código Java mediante `conf/catalina.policy` y el arranque con `-security`. En versiones modernas de Java está obsoleto; para entornos actuales se priorizan el aislamiento de contenedores, los permisos del sistema operativo y la protección TLS/proxy inverso.

---

## Referencias de los documentos fuente

- [Tomcat — investigación y descripción](https://github.com/ivangv2206/Portfolio-Ivan-Guijarro/blob/main/UT4%3A%20Tomcat/Tomcat%20-%20Investigaci%C3%B3n%20y%20descripci%C3%B3n%20-%20Iv%C3%A1n%20Guijarro%20Verbo.md)
- [Instalación de Tomcat](https://github.com/ivangv2206/Portfolio-Ivan-Guijarro/blob/main/UT4%3A%20Tomcat/Instalacion%20Tomcat/Instalacion%20Tomcat%20-%20Ivan%20Guijarro%20Verbo.md)
- [Despliegue de una aplicación web](https://github.com/ivangv2206/Portfolio-Ivan-Guijarro/blob/main/UT4%3A%20Tomcat/Despliegue%20simple%20de%20una%20aplicaci%C3%B3n%20web%20-%20Iv%C3%A1n%20Guijarro%20Verbo.md)
- [Herramientas de administración](https://github.com/ivangv2206/Portfolio-Ivan-Guijarro/blob/main/UT4%3A%20Tomcat/Tomcat%3A%20Herramientas%20de%20administraci%C3%B3n%20-%20Iv%C3%A1n%20Guijarro%20Verbo.md)
- [Integración con servidor web](https://github.com/ivangv2206/Portfolio-Ivan-Guijarro/blob/main/UT4%3A%20Tomcat/Integraci%C3%B3n%20Tomcat%20%2B%20Servidor%20web%20-%20Iv%C3%A1n%20Guijarro%20Verbo.md)
- [Tomcat en contenedores](https://github.com/ivangv2206/Portfolio-Ivan-Guijarro/blob/main/UT4%3A%20Tomcat/Tomcat%20en%20contenedores%20-%20Iv%C3%A1n%20Guijarro%20Verbo.md)
- [Pruebas de funcionamiento y rendimiento](https://github.com/ivangv2206/Portfolio-Ivan-Guijarro/blob/main/UT4%3A%20Tomcat/Tomcat%3A%20Pruebas%20de%20funcionamiento%20y%20rendimiento%20-%20Iv%C3%A1n%20Guijarro%20Verbo.md)
- [Configuración de seguridad](https://github.com/ivangv2206/Portfolio-Ivan-Guijarro/blob/main/UT4%3A%20Tomcat/Configuraci%C3%B3n%20seguridad%20Tomcat%20-%20Iv%C3%A1n%20Guijarro%20Verbo.md)


---

# Anexo: Identificación de archivos de configuración de Tomcat

*Contenido incorporado del PDF [Identificación de archivos de configuración Tomcat](https://github.com/ivangv2206/Portfolio-Ivan-Guijarro/blob/main/UT4%3A%20Tomcat/Identificacion%20de%20archivos%20de%20configuracion%20Tomcat%20-%20Ivan%20Guijarro%20Verbo.pdf)*

## 1. Localización

El documento sitúa los archivos de configuración de Tomcat en:

```bash
/opt/tomcat/conf
```

Se centra en los archivos `server.xml`, `web.xml`, `tomcat-users.xml` y `context.xml`.

## 2. Función de los archivos

### `conf/server.xml`

Es el archivo de configuración principal y estructural de Tomcat. Define la arquitectura del servidor, cómo escucha las peticiones de red entrantes y cómo las enruta hacia las aplicaciones web alojadas.

Elementos configurables destacados:

- `<Server>`: elemento raíz; define el puerto de apagado (8005) y los listeners globales.
- `<Service>`: agrupa uno o más conectores con un único motor.
- `<Connector>`: define protocolos y puertos de red, tiempos de espera y límites de conexiones.
- `<Engine>`: procesa las peticiones recibidas por los conectores y las dirige al host correspondiente (Catalina).
- `<Host>`: representa un host virtual (por defecto, `localhost`); define la carpeta de despliegue y si las aplicaciones se despliegan automáticamente.
- `<Valve>`: interceptores para tareas como registrar accesos o filtrar IP.
- `<Realm>`: define la base de datos o mecanismo de autenticación de usuarios; suele enlazarse con `tomcat-users.xml`.

### `conf/web.xml`

Establece la configuración global y por defecto para las aplicaciones web de la instancia. Al desplegar una aplicación, Tomcat carga primero este archivo y después lo combina con el `WEB-INF/web.xml` propio de la aplicación.

Elementos configurables destacados:

- `<servlet>`: define servlets internos, como `DefaultServlet` (sirve archivos estáticos como HTML, CSS e imágenes) y `JspServlet` (compila páginas JSP).
- `<servlet-mapping>`: asocia extensiones o rutas URL a los servlets.
- `<session-config>`: configura parámetros globales de sesión, como el tiempo de expiración por inactividad.
- `<mime-mapping>`: relaciona extensiones con tipos MIME para las cabeceras HTTP.
- `<welcome-file-list>`: define los archivos de inicio que Tomcat busca al acceder a un directorio, por ejemplo `index.html`, `index.htm` e `index.jsp`.
- `<filter>` y `<filter-mapping>`: permiten definir filtros globales de seguridad o de codificación de caracteres.

### `conf/tomcat-users.xml`

Actúa como repositorio local de usuarios, contraseñas y roles. Su uso principal es gestionar el acceso a las aplicaciones administrativas integradas de Tomcat.

Elementos configurables destacados:

- `<role rolename="..."/>`: declara perfiles de permisos. El documento menciona `manager-gui` para la interfaz gráfica de Manager, `manager-script` para acceso mediante scripts o herramientas automatizadas y el acceso a la gestión de hosts virtuales.
- `<user username="..." password="..." roles="..."/>`: crea credenciales y asigna uno o varios roles separados por comas.

### `conf/context.xml`

Define la configuración de contexto por defecto que heredan las aplicaciones web ejecutadas en el servidor. Permite compartir recursos externos y comportamientos sin repetir la configuración en cada aplicación.

Elementos configurables destacados:

- `<Context>`: elemento raíz del contexto de la aplicación.
- `<WatchedResource>`: especifica archivos que Tomcat vigila; si cambian, la aplicación puede reiniciarse automáticamente.
- `<Resource>`: configura recursos gestionados mediante JNDI, como pools de conexiones a bases de datos o recursos de correo.
- `<Parameter>`: define parámetros de inicialización globales accesibles desde el código de las aplicaciones.
- `<Manager>`: permite personalizar el almacenamiento o la persistencia de sesiones HTTP entre reinicios.

## 3. Dependencias entre archivos

El mapa visual de la página 6 representa estas relaciones:

- `server.xml` define la arquitectura, los puertos y los hosts.
- Desde `server.xml`, la configuración de `<Realm>` se relaciona con `tomcat-users.xml`, que contiene roles y credenciales.
- `tomcat-users.xml` valida el acceso administrativo a las aplicaciones internas, como `/manager` y `/host-manager`.
- La configuración de `<Host>` y `appBase="webapps"` se relaciona con `context.xml`.
- `context.xml` aporta recursos y contexto, y vigila recursos mediante `<WatchedResource>`.
- `web.xml` proporciona la configuración base de servlets, MIME y sesiones; se combina con la configuración de cada aplicación desplegada.
- Las aplicaciones desplegadas se muestran como webapps, por ejemplo `mi-app`, con su propio `WEB-INF/web.xml`.

