### FRONTEND

#### Angular (Dave)
- Orientado a Componentes
- Es un Framework y no una librería por lo que estas "mas atado" a como se hacen las cosas.
- Cuenta con un Cli para crear nuevos componentes, lo cuál es muy práctico.
- Documentación confusa (el tutorial muestra una forma de hacer las cosas; las real Docs, otra)
- Cuenta con inyección de dependencias.
- Hacer requests a un server esta resuelto dentro del Framework
- Hay muchas "palabras" del dominio de Angular que pueden llegar a confundir a personas que no usaron el Framework antes.

#### Vue (Gaston)
**_Documentación:_**
Me costó seguir bastante los ejemplos, ya que a veces cambiaban radicalmente la complejidad, e integrarlo con material UI fue más díficil porque los mismos ejemplos no andaban a veces. 

**_SetUp:_**
La página oficial de [vue](vuejs.org) tiene un setup step-by-step, usé _yarn_ para instalarlo.
**_Uso:_**
Es orientado a componentes, tiene para hacer request de forma nativa, se puede alterar el estado global.
La lógica del componentes está separada del HTML (a diferencia de react), se puede separar el HTML, la lógica y el css. Tiene **_directivas_** que se declaran en el html e indica donde hace el binding ejecutando la lógica del componente.


#### Preact (Martin)
Es como React, la verdad que no encuentro una ventaja de usarlo por encima del otro.
Tiene librerías que comparte y librerías que no. Para hacer request pude usar axios o inclus redaxios (que es una versión light), pero material UI es solo para React, imposible usarlo en Preact. Tuve que usar material pelado y la documentación era floja.
Con lo cual no lo usaría por ahora ya que no tenemos ningún tipo de limitación.

### BACKEND
#### Node/Express (Dave)
- Tener un server corriendo es una pavada (como mucho, 5 lineas de código)
- Serialización incluida por default
- Agregar un nuevo endpoint es bastante simple
- Se uso mongoose para conectar con MongoDB.

#### Kotlin/Spring (Gastón)
**_SetUp_**:
Gracias a https://start.spring.io/, es fácil setupear una app inicial con las dependencias que vas a necesitar para la app, por ej: testing (Junit), una DB en memoria (h2) o de verdad, la parte Web Rest, integración con ORM’s Hibernate (o el de mongo) y JPA que te permite abstraerte de estos mismos, como también el lenguaje a elegir (java o kotlin), manejador de dependencias (maven, gradle); y lo más importante, que ya te lo genera con la estructura default.
**_Lenguaje_**:
La gran ventaja de Kotlin frente a Java, es que reduce significativamente el código boilerplate, no tiene Excepciones Chequeadas, tiene una sintaxis más limpia en sí, tiene otro soporte para hilos multi-thread con CoRoutines. Pero si todo esto no te convence, entonces siempre podés seguir escribiendo código java ya que es retro-compatible. 
**_Framework_**:
Spring-boot ofrece, inyección de dependencias, donde a mi juicio, evita en gran parte tener objetos acoplados entre sí y que puedan ser fácilmente intercambiables y testeables. 
También ofrece un juego de herramientas abstractas que resuelven problemas como por ejemplo, manejo de persistencia, crear una api-rest, procesos batch. Otra ventaja (o desventaja), es que a diferencia de otros frameworks, tiene más énfasis en la configuración que en la convención (configuration over convention), a pesar de que tiene defaults, todo es configurable, pero para personas que se inicien en un proyecto que ya está empezando puede ser bastante complejo de entrada.
Lo que no tiene es un manejo de migraciones de DB nativo.

#### Python/Django (Martin)
Crear la app es muy simple, se empieza con un comando que automáticamente arma varios archivos, entre ellos uno para la BD, otro para las rutas, y uno para levantar el server. 
Permite elegir la base de datos (yo voy a usar SQLite así que no tengo que hacer nada en este caso) y cambiar las settings generales en el mismo archivo así que esta todo bien concentrado. Yo solo cambie el LANGUAGE_CODE y el TIME_ZONE.
Permite crear migraciones a partir del modelo, en vez de escribir al modelo en base a las migraciones. Acá se empieza a ver mas el punto de acople cuando agregas primary keys, unique fields, not nulls, etc.
Tiene resuelta la creación de usuarios admin para el proyecto, que permite manejar la creación de los modelos desde vistas propias de Django. Puede que nos sirva en este caso ya que no va a ser necesaria demasiada personalización de la plataforma de admin. La autenticación viene incluida en el framework propio de Django.

### DDBB
#### Mongo (Dave)
- Orientada a Documentos

#### SQLite (Martin)
La BD vive en un archivo ahí suelto en tu proyecto, tranquilamente se puede subir y hacer que la app lo consuma.Igualmente aún no investigue cómo hacerlo.
Después es SQL común para hacer las queries, tiene un cliente oficial por si queremos usarlo: https://sqlitebrowser.org/

#### Redis
Inserte su opinión…

#### PostgreSQL (Gaston)
Inserte su opinión…

### HOSTING
#### Heroku
Inserte su opinión…

#### AWS
Inserte su opinión…

#### Google Cloud
Inserte su opinión…

#### Netlify
Inserte su opinión…