# Identificación del modelo del proceso de desarrollo a seguir.   
Como ha sido mencionado en el “Team Charter”, el modelo del proceso de desarrollo elegido para la elaboración del proyecto está basado en la metodología SCRUM, la cual ha sido levemente modificada con respecto a las reuniones, manteniendo el resto de procesos y estrategias igual que en el modelo original.

Los detalles específicos de los cambios hechos en contraste con SCRUM se pueden encontrar más abajo.

# Definición del proceso de desarrollo.  
Cabe destacar que en la metodología SCRUM que vamos a seguir, hemos establecido una duración de *sprint* de una semana.

Al ser una metodología SCRUM, el proceso que a continuación se detalla sigue la estructura de tal metodología.

Lo primero que se realizará es una definición de requisitos a partir de la idea inicial, que es una aplicación web que sigue una arquitectura de microservicios, cuyo fin es ser un “portal” en el que se comparte música de artistas (mayoritariamente) independientes.

Para lograr esto primero se creará una plantilla en la que se podrán anotar las historias de usuario a partir de las que se podrán extraer los requisitos que el equipo implementará durante el siguiente *sprint*. Con este proceso se obtendrá el *backlog* del *sprint.*

Teniendo definido el *backlog* se procede con el *sprint*, en el que cada uno implementará los requisitos que se le hayan asignado. Las reuniones diarias se sustituirán por reuniones ocasionales a lo largo del *sprint*.

Al finalizar el *sprint* pasada la semana, se realizará una reunión en la que se revisará el progreso del *sprint* y se evaluará si se han alcanzado los objetivos necesarios para tener el producto final. En caso de no ser así se procederá a realizar otro *sprint* con un nuevo *backlog* que habrá surgido de los resultados del anterior.

Se ha establecido que se realizarán 3 *sprints*.

# Definición de la idea o producto a desarrollar.  
Siguiendo el desarrollo propuesto en la asignatura de ASEE nuestro producto se trata de la página web “Bandcamp” una página de compra-venta de música en diversos formatos y una comunidad musical en línea donde fans apasionados descubren artistas que adoran, se conectan con ellos y los apoyan directamente.

# Definición de los requisitos.

* Métricas de éxito.  
  Para considerar el proyecto un éxito, será necesario:   
1. Abordar el 100% de los requisitos necesarios, y un 75% de los demás requisitos.

2. Durante la progresión del proyecto, se deben de ir cumpliendo los requisitos teniendo en cuenta que se consumen el número esperado de horas estipuladas para cada uno de los miembros del equipo.

3. Se debe garantizar la satisfacción de los encargados de los dueños del proyecto (PO), así como los encargados de la revisión de calidad del proyecto (QA).

* Supuestos y necesidades

La empresa estima que para este proyecto los perfiles medios de potenciales clientes a los que está dirigido este proyecto son los siguientes:

* Persona aficionada a la música independiente, rango de edad 20-40 años, con un alto nivel cultural y nivel medio económico. Aficionado a distintos tipos de música y creyentes en la idea de “pagar lo justo o más” en relación con sus artistas favoritos. 

Las limitaciones de este proyecto se pueden resumir en el desarrollo de este mismo con una arquitectura basada en microservicios, donde cada microservicio “hoja” dentro del árbol de microservicios está asociado a su vez con una base de datos propia. Los microservicios se relacionan unos con otros y todos a su vez con el “front-end”.

Además, como objetivos globales se tiene estipulado que entre todos los requisitos se deben utilizar, por lo menos, 3 lenguajes de programación diferentes.

Entre los objetivos del negocio se encuentra implementar las siguientes funcionalidades en el proyecto:

* Contenidos (discos, canciones, artistas, discográficas,…)   
* Usuarios (admins, métodos de pago,…)   
* Estadísticas, recomendaciones, etc.   
* Front-end (puede ser móvil)


# Requisitos.

Nota sobre granularidad: Los requisitos de la página web han sido definidos considerando un nivel de granularidad adecuado al propósito del proyecto. Esto implica que cada requisito está descrito con suficiente detalle para ser comprendido, pero sin llegar a un grado excesivamente técnico. De este modo, se han establecido requisitos generales a nivel de componentes, divididos entre funcionales, no funcionales o aquellos que se encuentran fuera del alcance del proyecto, lo que permite trazar claramente la relación entre los objetivos globales y las funcionalidades concretas de la solución.

