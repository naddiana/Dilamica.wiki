Welcome to the Dilámica wiki!

Welcome to the  Dilámica_demo_springBoot wiki!

Resumen del proyecto
Dilámica Demo es un proyecto fullstack que combina Spring Boot y React para crear una aplicación que gestiona una base de datos de cursos y películas. La aplicación permite realizar operaciones CRUD (Crear, Leer, Actualizar, Eliminar) en una variedad de cursos y películas, proporcionando a los usuarios una experiencia interactiva y atractiva.

Características principales
-Gestión de Cursos y Películas: Los usuarios pueden agregar nuevos cursos y películas, ver detalles de cursos y películas existentes, actualizar la información y eliminar cursos o películas de la base de datos.

-Interfaz Amigable: La interfaz de usuario ha sido diseñada para ser intuitiva y fácil de usar, permitiendo a los usuarios navegar sin problemas por la aplicación.

-Spring Boot Backend: La parte del servidor del proyecto está desarrollada en Spring Boot, un marco de trabajo de Java que facilita la creación de aplicaciones Java basadas en Spring.

-Frontend React: El frontend de la aplicación está construido con React, una biblioteca de JavaScript para construir interfaces de usuario interactivas.

SpringBoot
Modelo (Model): Representa la estructura de datos de la aplicación. Contiene las clases que definen los objetos y sus relaciones. Por ejemplo, en una aplicación de películas, el modelo podría incluir una clase Movie que tiene propiedades como título, director, género, etc.

Repositorio (Repository): Proporciona una interfaz para interactuar con la base de datos. Contiene métodos para realizar operaciones de lectura y escritura en la base de datos. Por ejemplo, en el contexto de las películas, el repositorio podría tener métodos para buscar, crear, actualizar y eliminar películas en la base de datos.

Servicio (Service): Contiene la lógica de negocio de la aplicación. Se encarga de procesar y manipular los datos según sea necesario antes de interactuar con el repositorio. En el caso de una aplicación de películas, el servicio podría tener métodos para validar datos, aplicar lógica de negocio específica y coordinar las operaciones entre diferentes partes de la aplicación.

Controlador (Controller): Gestiona las solicitudes HTTP y actúa como intermediario entre el frontend y el backend de la aplicación. Se encarga de enrutar las peticiones entrantes a los métodos apropiados en el servicio y luego envía la respuesta de vuelta al cliente. Por ejemplo, en una aplicación de películas, el controlador podría tener métodos para manejar las peticiones de listar películas, ver detalles de una película, crear una nueva película, etc.

Controlador REST (RestController): Es una variante del controlador que está específicamente diseñada para construir APIs RESTful. Devuelve directamente objetos como JSON o XML en lugar de generar vistas. Esto es útil cuando se construyen servicios web que se comunican principalmente con aplicaciones frontend o móviles.

Cada uno de estos componentes cumple un papel crucial en el diseño de una aplicación Spring Boot y contribuye a la creación de un sistema bien organizado y escalable.

H2 Console
H2 Console es una interfaz web proporcionada por la base de datos H2 Database. H2 es un sistema de gestión de bases de datos relacional (RDBMS) escrito en Java. La consola H2 proporciona una interfaz gráfica que permite interactuar y administrar la base de datos H2 a través del navegador web.

Cuando estás desarrollando una aplicación que utiliza H2 Database, puedes acceder a la consola H2 para realizar diversas tareas, como:

-Exploración de la base de datos: Puedes ver las tablas, índices y otros objetos de la base de datos.

-Ejecución de consultas SQL: Puedes ejecutar consultas SQL directamente desde la consola para realizar operaciones en la base de datos.

-Modificación de datos: Puedes insertar, actualizar o eliminar registros directamente desde la consola.

-Configuración de la base de datos: Puedes ajustar la configuración de la base de datos y ver estadísticas y otra información relevante.

imagen

application.properties
imagen

pomp.xml
imagen

Postman
getAllMovies
imagen

getMovieById
imagen

deleteMovieById
imagen

createMovie
imagen

upDateMovie
imagen

createMovies
imagen