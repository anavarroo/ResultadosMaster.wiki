# 1. Guía de instalación para un despliegue Local.
   
## 1.1 Configuración por defecto. 

1. Escribe en la terminal el comando `git clone https://github.com/anavarroo/ResultadosMaster.git`
2. Comprueba que tienes todas las versiones correctas de [Entorno](https://github.com/anavarroo/GestionGenericaP/wiki/Punto-de-vista-Tecnico#--requisitos-del-sistema)
3. Escribe en la terminal el comando `mvn clean verify -DskipTest` para entrar en cada carpeta y construit la aplicación.
4. Despues ejecuta `mvn spring-boot:run` para entrar en cada carpeta y iniciar la aplicación.

## 1.2 Usando Docker Compose.

1. Escribe en la terminal el comando `git clone https://github.com/anavarroo/ResultadosMaster.git`
2. Escribe en la terminal el comando `mvn clean package -DskipTest` para limpiar la aplicación.
3. Escibe `docker-compose up` para iniciar la aplicación.

# 2. Como usar la aplicación

Al iniciar la aplicación, se presentará una pantalla de autenticación o registro donde constan dos opciones para la identificación del usuario: 
- Login mediante cuenta de Google, el cual te permitirá no tener que registrarte introduciendo todos tus datos. 
- Login/Registro habitual. Para identificarte de esta forma, el usuario deberá registrarse. Se solicitará al usuario ingresar datos como su nombre, apellidos, correo electrónico y contraseña. Posteriormente, si el registro es exitoso se redirigirá al usuario a la pantalla de Login, donde deberá introducir los datos que se piden previamente introducidos en el registro. 

Una vez completada la identificación correctamente, se redirigirá al usuario a la pantalla de inicio donde hay una pequeña descripción de la liga sobre la que esta hecha la aplicación. 


## - Consultar resultados

Para consultar los resultados de cualquier torneo que haya realizado esta liga, el usuario deberá seleccionar en este orden los siguientes campos: 

- Año del que quiere ver los torneos jugados.
- Una vez escogido el año, aparecerán debajo un Scroll con todos los torneos disponibles de ese año con información relevantes sobre ellos como Fecha, Nombre del torneo y Ubicación.
- Una vez localizado el torneo, clicar sobre el y automáticamente aparecerán todos los partidos de ese torneo con información como: Ronda, Fecha y Hora, Pareja 1, Pareja 2 y Resultado. 


## - Consultar ranking 

Este ranking esta actualizado al Top 50 tanto masculino como femenino de la liga de A1 Padel.

Para consultarlo, el usuario deberá acceder a el clicando en la opción Ranking del menú superior. Una vez ahí, por defecto aparecerán el ranking de los jugadores masculinos con información como Nombre y Apellidos, Nacionalidad, Ranking y numero de Puntos. Si desea consultar el ranking femenino solo tendrá que seleccionarlo en el menú desplegable.