| Característica | ID | Requisito funcional | Descripción  |
| :---: | :---: | :---: | ----- |
| Usuarios | R1 | Registrarse  | Permite a nuevos usuarios crear una cuenta proporcionando datos básicos (correo, nombre, contraseña, etc.) |
|  | R2 | Login | Permite a los usuarios ya registrados acceder a la plataforma introduciendo sus credenciales |
|  | R3 | Visualizar usuario | Muestra al usuario la información de su perfil (datos personales, métodos de pago, actividad, etc.) |
|  | R4 | Modificar usuario | Posibilita cambiar datos de la cuenta, como nombre o preferencias |
|  | R5 | Eliminar usuario | Ofrece la opción de dar de baja la cuenta y eliminar todos los datos asociados |
|  | R6 | Añadir método de pago | Permite al usuario registrar una tarjeta u otro método para compras |
|  | R7 | Eliminar método de pago | Posibilita retirar un método de pago ya guardado |
| Pistas | R8 | Subir pista | Permite subir canciones al catálogo del artista |
|  | R9 | Modificar pista | Permite editar información de una canción (título, género, portada, etc.) |
|  | R10 | Eliminar pista | Elimina una canción del catálogo del artista |
|  | R11 | Reproducir pista | Permite a los usuarios escuchar una pista |
| Álbumes | R12 | Crear álbum | Posibilita crear un álbum y asignar pistas a él |
|  | R13 | Modificar álbum | Permite editar los datos de un álbum (nombre, portada, descripción) |
|  | R14 | Eliminar álbum | Elimina un álbum de la plataforma |
|  | R15 | Ver contenido del álbum | Los usuarios pueden consultar las canciones incluidas en un álbum |
|  | R16 | Añadir y eliminar canción al álbum | Permite asociar nuevas canciones a un álbum existente |
|  | R17 | Comprar álbum | Los usuarios pueden adquirir un álbum completo mediante el sistema de pago |
| Canciones | R18 | Crear canción | Permite registrar una canción en la base de datos |
|  | R19 | Modificar canción | Posibilita actualizar datos de la canción |
|  | R20 | Eliminar canción | Permite borrar una canción específica |
|  | R21 | Visualizar canción | Los usuarios pueden acceder a la información detallada de una canción |
|  | R22 | Comprar canción | Los usuarios pueden adquirir una canción individual |
| Merchandising | R23 | Subir merchandising | Permite registrar productos (camisetas, vinilos, etc.) |
|  | R24 | Modificar merchandising | Posibilita actualizar los detalles de un producto (precio, stock, descripción) |
|  | R25 | Eliminar merchandising | Permite retirar un producto del catálogo |
|  | R26 | Ver merchandising | Los usuarios pueden consultar los productos disponibles |
|  | R47 | Comprar merchandising | Los usuarios pueden comprar el merchandising |
| Sistema de estadísticas | R27 | Obtener estadísticas de canción | Muestra métricas de una canción (número de reproducciones, ventas, descargas) |
|  | R28 | Obtener estadísticas del artista | Genera estadísticas globales sobre el rendimiento del artista |
|  | R29 | Obtener recomendaciones para usuario | Ofrece sugerencias personalizadas basadas en historial y gustos |
| Discográficas | R30 | Crear discográfica | Permite registrar una nueva discográfica en el sistema |
|  | R31 | Modificar discográfica | Posibilita editar la información de la discográfica |
|  | R32 | Eliminar discográfica | Permite borrar una discográfica del sistema |
|  | R33 | Ver discográfica | Los usuarios pueden visualizar la información de una discográfica |
| Misc | R34 | Comprar tarjetas regalo | Los usuarios pueden adquirir tarjetas prepago para usar en la plataforma |
|  | R35 | Catálogo de contenido | Posibilita ver el listado de canciones/álbumes general |
|  | R36 | Barra de búsqueda | Posibilita localizar canciones, álbumes, artistas, merchandising, etc con palabras precisas |
|  | R37 | Sistema de filtros | Permite refinar resultados de búsqueda según categorías (género, precio, popularidad, fecha) |
|  | R38 | Añadir producto al carrito | Permite añadir un producto a un carrito de la compra en caso de querer comprar más de 1 producto o unidad de producto |
|  | R39 | Eliminar producto del carrito | Permite eliminar un producto del carrito |
|  | R40 | Ver contenido del carrito | Permite ver qué productos hay en el carrito en ese instante |
| Característica | ID | Requisito no funcional | Descripción  |
| General | R41 | Interfaz intuitiva | El diseño debe ser simple y fácil de usar para todo tipo de usuarios |
|  | R42 | Rapidez de carga | Las páginas y recursos deben cargarse en pocos segundos para una buena experiencia |
|  | R43 | Mensajes de error | El sistema debe mostrar mensajes claros y comprensibles ante fallos o errores |
|  | R44 | Tolerancia a fallos | El sistema debe continuar funcionando aunque se produzcan errores menores o caídas parciales |
|  | R45 | Validación de datos | El sistema debe garantizar la integridad de los datos |
| Característica | ID | Requisito fuera de alcance | Descripción  |
| Descartado | R46 | División en roles | Sistema de roles diferenciado (administrador, usuario, etc.) |

