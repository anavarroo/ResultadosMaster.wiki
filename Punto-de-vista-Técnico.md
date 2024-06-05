En esta pagina explico de una manera mas detallada todos los detalles técnicos del proyecto. 

*** 
# 1. Arquitectura

![image](https://github.com/anavarroo/ResultadosMaster/assets/117681310/5cb240a3-4aa8-41e6-93f7-89a484ad091b)


## 1.1 Microservicios.
### - API Gateway.
- **Artefacto:** api-gateway
- **Descripción:** API Gateway para el correcto enrrutamiento de los microservicios.
- **Dependencias:**
  - Spring Cloud Starter Gateway
  - Spring Boot DevTools
  - Spring Boot Configuration Processor
  - Project Lombok
  - Spring Boot Starter Test
  - Spring Cloud Starter Netflix Eureka Client
  - jjwt-api
  - jjwt-impl
  - jjwt-jackson
  - Spring Boot Starter Webflux

**Configuración de `RestTemplate` en `AppConfig`**

En el archivo `AppConfig`, se define un bean de `RestTemplate`. Este bean se utiliza para realizar solicitudes HTTP desde el API Gateway a los microservicios detrás de él.

**Filtro de autenticación en `AuthenticationFilter`**

El filtro `AuthenticationFilter` se encarga de la autenticación de las solicitudes entrantes.
- Extiende la clase `AbstractGatewayFilterFactory`, que es una clase base para la creación de filtros personalizados en Spring Cloud Gateway.
- El método `apply()` implementa la lógica de filtrado. Verifica si la solicitud entrante está asegurada y si contiene un token de autorización en la cabecera.
- Si la solicitud está asegurada y no contiene un token de autorización, se lanza una excepción indicando que falta el encabezado de autorización.
- Luego, el filtro valida el token JWT utilizando el objeto `JwtUtil`. Si el token no es válido, se lanza una excepción indicando acceso no autorizado.
- Finalmente, el filtro llama a `chain.filter(exchange)` para pasar la solicitud al siguiente filtro en la cadena de filtros.

**Validación de rutas en `RouteValidator`**

La clase `RouteValidator` define una lista de rutas que no requieren autenticación. Estas rutas son accesibles públicamente y no necesitan un token de autorización.
- El predicado `isSecured` se utiliza para verificar si una solicitud necesita autenticación o no. Si la ruta de la solicitud coincide con alguna de las rutas públicas definidas, se considera no asegurada y no se aplica el filtro de autenticación.

**Utilidad JWT en `JwtUtil`**

`JwtUtil` proporciona métodos para validar tokens JWT.
- El método `validateToken` se encarga de validar un token JWT utilizando la clave secreta definida en `SECRET`.
- La clave secreta se obtiene utilizando el método `getSignKey()` que decodifica la clave en formato Base64.

**Configuración de rutas en el archivo `application.yml`**

En el archivo de configuración `application.yml`, se definen las rutas y los microservicios correspondientes a las que se redirigirán las solicitudes.
- Cada ruta está asociada a un microservicio específico, y se especifica el filtro de autenticación `AuthenticationFilter` para las rutas que requieren autenticación JWT.

### - Discovery-Server (Eureka).
- **Artefacto:** discovery-server
- **Descripción:** Servidor de descubrimiento de servicios y balanceador de carga(Eureka Server).
- **Dependencias:**
  - Spring Cloud Starter Netflix Eureka Server
  - Spring Boot DevTools
  - Spring Boot Configuration Processor
  - Project Lombok
  - Spring Boot Starter Test

**Servidor de Descubrimiento Eureka**
El servidor de descubrimiento Eureka es una parte fundamental de la arquitectura de microservicios. Permite a los microservicios registrarse y descubrir otros servicios en el entorno.

**Clase principal `DiscoveryServerApplication`**

En la clase `DiscoveryServerApplication`, se configura y arranca el servidor de descubrimiento Eureka.
- `@SpringBootApplication`: Anota la clase como una aplicación Spring Boot.
- `@EnableEurekaServer`: Habilita el servidor de descubrimiento Eureka en esta aplicación.

**Método `main()`**

El método `main()` inicia la aplicación Spring Boot, lo que inicia el servidor de descubrimiento Eureka.

**Configuración en el archivo `application.properties`**

En el archivo de configuración `application.properties`, se especifican las configuraciones relacionadas con el servidor de descubrimiento Eureka.
- `spring.application.name=discovery-server`: Establece el nombre de la aplicación como "discovery-server".
- `eureka.client.register-with-eureka: false`: Indica que este servidor de descubrimiento no se registrará con otro servidor de descubrimiento.
- `eureka.client.fetch-registry: false`: Indica que este servidor de descubrimiento no recuperará registros de otros servidores de descubrimiento.
- `server.port: 8761`: Especifica el puerto en el que se ejecutará el servidor de descubrimiento Eureka.

Estas configuraciones definen el comportamiento y la funcionalidad del servidor de descubrimiento Eureka.

### **- Ranking-Service**
- **Artefacto:** ranking-service
- **Descripción:** Servicio para gestionar el ranking de jugadores, proporcionando endpoints para obtener todos los jugadores y filtrarlos por género.
- **Dependencias:**
  - Spring Boot Starter Web
  - Spring Data JPA
  - Spring Boot DevTools
  - Project Lombok
  - Spring Cloud Starter Netflix Eureka Client

**Configuración de la base de datos en `application.properties`**

En el archivo de configuración `application.properties`, se establece la conexión a la base de datos, ya sea desplegada en Azure o utilizando una imagen de Docker.

**Controlador de Jugadores en `JugadorController`**

El controlador `JugadorController` maneja las solicitudes HTTP relacionadas con los jugadores.
- Proporciona endpoints para obtener todos los jugadores y filtrarlos por género.
- Las respuestas se devuelven como ResponseEntity con la lista de jugadores o un código de error en caso de fallo.

**Entidad Jugador en `Jugador`**

La clase `Jugador` define la estructura de los jugadores en el sistema de ranking.
- Contiene atributos como nombre, apellidos, número de ranking, puntos, URL de imagen y URL de bandera.

**Repositorio JPA en `JugadorRepositoryI`**

La interfaz `JugadorRepositoryI` extiende JpaRepository para realizar operaciones de base de datos relacionadas con la entidad Jugador.
- Incluye un método personalizado para buscar jugadores por género.

**Servicio de Jugadores en `JugadorService` y `JugadorServiceImpl`**

`JugadorService` declara métodos para obtener todos los jugadores y filtrarlos por género.
- `JugadorServiceImpl` implementa `JugadorService` y utiliza `JugadorRepositoryI` para interactuar con la base de datos y proporcionar la lógica de negocio.

**Configuración del registro en el servidor Eureka**

Se configura el registro en un servidor Eureka para el descubrimiento de servicios, estableciendo la URL del servidor Eureka en `eureka.client.serviceUrl.defaultZone`.

Este servicio proporciona una API REST para gestionar jugadores en un sistema de ranking, facilitando operaciones como la obtención de todos los jugadores y el filtrado por género.

### - **Register-Service.**
- **Artefacto:** register-service
- **Descripción:** Microservicio de registro y login.
- **Dependencias:**
  - Spring Boot Starter Data JPA
  - Spring Boot Starter Security
  - Spring Boot Starter Validation
  - Spring Boot Starter Web
  - Spring Boot DevTools
  - MySQL Connector J
  - Project Lombok
  - Spring Boot Starter Test
  - Spring Security Test
  - Spring Cloud Starter Netflix Eureka Client
  - jjwt-api
  - jjwt-impl
  - jjwt-jackson
  - dev.samstevens.totp
  - jacoco-maven-plugin

**Modelos de Persistencia**

**User**
- **Propósito**: Representa los datos de un usuario en el sistema.
- **Atributos**:
  - `id`: Identificador único del usuario.
  - `nombre`, `apellidos`, `edad`: Detalles personales del usuario.
  - `correo`: Correo electrónico del usuario (único).
  - `direccion`, `telefono`: Datos de contacto del usuario.
  - `contrasena`: Contraseña del usuario.
  - `estado`: Estado de aprobación del registro.
  - `role`: Rol del usuario.
  - `mfaEnabled`: Indica si la autenticación de doble factor está habilitada.
  - `secret`: Clave secreta para la autenticación de doble factor.
  - `createDate`, `editionDate`: Fechas de creación y edición del usuario.

**UserDtoRegister**
- **Propósito**: DTO para registrar nuevos usuarios.
- **Atributos**:
  - `nombre`, `apellidos`, `correo`: Detalles personales y correo electrónico del usuario.
  - `mfaEnabled`, `secret`: Configuración de autenticación de doble factor.

**UserDto**
- **Propósito**: DTO para representar los datos del usuario.
- **Atributos**: Similar a UserDtoRegister, incluyendo detalles personales, contacto, configuración de doble factor, y secreto.


**Manejo de Excepciones**

**CustomExceptionHandler**
- **Propósito**: Maneja las excepciones personalizadas lanzadas en la aplicación.
- **Excepciones Manejadas**:
  - `UsernameNotFoundException`: Maneja la excepción cuando no se encuentra un usuario.
  - `UsuarioNoHabilitadoExeption`: Maneja la excepción cuando un usuario no está habilitado.

**Configuración y Cliente HTTP**

**AppConfig**
- **Propósito**: Configura beans necesarios para la aplicación.
- **Beans**:
  - `restTemplate`: Configura un bean RestTemplate para realizar solicitudes HTTP.

**Clase `AuthResponse`**
- **Objetivo**: Representa una respuesta de autenticación.
- **Atributos**:
  - `token`: El token de autenticación generado.

**Clase `LoginRequest`**
- **Objetivo**: Representa una solicitud de inicio de sesión.
- **Atributos**:
  - `correo`: El nombre de usuario o correo electrónico proporcionado en la solicitud de inicio de sesión.
  - `contrasena`: La contraseña proporcionada en la solicitud de inicio de sesión.

**Clase `RegisterRequest`**
- **Objetivo**: Representa una solicitud de registro enviada por el usuario.
- **Atributos**:
  - `nombre`: El nombre proporcionado en la solicitud de registro.
  - `apellidos`: Los apellidos proporcionados en la solicitud de registro.
  - `correo`: El correo electrónico proporcionado en la solicitud de registro.
  - `contrasena`: La contraseña proporcionada en la solicitud de registro.

**Clase** `JWTAuthenticationFilter`
- **Objetivo**: Filtro para autenticación basada en JWT. Extrae el token del encabezado de autorización, valida el token y establece la autenticación en el contexto de seguridad.

**Clase `AuthServiceImpl`**
- **Objetivo**: Implementación del servicio de autenticación.

**Clase `JWTServiceImpl`**
- **Objetivo**: Implementación del servicio para la gestión de tokens JWT.

**Clase `AuthController`**
- **Objetivo**: Controlador para la gestión de autenticación.


### - Resultados-Service
- **Artefacto**: resultados-service
- **Descripción**: Proporciona una API para gestionar información sobre partidos y torneos.
- **Dependencias**:
  - Spring Boot Starter Data JPA
  - Spring Boot Starter Web
  - Spring Boot DevTools
  - MySQL Connector/J
  - Project Lombok
  - Spring Boot Starter Test
  - Spring Cloud Starter Netflix Eureka Client
  - JUnit Jupiter Engine
  - Mockito Core

**Entidades JPA para Partidos y Torneos**

**Partido.java**:Define la entidad JPA para representar los datos de un partido.
Anotada con @Entity y @Table para mapearla a una tabla en la base de datos.
Incluye campos como ronda, fecha_hora, pareja_1, pareja_2, y resultado.

**Torneo.java**:Define la entidad JPA para representar los datos de un torneo.

Anotada con @Entity y @Table para mapearla a una tabla en la base de datos.
Incluye campos como ciudad, tipo, y fechatorneo.

**Repositorios JPA para Partidos y Torneos**

**PartidoRepositoryI.java:** Interfaz que define métodos para acceder a los datos de los partidos en la base de datos. Extiende JpaRepository y proporciona métodos como findAll() y findByTorneoId().

**TorneoRepositoryI.java:** Interfaz que define métodos para acceder a los datos de los torneos en la base de datos.Extiende JpaRepository.

**Servicios para Partidos y Torneos**

**PartidoService.java:** Define métodos para la lógica de negocio relacionada con los partidos.
- Métodos como gettAllPartidos() y getPartidosByTorneo(Long torneoId).
**TorneoService.java:** Define métodos para la lógica de negocio relacionada con los torneos.
- Métodos como getAllTorneos() y getTorneosByYear(int year).

**Implementaciones de Servicios**

**PartidoServiceImp.java:** Implementación de PartidoService que maneja la lógica de negocio para los partidos.

Utiliza el repositorio PartidoRepositoryI para acceder y manipular los datos.
TorneoServiceImp.java: Implementación de TorneoService que maneja la lógica de negocio para los torneos.

Utiliza el repositorio TorneoRepositoryI para acceder y manipular los datos.
Este conjunto de archivos forma un sistema Java/Spring Boot que ofrece una API para administrar información sobre partidos y torneos, utilizando una base de datos relacional a través de JPA y Spring Data.

## 1.2 Bases de Datos
### - Modelos

Para almacenar todo los datos que me proporciona el script de Scraping hecho con Python, he creado 3 bases de datos MySQL las cuales son: 

- ResultadosMaster: En esta BBDD almaceno todos los torneos que se han jugado en esta liga de pádel y también todos los partidos de estos torneos. Consta de 2 tablas que son: 

![image](https://github.com/anavarroo/ResultadosMaster/assets/117681310/a5ddbd6c-acbd-4834-86f0-e6e8ad2a15c8)

![image](https://github.com/anavarroo/ResultadosMaster/assets/117681310/3b9289f3-595a-4f87-bf99-6e3f2eb3e94e)

- Top50Players BBDD: En esta BBDD almaceno el top 50 de jugadores de ambos géneros con más puntuación de esta liga. Esta BBDD consta de 1 sola tabla: 

![image](https://github.com/anavarroo/ResultadosMaster/assets/117681310/0bcc1e36-b430-4b56-bea7-453e5b12d5a4)


- Usuarios BBDD: Como su nombre indica, en esta BBDD almaceno todos los usuarios de la aplicación. Consta de 1 sola tabla: 

![image](https://github.com/anavarroo/ResultadosMaster/assets/117681310/2decdad6-30c0-48aa-8299-cf71d1de9bac)


### - Web Scraping

Para conseguir todos los datos necesarios para este proyecto, he creado un par de Scripts de Web Scraping con Python. Uno para la obtención de todos los resultados y partidos de esta liga y otro para el ranking 50 de ambos géneros. 

Aquí hay una breve explicación de estos Scripts: 

Ambos scripts son herramientas de extracción y procesamiento de datos que utilizan diferentes técnicas para obtener información específica de sitios web y almacenarla en una base de datos MySQL. Aunque tienen objetivos diferentes, comparten el uso de bibliotecas como mysql.connector para interactuar con la base de datos, BeautifulSoup para analizar el HTML de las páginas web y requests para realizar solicitudes HTTP.

El primer script se enfoca en la extracción de datos de torneos de pádel desde un sitio web específico. Utiliza la biblioteca BeautifulSoup para analizar el HTML de la página pagina web de A1 Padel, extraer información como la ubicación, el tipo de torneo y los datos de los partidos, y luego insertar estos datos en mi base de datos MySQL utilizando mysql.connector. También utiliza la biblioteca requests para realizar solicitudes HTTP a las páginas web de los torneos.

Por otro lado, el segundo script se centra en extraer datos de clasificaciones de jugadores de pádel de la página web de A1 Padel y almacenarlos en una base de datos MySQL. Utiliza la biblioteca Selenium para interactuar con la página web y obtener datos dinámicos que no están presentes en el HTML estático. Luego, utiliza BeautifulSoup para analizar el HTML de las páginas web de las clasificaciones, extraer información como el nombre del jugador, su ranking y puntos, así como las URLs de las imágenes del jugador y la bandera de su país. Finalmente, utilizo mysql.connector para insertar estos datos en la base de datos MySQL.


## 1.3 Spring Security.

Para asegurar la seguridad de la aplicación, implementamos Spring Security con JWT. Este apartado consta con métodos como: 

**Generar Token JWT**

- **Descripción:** Genera un token JWT para el usuario proporcionado.
- **Método:** `getToken`
- **Parámetros:**
    - `user` - Detalles del usuario.
- **Respuesta:**
    - Tipo: `String`
    - Descripción: Token JWT generado.

**Verificar Validez del Token**

- **Descripción:** Verifica si un token JWT es válido para los detalles del usuario proporcionados.
- **Método:** `isTokenValid`
- **Parámetros:**
    - `token` - Token JWT a verificar.
    - `userDetails` - Detalles del usuario.
- **Respuesta:**
    - Tipo: `boolean`
    - Descripción: `true` si el token es válido, `false` en caso contrario.

**Obtener Clave de Firma**

- **Descripción:** Obtiene la clave utilizada para firmar los tokens JWT.
- **Método:** `getKey`
- **Respuesta:**
    - Tipo: `Key`
    - Descripción: Clave de firma.

## 1.4 Testing.

![image](https://github.com/anavarroo/ResultadosMaster/assets/117681310/50a60591-6c98-4768-80ca-b3550e4e1584)

Para tener un código que cubra todos los casos de uso posibles, desarrollamos test unitarios con las librerías que nos proporciona JUNIT. Creamos test en los servicios funcionales, como son principalmente Ranking-Service, Register-Service y Resultados-Service. 

## 1.5 GitFlow.

![image](https://github.com/anavarroo/ResultadosMaster/assets/117681310/65b562d8-59f5-40b1-a637-c908b4db59f3)

Para el correcto control de versiones en el desarrollo de este proyecto, he seguido el modelo de creación de ramas GitFlow. Creando mi rama de desarrollo (feature-alberto), rama Develop, rama Release y por ultimo rama Main.

## 1.6 Requisitos del sistema.

- **Java:** Se requiere Java 17 o superior.
- **Maven:** Se requiere Apache Maven 3.9.6 o superior para la gestión de dependencias y la compilación del proyecto.
- **MySQL:** Se necesita un servidor de base de datos MySQL para el almacenamiento de datos.


*** 

# 2. Automatización. 

Para facilitar el desarrollo, el testeo y la implementación continua de nuevas funcionalidades he hecho uso de Docker, GitHub Actions y Azure Functions. Todas estas herramientas las explico en los próximos apartados.

## 2.1 Dockerizacion.
**- Docker Compose**
[Ver archivo docker-compose.yml](https://github.com/anavarroo/ResultadosMaster/blob/main/docker-compose.yml)
- `version`: '3.3'. Este indica la versión de Docker Compose que se utilizará para interpretar el archivo. En este caso, se está utilizando la versión 3.3 de Docker Compose.
- `services`:
  Aquí comienza la sección donde se definen los servicios que se ejecutarán como contenedores Docker.
- `register-service`:
  Contenedor del servicio de registro y login de la aplicación.
- `ranking-service`:
  Contenedor del servicio de ranking de la aplicación.
- `resultados-service`:
  Contenedor del servicio de ranking de la aplicación.
- `api-gateway`:
  Contenedor del servico de la api-gateway para redirigor a los otros servicios.
- `discovery-server`:
  Contenedor del servicio de eureka para balancear la carga de los servicios.
- `networks`:
  Red específica definida para los contenedores.

**- Posibles Problemas implementándolos**
1. Puerto en uso:
   - Asegúrate de que ningún otro programa esté utilizando el puerto especificado.
   - Si el problema persiste, considera cambiar el puerto a uno diferente.
2. Problemas de Conexión del Microservicio a la Base de Datos:
   - Verifica que todos los atributos necesarios estén configurados correctamente para la conexión a la base de datos.
   - Confirma que tanto el DATABASE_USERNAME como el DATABASE_PASSWORD coincidan con las credenciales configuradas en la base de datos.
   - Aunque un microservicio no se comunique directamente con la base de datos, es necesario proporcionar la misma configuración en el archivo docker-compose.yml.
3. Problemas de Comunicación entre el Cliente y el Servidor:
   - Asegúrate de que las rutas estén correctamente configuradas en tu controlador.
   - Verifica que al levantar los contenedores, cada uno de ellos utilice el archivo .jar correspondiente.
4. Problemas de Recursos Insuficientes:
   - Si los contenedores se detienen inesperadamente, verifica si hay suficientes recursos asignados a Docker. Puedes ajustar la asignación de recursos en la configuración de Docker Desktop.
   - También puedes ejecutar el comando ``docker system prune -a`` para eliminar todos los datos antiguos y que no haya ningún posible conflicto con los actuales.
5. Errores de Compilación:
   - Si encuentras errores de compilación al construir las imágenes Docker, verifica que todas las dependencias estén correctamente configuradas y que el código esté actualizado. Ejecuta mvn clean install para asegurarte de que todas las dependencias se resuelvan correctamente.

## 2.2 Github Actions. 

![image](https://github.com/anavarroo/ResultadosMaster/assets/117681310/f259671b-94ec-4056-a3d9-e54cf05ac33a)

### - Creación del workflow. 
[Mi workflow](https://github.com/anavarroo/ResultadosMaster/blob/main/.github/workflows/main.yml)

- Crea en la raíz del proyecto una carpeta `.github` y dentro una carpeta `workflows`.
- Dentro de esta carpeta podrás definir los workflows que necesites. Puedes definir tantos como funciones quieras automatizar. La extensión de este archivo es `.yml`.

### - Ajuste en GitHub

- Podrás ver tu workflow ejecutarse en la pestaña de `Actions` que hay en tu repositorio de GitHub.
- Para definir usuarios y contraseñas, dirígete a la pestaña `Settings` del repositorio. Dentro de esta, abre `Secrets and Variables` y pulsa en `Actions`. Ahí podrás definir tus usuarios y contraseñas para no hardcodearlos en el código.

### - Explicación del archivo workflow

El archivo de workflow en GitHub Actions (normalmente con extensión `.yml`) es donde defines las acciones que deseas automatizar en tu repositorio. Aquí hay una explicación de los elementos clave que puedes incluir en este archivo:

- **Nombre del archivo:** Normalmente se encuentra en la ruta `.github/workflows` en tu repositorio y tiene una extensión `.yml`.
  
- **Eventos de activación:** Puedes especificar cuándo quieres que se active el workflow, como un push a una rama específica, la creación de una nueva versión, etc.

- **Jobs:** Un workflow puede contener uno o más "jobs", que son unidades de trabajo independientes. Cada job se ejecuta en un entorno separado y puede contener una serie de pasos para realizar tareas específicas.

- **Pasos (steps):** Cada job está compuesto por una serie de pasos, que son las acciones individuales que se realizan durante la ejecución del job. Estos pasos pueden incluir la compilación del código, la ejecución de pruebas, el despliegue de la aplicación, entre otros.

- **Acciones (actions):** Puedes utilizar acciones predefinidas de GitHub o acciones personalizadas para realizar tareas específicas en tus pasos. Estas acciones son unidades reutilizables de código que se pueden utilizar en tus workflows.

- **Variables de entorno y secretos:** Puedes definir variables de entorno y secretos que se pueden utilizar en tu workflow para almacenar información sensible, como contraseñas o tokens de acceso.

- **Flujo de ejecución:** Cuando se activa un evento que desencadena el workflow, GitHub Actions ejecuta los jobs y pasos definidos en el archivo de workflow de acuerdo con las especificaciones que has proporcionado.

- **Registro de ejecución:** Después de que se complete la ejecución del workflow, puedes revisar el registro de ejecución para ver el resultado de cada paso y diagnosticar cualquier problema que pueda haber ocurrido.

## 2.3 Azure Functions.

![image](https://github.com/anavarroo/ResultadosMaster/assets/117681310/f203c82b-37b3-4701-86b3-1253816db5b4)

Azure Functions es un servicio de computación sin servidor que te permite ejecutar pequeños fragmentos de código (funciones) en la nube sin tener que gestionar la infraestructura subyacente. Las funciones se pueden desencadenar por eventos como solicitudes HTTP, mensajes en colas, cambios en bases de datos, y más.

Dentro de este servicio, hay diferentes tipos de funciones. Para mi proyecto, he hecho uso de dos HTTP Trigger. Esta función es un tipo de desencadenador que permite que una función se ejecute en respuesta a una solicitud HTTP. Esto es útil cuando deseas que tu función actúe como un endpoint web o en mi caso, scrapear los datos de una URL cada cierto tiempo.

Mi función se ejecuta todos los lunes a las 15:00 ya que ese día a esa hora, las finales del torneo anterior ya se habrán realizado y estarán los datos disponibles en la web oficial de A1Padel. 



*** 

# 3. Despliegue en Azure.

## 3.1 Recursos.

### - Creación de recursos

1. **Servidor MySQL**
2. **Maquina Virtual**
3. **Cluster** (Si se va a utilizar Kubernetes para el despliegue)
4. **Azure Functions**

### - Configuración de recursos

 - **Servidor MySql:** entra en `redes` y activa `Reglas del fireware` y modifícalas según tus preferencias, introduce almenos la ip de la maquina virtual.
 - **Maquina Virtual:** En `Redes/Configuración de red` crea `ACL del puerto/Regla de puerto de entrada` y añade reglas por cada puerto que vas a usar en tu proyecto.
 - **Cluster:** Pulsa `Conectar` y sigue los pasos que pone en el menú que se desplegará con los comandos necesarios.
- **Azure Functions:** 

## 3.2 Kubernetes.

1. Creo una carpeta `manifest` en la raíz del proyecto dentro de la maquina virtual.
2. Dentro de ella creo dos archivos:
 - microdeployment.yaml: este archivo servirá para desplegar tus servicios. Aquí tienes un ejemplo, [microdeployment.yaml](https://github.com/anavarroo/ResultadosMaster/blob/main/microdeployment.yaml).
 - microservice.yaml: este archivo servirá para hacer públicos tus servicios y que se pueda acceder a ellos. Aquí tienes un ejemplo, [microservice.yaml](https://github.com/anavarroo/ResultadosMaster/blob/main/microservices.yaml).
3. Entra en el Putty y realiza los siguientes comandos:
 - `kubectl create ns (nombre del espacio)`: para crear un namespace
 - `kubectl apply -f microdeployment.yaml -n (nombre del espacio)`: para levantar los despliegues
 - `kubectl apply -f microservice.yaml -n (nombre del espacio)`: para levantar el servicio que hace publico los despliegues

 **Otros comandos utiles:**
 - `kubectl get namespace`: para ver los namespace disponibles
 - `kubectl get deployments -n (nombre del espacio)`: para mostrar los despliegues
 - `kubectl get services -n (nombre del espacio)`: para mostrar los servicios
 - `kubectl delete deployment -n (nombre del espacio)`: para eliminar el despliegue
 - `kubectl delete service -n (nombre del espacio)`: para eliminar el servicio
 - `kubectl describe service (tag dado al service.yaml) -n (nombre del espacio)`: para mostrar información de los servicios
 - `kubectl get pod - n (nombre del espacio)`: muestra la información de un pod
 - `kubectl logs -n (nombre del espacio) (nombre del pod) (nombre del servicio)`: muestra los logs del servicio

