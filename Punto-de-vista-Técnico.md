# 1. Arquitectura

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

### - Register-Service.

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



### - Resultados-Service
### - Ranking-Service.
## 1.4 Bases de Datos
### - Modelos
### - Web Scraping
## 1.3 Spring Security.
## 1.4 Testing.
## 1.5 Requisitos del sistema.

# 2. Dockerizacion.
- Docker Compose

# 3. Automatización. 
## 3.1 Github Actions. 
## 3.2 Azure Functions.

# 4. Despliegue en Azure.
## 4.1 Recursos.
## 4.2 Kubernetes.

# 5. Diagramas. 
## 5.1 Diagrama de casos de uso.
## 5.2 Diagrama de clases.
## 5.3 Diagrama Entidad-Relación.
## 5.4 Diagrama de Componentes.
## 5.5 Casos de prueba.