# Historias de usuario

A continuación se muestra una lista de historias de usuario relacionadas con los diferentes requisitos que se han definido previamente.

Cada una de estas historias de usuario representan una potencial idea o pensamiento que un usuario potencial de nuestro sistema podría tener a la hora de usar nuestra aplicación.

Esto nos ayuda a comprender mejor los requisitos y como funcionan entre sí.

Los criterios de aceptación siguen la siguiente nomenclatura: RN, donde “R” es el requisito, y “N” el número ordinal de ese requisito en la categoría.

| ID | Categoría | Historia de usuario | Criterios de aceptación |
| :---: | :---: | ----- | :---: |
| 1 | Usuarios | Como usuario, me gustaría poder crearme una cuenta en la plataforma para poder luego iniciar sesión y guardar mis datos ahí desde cualquier dispositivo | R1 → R2 \+ R45 |
| 2 | Usuarios | Como usuario, quiero modificar los datos de mi perfil, para mantener mi información actualizada. |  R1 → R2 \+ R3 → R4 \+ R45 |
| 3 | Usuarios | Como usuario, me gustaría poder añadir diferentes métodos de pago para poder utilizar las diferentes tarjetas de mi trabajo o personal. | R1 → R2 → R6 \+ R7 \+ R45 |
| 4 | Usuarios | Como usuario, me gustaría poder dejar de serlo eliminando mi cuenta. | R1 → R2 → R5 |
| 5 | Pistas / Canciones / Álbumes | Como artista, quiero subir mis canciones a la plataforma, para darlas a conocer y venderlas a mis fans. | R18 → R8 \+ R45 |
| 6 | Pistas / Canciones / Álbumes | Como artista, quiero tener la capacidad de modificar datos sobre mis canciones y, además, eliminarlas por completo si lo necesito. | R18 → R8 → R9 \+ R10 \+ R19 \+ R20 \+ R45 |
| 7 | Pistas / Canciones / Álbumes | Como artista, quiero crear un álbum y añadir canciones a él, para ofrecer un producto completo a mis seguidores. | R18 → R8 → R12 → R16 \+ R45 |
| 8 | Pistas / Canciones / Álbumes | Como artista, quiero ser capaz de eliminar un álbum o modificarlo si es necesario. | R18 → R8 → R12 → R13 \+ R14 \+ R45 |
| 9 | Pistas / Canciones / Álbumes | Como usuario, quiero escuchar una canción antes de comprarla, para evaluar si me interesa adquirirla. | R18 → R8 → R21 → R11 |
| 10 | Pistas / Canciones / Álbumes | Como usuario, quiero comprar una canción individual, para mi conveniencia. | R1 → R2 → R6 → R18 → R8 → R22 \+ R45 |
| 11 | Pistas / Canciones / Álbumes | Como usuario, quiero comprar un álbum con las canciones que incluye. | R1 → R2 → R6 → R18 → R8 → R12 → R16 → R15 → R17 \+ R45 |
| 12 | Pistas / Canciones / Álbumes | Como usuario, quiero consultar el contenido de un álbum, para decidir si me interesa adquirirlo completo. | R18 → R8 → R12 → R16 → R15 \+ R45 |
| 13 | Pistas / Canciones / Álbumes | Como usuario, quiero consultar las características de una canción para decidir si me interesa comprarla. | R18 → R8 → R21 |
| 14 | Merchandising | Como artista, quiero subir productos de merchandising (camisetas, vinilos, etc.), para ofrecer opciones adicionales de apoyo a mis fans. | R23 \+ R45 |
| 15 | Merchandising | Como artista, quiero poder modificar mis productos y merchandising, con tal de poder variar el precio o eliminarlos de la plataforma. | R23 → R24 \+ R25 \+ R45 |
| 16 | Merchandising | Como usuario, quiero ver la información de productos de merchandising, para comprar artículos relacionados con mis artistas favoritos. | R23 → R26 \+ R45 |
| 17 | Merchandising | Como usuario, quiero añadir un producto de merchandising al carrito, para comprarlo junto con otros ítems. | R26 →  R47 \+ R38 |
| 18 | Catálogo, búsqueda y filtros | Como usuario, quiero usar una barra de búsqueda para encontrar canciones rápidamente al contenido que me interesa. | R36 |
| 19 | Catálogo, búsqueda y filtros | Como usuario, quiero aplicar filtros (género, precio, popularidad, etc.), para refinar los resultados y encontrar más fácilmente lo que busco. | R35 → R37 |
| 20 | Catálogo, búsqueda y filtros | Como usuario, quiero visualizar un catálogo general de canciones y álbumes, para descubrir nueva música. | R35 |
| 21 | Estadísticas y recomendaciones | Como artista, quiero obtener estadísticas de mis canciones (ventas, reproducciones, descargas), para entender el impacto de mi música. | R18 → R27 \+ R45 |
| 22 | Estadísticas y recomendaciones | Como usuario ajeno a la plataforma, me gustaría poder usar los datos de la plataforma de forma estadística. | R1 → R2 → R28 \+ R45 |
| 23 | Estadísticas y recomendaciones | Como usuario, quiero recibir recomendaciones basadas en mis gustos y compras previas, para descubrir nueva música afín a mis intereses. | R1 → R2 → R29 \+ R45 |
| 24 | Discográficas | Como discográfica, quiero crear un perfil dentro de la plataforma, para gestionar mis artistas y su catálogo. | R30 \+ R45 |
| 25 | Discográficas | Como usuario, quiero visualizar información de una discográfica, para descubrir otros artistas relacionados. | R30 → R33 \+ R45 |
| 26 | Discográficas | Como discográfica, quiero poder modificar la información de mi entidad, así como poder eliminarla en caso de que no quiera seguir más | R30 → R31 \+ R32 \+ R45 |
| 27 | Misc. | Como usuario, quiero comprar tarjetas regalo, para regalar saldo a otra persona que use la plataforma. | R34 |
| 28 | Misc. | Como usuario, quiero ver y gestionar el contenido de mi carrito, para tener control sobre lo que planeo comprar. | R38 \+ R39 \+ R40 |
| 29 | No funcional | Como usuario, no quiero esperar para cambiar de página cada vez que abro un producto para comprar | R42 |
| 30 | No funcional | Como usuario, no me gustaría estar dando vueltas buscando lo que necesito en la página. | R41 |
| 31 | No funcional | Como artista, quiero que la página no borre mis ediciones al ocurrir errores \- mejor incluso si no los hay para empezar. | R43 \+ R44 \+ R45 |

