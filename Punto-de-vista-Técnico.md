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

### **- Servicio de Ranking de Jugadores**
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

### - Register-Service.
### - Resultados-Service

## 1.2 Bases de Datos
### - Modelos
### - Web Scraping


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

Para tener un código que cubra todos los casos de uso posibles, desarrollamos test unitarios con las librerías que nos proporciona JUNIT. Creamos test en los servicios funcionales, como son principalmente Ranking-Service, Register-Service y Resultados-Service. 

## 1.5 GitFlow.

Para el correcto control de versiones en el desarrollo de este proyecto, he seguido el modelo de creación de ramas GitFlow. Creando mi rama de desarrollo (feature-alberto), rama Develop, rama Release y por ultimo rama Main.

## 1.6 Requisitos del sistema.

- **Java:** Se requiere Java 17 o superior.
- **Maven:** Se requiere Apache Maven 3.9.6 o superior para la gestión de dependencias y la compilación del proyecto.
- **MySQL:** Se necesita un servidor de base de datos MySQL para el almacenamiento de datos.


# 2. Automatización. 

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

# 4. Diagramas. 
## 4.1 Diagrama de casos de uso.
## 4.2 Diagrama de clases.
## 4.3 Diagrama Entidad-Relación.
## 4.4 Diagrama de Componentes.
## 4.5 Casos de prueba.