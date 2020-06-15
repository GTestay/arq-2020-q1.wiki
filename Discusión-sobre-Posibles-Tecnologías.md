### FRONTEND

#### Angular (Dave)
Es un Framework orientado a componentes que permite inyección de dependencias. Al no ser una librería, estas "atado" a como se hacen las cosas (Convention over Configuration). Cuenta con un CLI para crear nuevos componentes, lo cuál es muy práctico. Me encontré con muchas palabras del dominio de Angular (Service, Filter, etc.) que pueden llegar a confundir a personas que no usaron el Framework antes (o su versión anterior AngularJS) y de tanto en tanto, la cocumentación puede confundir mas de lo que ayuda (el tutorial muestra una forma de hacer las cosas; las real Docs, otra).

#### Vue (Gaston)
Es orientado a componentes, tiene para hacer request de forma nativa, se puede alterar el estado global. La lógica del componentes está separada del HTML (a diferencia de react), se puede separar el HTML, la lógica y el css. Tiene directivas que se declaran en el html e indica donde hace el binding ejecutando la lógica del componente. La página oficial de [vue](vuejs.org) tiene un setup step-by-step, usé _yarn_ para instalarlo.
Me costó seguir bastante los ejemplos, ya que a veces cambiaban radicalmente la complejidad, e integrarlo con material UI fue más díficil porque los mismos ejemplos no andaban a veces.

#### Preact (Martin)
Es una librería al igual que React, con la particularídad de ser mucho más liviana. En cuanto al uso, es muy similar a React: se pueden usar tanto funciones como componentes, tenés más libertad al no ser un Framework. En muchos casos se pueden utilizar las mismas librerías tanto en React como en Preact, pero para algunas en particular muy acopladas a React, no es posible incluirlas en el proyecto. Esto me paso al querer utilizar MaterialUI con lo cual tuve que pasar a usar solo Material que no presenta los mismos features. La comunidad es muy pequeña y esta en desarrollo la propia documentación del proyecto, por lo que tuve que buscar en proyectos ya existentes de React como hacer ciertas cosas y adaptarlas a Preact. **Como conclusión, dado nuestro conocimiento previo en React, preferimos usarlo dado que lo encontramos mas apropiado para el proyecto por encima de las otras dos opciones probadas, y al tener memoria disponible y no ser un problema para este proyecto, nos quedamos con React por encima de Preact.**

### BACKEND
#### Node/Express (Dave)
Seguí el tutorial ofrecido por Node y Express, y honestamente, en muy pocas LOC tenía ya armado los Endpoints para el Checkpoint 1, lo cual fue posible por la simpleza de Express. Se complico un poco a la hora de escribir specs de request, pero la comunidad, por suerte, es bastante grande por lo que resolver las complicaciones fue rápido. Una de las cosas que me sorprendió fue el hecho de no necesitar serializador alguno, debido a la simpleza del dominio, los campos que eran necesarios para el Front, eran los mismos del modelo. Al ser muy facil intercambiar objetos de modelo de JS a JSON, el mapeo a base orientada a documentos como MongoDB fue muy sencillo, sin tener que hacer conversiones de más, mas alla de las necesarias que pide Mongoose (adaptador). **Si bien comprendemos que Node para aplicaciones muy pesadas no es la mejor alternativa dado que es single-thread, evaluando el dominio que tenemos nosotros, creemos que es un buen candidato para hacer el trabajo.**

#### Kotlin/Spring (Gastón)
Gracias a https://start.spring.io/, es fácil setupear una app inicial con las dependencias que vas a necesitar para la app, por ej: testing (Junit), una DB en memoria (h2) o de verdad, la parte Web Rest, integración con ORM’s Hibernate (o el de mongo) y JPA que te permite abstraerte de estos mismos, como también el lenguaje a elegir (java o kotlin), manejador de dependencias (maven, gradle); y lo más importante, que ya te lo genera con la estructura default. La gran ventaja de Kotlin frente a Java, es que reduce significativamente el código boilerplate, no tiene Excepciones Chequeadas, tiene una sintaxis más limpia en sí, tiene otro soporte para hilos multi-thread con CoRoutines. En el caso de que Kotlin no sea lo tuyo para el proyecto, es posible usar código Java ya que el compilador puede interpretar ambos lenguajes.

Spring-boot ofrece inyección de dependencias, donde a mi juicio, evita en gran parte tener objetos acoplados entre sí y que puedan ser fácilmente intercambiables y testeables. También ofrece un juego de herramientas abstractas que resuelven problemas como por ejemplo, manejo de persistencia, crear una api-rest, procesos batch. Otra ventaja (o desventaja), es que a diferencia de otros frameworks, tiene más énfasis en la configuración que en la convención (configuration over convention), a pesar de que tiene defaults, todo es configurable, pero para personas que se inicien en un proyecto que ya está empezando puede ser bastante complejo de entrada.
Lo que no tiene es un manejo de migraciones de DB nativo.

#### Python/Django (Martin)
Crear la app me fue muy simple, utilizando la guía de referencia del sitio. A través de diferentes comandos propios del Framework, logré crear todos los archivos necesarios para tener la aplicación andando. Acá se repite la idea de Convention over Configuration, dado que al querer salir de la convención, las cosas se pueden tornar complejas. Permite crear migraciones a partir del modelo, en vez de escribir al modelo en base a las migraciones con lo cual, se genera cierto acoplamiento entre el modelo y la BBDD. En consecuencia de esto, es mucho más dificil utilizar patrones del tipo Repository para manejar la persistencia en el proyecto. Como feature extra que me resulto interesante, permite crear un Admin genérico para el proyecto, con el cúal se puede administrar la creación de los modelos de manera manual y transparente para el usuario.

### DDBB
#### Mongo (Dave)
Es una DDBB de uso gratuito orientada a documentos, que guardar la información en formato JSON. Una posiblidad interesante que ofrece Mongo es MongoDB Atlas que ofrece DB as a Service. En adición a Mongo, también estoy usando MongoExpress, que es un pequeño server que permite consultar el estado de la DB en una WebApp.
**En nuestro caso, elegimos Mongo para interactuar con Node en el Backend por la simpleza y la facilidad que hay de mapear objetos de un lado hacia el otro, sin mucha necesidad de procesar la información.**

#### SQLite (Martin)
Es la BBDD default de Djando, con lo cual ya existe una compatibilidad pensada de antemano, aunque no quita que, a través de ciertos cambios en la configuración, no puedas usar otras BBDDs. Es similar a SQL, solo que la BBDD se encuentra encriptada en un archivo dentro de tu propio proyecto. La sintaxis es SQL, por ende, tiene cierta ventaja ya que nosotros utilizamos anteriormente más herramientas que permite hacer queries de este tipo. Tiene un cliente oficial por si se quiere llegar a utilizar que es https://sqlitebrowser.org/.

### HOSTING
#### Heroku
Inserte su opinión…

#### AWS
Inserte su opinión…

#### Google Cloud
Inserte su opinión…

#### Netlify
Inserte su opinión…