# Relaciones entre requisitos.   
En este apartado están representadas las relaciones entre los requisitos, en donde para el cumplimiento de cada uno de ellos es necesario que se cumplan los requisitos necesarios previos.

* Usuarios  
  * Registrarse → Login → Visualizar perfil  
  * Modificar perfil  
  * Eliminar cuenta  
  * Añadir método de pago → Eliminar método de pago  
  * Comprar álbum / canción / merchandising / tarjetas regalo  
* Pistas  
  * Subir pista → Modificar pista / Eliminar pista  
  * Reproducir pista → Obtener estadísticas de canción  
* Álbumes  
  * Crear álbum → Añadir canción al álbum  
  * Modificar álbum / Eliminar álbum  
  * Comprar álbum → (requiere método de pago)  
* Canciones  
  * Crear canción → Modificar canción / Eliminar canción  
  * Visualizar canción → Reproducir pista  
  * Comprar canción → (requiere método de pago)  
* Merchandising  
  * Subir merchandising → Modificar / Eliminar  
  * Ver merchandising → Comprar merchandising (requiere método de pago)  
* Sistema de estadísticas  
  * Obtener estadísticas de canción ← Reproducir pista  
  * Obtener estadísticas del artista ← Pistas / Álbumes  
  * Obtener recomendaciones para usuario ← Estadísticas \+ Perfil  
* Discográficas  
  * Crear discográfica → Modificar / Ver / Eliminar  
  * Ver discográfica  
* Misc  
  * Comprar tarjetas regalo  
  * Búsqueda de contenido → Sistema de filtros  
  * Búsqueda de contenido → Canciones / Álbumes / Artistas / Merchandising

