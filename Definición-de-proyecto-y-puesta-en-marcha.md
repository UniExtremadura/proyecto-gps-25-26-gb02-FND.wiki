# Gestión de Proyectos Software

Práctica 1  
Revisión 2

12 DIC 2025

**Índice**

[**1\. Definición de la empresa de desarrollo de software.	3**](#1.-definición-de-la-empresa-de-desarrollo-de-software.)

[**2\. Definición del equipo de trabajo.	3**](#2.-definición-del-equipo-de-trabajo.)

[**3\. Identificación del modelo del proceso de desarrollo a seguir.	4**](#3.-identificación-del-modelo-del-proceso-de-desarrollo-a-seguir.)

[**4\. Definición del proceso de desarrollo.	4**](#4.-definición-del-proceso-de-desarrollo.)

[**5\. Definición de la idea o producto a desarrollar.	5**](#5.-definición-de-la-idea-o-producto-a-desarrollar.)

[**6\. Definición de los requisitos.	5**](#6.-definición-de-los-requisitos.)

[● Supuestos y necesidades	5](#supuestos-y-necesidades)

[● Requisitos.	6](#requisitos.)

[● Historias de usuario	9](#historias-de-usuario)

[**7\. Criterios de aceptación.	12**](#7.-criterios-de-aceptación.)

[**8\. Relaciones entre requisitos.	14**](#8.-relaciones-entre-requisitos.)

[**9\. Cálculo de capacidad de esfuerzo del equipo.	16**](#9.-cálculo-de-capacidad-de-esfuerzo-del-equipo.)

[**11\. Priorización de los requisitos, organizada con MoSCoW	18**](#11.-priorización-de-los-requisitos,-organizada-con-moscow)

[**12\. Estimación de los requisitos.	20**](#12.-estimación-de-los-requisitos.)

[**13\. Diagrama de red de requisitos	23**](#13.-diagrama-de-red-de-requisitos)

[**14\. Viabilidad del proyecto: Cálculos de aprovechamiento de recursos y plazo	24**](#14.-viabilidad-del-proyecto:-cálculos-de-aprovechamiento-de-recursos-y-plazo)

[**15\. Justificación del camino seguido y longitud	26**](#15.-justificación-del-camino-seguido-y-longitud)

[**16\. Tareas de gestión del Sprint.	26**](#16.-tareas-de-gestión-del-sprint.)

[**17\. Reuniones del equipo.	27**](#17.-reuniones-del-equipo.)

[1\. Sesión 1 \- 24/09/2025	27](#sesión-1---24/09/2025)

[2\. Sesión 2 \- 01/10/2025	27](#sesión-2---01/10/2025)

[3\. Sesión 3 \- 08/10/2025	27](#sesión-3---08/10/2025)

Práctica 1 \- Semana 1

# **1\. Definición de la empresa de desarrollo de software.**  {#1.-definición-de-la-empresa-de-desarrollo-de-software.}

OverSounds es una tienda de música en línea, que actúa como plataforma de lanzamiento y promoción para artistas independientes. En esta página, los artistas pueden personalizar su página y subir su música al precio que deseen. Además, Bandcamp también ofrece la posibilidad de vender productos físicos, tanto música como merchandising.

Los oyentes pueden comprar álbumes y otros productos a través de la página, apoyando directamente a sus artistas favoritos.

A diferencia de otras plataformas de música, el sistema de búsqueda y filtrado de OverSounds permite encontrar mayor variedad de artistas y música que se acerque al gusto del usuario.

# **2\. Definición del equipo de trabajo.** {#2.-definición-del-equipo-de-trabajo.}

De acuerdo al plazo de 3 semanas establecido por el Stakeholder, se ha contratado a un equipo de 5 personas para la elaboración del proyecto y se han asignado los siguientes roles a cada miembro en función de sus habilidades en el sector.

| ROL | COSTE | HORA | Encargado |
| :---: | :---: | :---: |
| **Product Owner** | \~ **€20-30 / h** para roles internos (empleados) con experiencia media; hasta €40-60+ /h como freelance o en empresas grandes / proyectos críticos. | David de Miguel Palomino |
| **Scrum Master** | \~ **€18-30 / h** en empleado; como externo/freelance puede estar entre €40-70+ /h dependiendo del peso que tenga el rol, tamaño del equipo, responsabilidades añadidas. | Adrián Sánchez Galera |
| **Tech Leader** | \~ **€25-40 / h** si es empleado con experiencia media; externo o senior con muchas responsabilidades puede alcanzar **€50-70+ /h**. | Carmen Torres Oliva |
| **DevOps / QA** | \~ **€20-40 / h** para DevOps de nivel medio trabajando internamente; para DevOps Lead o muy especializado/externalizado puede estar entre **€40-70+ / h**. | José Manuel de Torres Domínguez |
| **Developer** | \~ **€30-60 / h** sueldos medios para programadores, con el rango desde junior a senior en función a su experiencia. | Samuel Monasterio Pérez |

(i) Nota: Independientemente del rol seleccionado, para el desarrollo del proyecto se seguirá un rol “generalizado” de developer para cumplir con los plazos establecidos.

Práctica 1 \- Semana 2

# **3\. Identificación del modelo del proceso de desarrollo a seguir.**  {#3.-identificación-del-modelo-del-proceso-de-desarrollo-a-seguir.}

Como ha sido mencionado en el “Team Charter”, el modelo del proceso de desarrollo elegido para la elaboración del proyecto está basado en la **metodología SCRUM**, la cual ha sido levemente modificada con respecto a las reuniones, manteniendo el resto de procesos y estrategias igual que en el modelo original.

Los detalles específicos de los cambios hechos en contraste con SCRUM se pueden encontrar más abajo.

# **4\. Definición del proceso de desarrollo.** {#4.-definición-del-proceso-de-desarrollo.}

Cabe destacar que en la metodología SCRUM que se va a seguir, se ha establecido una duración de *sprint* de una semana.

Al ser una metodología SCRUM, el proceso que a continuación se detalla sigue la estructura de tal metodología.

Lo primero que se realizará es una definición de requisitos a partir de la idea inicial, que es una aplicación web que sigue una arquitectura de microservicios, cuyo fin es ser un “portal” en el que se comparte música de artistas (mayoritariamente) independientes.

Para lograr esto primero se creará una plantilla en la que se podrán anotar las historias de usuario a partir de las que se podrán extraer los requisitos que el equipo implementará durante el siguiente *sprint*. Con este proceso se obtendrá el *Sprint Backlog.*

Teniendo definido el *backlog* se procede con el *sprint*, en el que cada uno implementará los requisitos que se le hayan asignado. Las *Daily Scrums* se sustituirán por reuniones ocasionales a lo largo del *sprint*.

Al finalizar el *sprint* pasada la semana, se realizará una reunión en la que se revisará el progreso del *sprint* y se evaluará si se han alcanzado los objetivos necesarios para tener el producto final. En caso de no ser así se procederá a realizar otro *sprint* con un nuevo *backlog* que habrá surgido de los resultados del anterior.

A continuación, se puede observar el gráfico que describe lo mencionado anteriormente.  
**![Gráfico del flujo de Scrum][image1]**

Se ha establecido que se realizarán 3 *sprints*.

# **5\. Definición de la idea o producto a desarrollar.** {#5.-definición-de-la-idea-o-producto-a-desarrollar.}

Siguiendo el desarrollo propuesto en la asignatura de ASEE nuestro producto se trata de la página web “Bandcamp”, a la que llamamos OverSounds, una página de compra-venta de música en diversos formatos y una comunidad musical en línea donde fans apasionados descubren artistas que adoran, se conectan con ellos y los apoyan directamente.

# **6\. Definición de los requisitos.** {#6.-definición-de-los-requisitos.}

* **Métricas de éxito.**

	**Para considerar el proyecto un éxito, será necesario:** 

1. Abordar el 100% de los requisitos necesarios, y un 75% de los demás requisitos.

2. Durante la progresión del proyecto, se deben de ir cumpliendo los requisitos teniendo en cuenta que se consumen el número esperado de horas estipuladas para cada uno de los miembros del equipo.

3. Se debe garantizar la satisfacción de los encargados de los dueños del proyecto (PO), así como los encargados de la revisión de calidad del proyecto (QA).

* ## **Supuestos y necesidades** {#supuestos-y-necesidades}

La empresa estima que para este proyecto los perfiles medios de potenciales clientes a los que está dirigido este proyecto son los siguientes:

* Persona aficionada a la música independiente, rango de edad 20-40 años, con un alto nivel cultural y nivel medio económico. Aficionado a distintos tipos de música y creyentes en la idea de “pagar lo justo o más” en relación con sus artistas favoritos. 

Las limitaciones de este proyecto se pueden resumir en el desarrollo de este mismo con una arquitectura basada en microservicios, donde cada microservicio “hoja” dentro del árbol de microservicios está asociado a su vez con una base de datos propia. Los microservicios se relacionan unos con otros y todos a su vez con el “front-end”.

Además, como objetivos globales se tiene estipulado que entre todos los requisitos se deben utilizar, por lo menos, 3 lenguajes de programación diferentes.

Entre los objetivos del negocio se encuentra implementar las siguientes funcionalidades en el proyecto:

* Contenidos (discos, canciones, artistas, discográficas,…)   
* Usuarios (admins, métodos de pago,…)   
* Estadísticas, recomendaciones, etc.   
* Front-end (puede ser móvil)

* ## **Requisitos.** {#requisitos.}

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
| **Característica** | **ID** | **Requisito no funcional** | **Descripción**  |
| General | R41 | Interfaz intuitiva | El diseño debe ser simple y fácil de usar para todo tipo de usuarios |
|  | R42 | Rapidez de carga | Las páginas y recursos deben cargarse en pocos segundos para una buena experiencia |
|  | R43 | Mensajes de error | El sistema debe mostrar mensajes claros y comprensibles ante fallos o errores |
|  | R44 | Tolerancia a fallos | El sistema debe continuar funcionando aunque se produzcan errores menores o caídas parciales |
|  | R45 | Validación de datos | El sistema debe garantizar la integridad de los datos |
| **Característica** | **ID** | **Requisito fuera de alcance** | **Descripción**  |
| Descartado | R46 | División en roles | Sistema de roles diferenciado (administrador, usuario, etc.) |

* ## **Historias de usuario** {#historias-de-usuario}

A continuación se muestra una lista de historias de usuario relacionadas con los diferentes requisitos que se han definido previamente.

Cada una de estas historias de usuario representan una potencial idea o pensamiento que un usuario potencial de nuestro sistema podría tener a la hora de usar nuestra aplicación.

Esto nos ayuda a comprender mejor los requisitos y como funcionan entre sí.

Para la elaboración de los criterios de aceptación, se han empleado implícitamente acuerdos DoR y DoD.

DoR (Definition of Ready) son los criterios que se deben cumplir antes de dar comienzo a una tarea u historia de usuario; mientras que DoD (Definition of Done) son los criterios que se deben cumplir para considerar una tarea acabada.

Para demostrarlo, se incluyen los requisitos de los que depende cada historia de usuario (dependencias) y los criterios de aceptación para dar por finalizada (completa o funcional) una historia de usuario concreta.

Además, para lograr unos criterios uniformes y estandarizados se ha seguido el siguiente flujo de tareas para definir dichas dependencias y criterios de aceptación, creando así las bases de nuestro DoR y DoD a seguir:

1. Discutir con el equipo la viabilidad y necesidad del requisito a desarrollar.  
2. Concretar los requisitos que intervienen en cada historia de usuario.  
3. Discutir en equipo qué tareas serán realizadas antes que otras o se realizarán de forma simultánea, pudiendo así saber cuándo una tarea puede ser iniciada.  
4. Acordar el modo de trabajo, junto con la planificación del diseño del futuro producto.  
5. Gestionar la distribución de los recursos para saber qué será posible llevar a cabo en el plazo estimado.  
6. Desarrollar el sistema conforme a las expectativas de los futuros usuarios; pudiendo así comprender en qué momento se podrá considerar que una tarea ha finalizado. 

Las dependencias siguen la siguiente nomenclatura: RN, donde “R” es el requisito, y “N” el número ordinal de ese requisito en la categoría.

| ID | Categoría | Épica | Historia de usuario | Dependencias |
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
| 17 | Merchandising | Como usuario, quiero añadir un producto de merchandising al carrito, para comprarlo junto con otros ítems. | R23 → R26 →  R47 \+ R38 |
| 18 | Catálogo, búsqueda y filtros | Como usuario, quiero usar una barra de búsqueda para encontrar canciones rápidamente al contenido que me interesa. | R36 |
| 19 | Catálogo, búsqueda y filtros | Como usuario, quiero aplicar filtros (género, precio, popularidad, etc.), para refinar los resultados y encontrar más fácilmente lo que busco. | R35 → R37 |
| 20 | Catálogo, búsqueda y filtros | Como usuario, quiero visualizar un catálogo general de canciones y álbumes, para descubrir nueva música. | R35 |
| 21 | Estadísticas y recomendaciones | Como artista, quiero obtener estadísticas de mis canciones (ventas, reproducciones, descargas), para entender el impacto de mi música. | R18 → R27 \+ R45 |
| 22 | Estadísticas y recomendaciones | Como usuario ajeno a la plataforma, me gustaría poder usar los datos de la plataforma de forma estadística. | R1 → R2 → R28 \+ R45 |
| 23 | Estadísticas y recomendaciones | Como usuario, quiero recibir recomendaciones basadas en mis gustos y compras previas, para descubrir nueva música afín a mis intereses. | R1 → R2 → R29 \+ R45 |
| 24 | Discográficas | Como discográfica, quiero crear un perfil dentro de la plataforma, para gestionar mis artistas y su catálogo. | R30 \+ R45 |
| 25 | Discográficas | Como usuario, quiero visualizar información de una discográfica, para descubrir otros artistas relacionados. | R30 → R33 \+ R45 |
| 26 | Discográficas | Como discográfica, quiero poder modificar la información de mi entidad, así como poder eliminarla en caso de que no quiera seguir más | R30 → R31 \+ R32 \+ R45 |
| 27 | Funcionalidad adicional | Como usuario, quiero comprar tarjetas regalo, para regalar saldo a otra persona que use la plataforma. | R1 → R2 → R6 → R34 |
| 28 | Funcionalidad adicional | Como usuario, quiero ver y gestionar el contenido de mi carrito, para tener control sobre lo que planeo comprar. | R38 \+ R39 \+ R40 |
| 29 | Funcionalidad general de la web | Como usuario, no quiero esperar para cambiar de página cada vez que abro un producto para comprar | R42 |
| 30 | Funcionalidad general de la web | Como usuario, no me gustaría estar dando vueltas buscando lo que necesito en la página. | R41 |
| 31 | Funcionalidad adicional | Como artista, quiero que la página no borre mis ediciones al ocurrir errores \- mejor incluso si no los hay para empezar. | R43 \+ R44 \+ R45 |

# **7\. Criterios de aceptación.** {#7.-criterios-de-aceptación.}

 	**HU-1:** 

* El usuario puede registrarse introduciendo un correo, nombre y contraseña.  
* El sistema valida que el correo no esté ya registrado.  
* El usuario puede iniciar sesión después del registro exitoso.

	**HU-2:**

* Los cambios se guardan correctamente y se muestran al actualizar la página.  
* Se valida que los nuevos datos sean correctos.

 	**HU-3:**

* El usuario puede añadir varios métodos de pago válidos.  
* Puede eliminar o editar los métodos de pago existentes.

	**HU-4:**

* El usuario puede acceder a una opción para eliminar su cuenta.  
* Se muestra un mensaje de confirmación antes de proceder.  
* Una vez eliminada, los datos y el acceso del usuario se revocan.

 	**HU-5:**

* El artista puede subir canciones con información asociada (título, género, precio).  
* La canción aparece en su perfil y en el catálogo.

	**HU-6:**

* El artista puede editar título, descripción u otros datos de una canción.  
* Los cambios se reflejarán en el catálogo.  
* Puede eliminar una canción y esta deja de estar disponible para los usuarios.

 	**HU-7:**

* El artista puede crear un álbum con información asociada (título, género y descripción).  
* Puede añadir canciones propias al álbum.  
* El álbum aparece visible en su perfil.

	**HU-8:**

* El artista puede editar los datos del álbum (nombre, canciones incluidas).  
* Puede eliminarlo, y este desaparece del catálogo.

 	**HU-9:**

* Se puede reproducir un fragmento de la canción.  
* Una opción para escucharla está disponible antes de comprarla.

	**HU-10:**

* El usuario puede añadir una canción al carrito o comprarla directamente.  
* La canción queda disponible para el usuario, completa y en cualquier momento.

 	**HU-11:**

* El usuario puede seleccionar un álbum completo para comprarlo.  
* El álbum queda disponible para el usuario junto a todas sus canciones.

	**HU-12:**

* El usuario puede ver la lista de canciones del álbum.  
* Se muestra información como duración, artista, género...

 	**HU-13:**

* El usuario puede ver detalles como duración, artista o género.  
* La información es visible antes de la compra.

	**HU-14:**

* El artista puede crear un nuevo producto con información asociada.  
* El producto aparece visible en el catálogo.

 	**HU-15:**

* El artista puede editar o eliminar sus productos existentes.  
* Los cambios se reflejan en la plataforma.

	**HU-16:**

* El usuario puede acceder a la información de cada producto desde el catálogo.

 	**HU-17:**

* El usuario puede añadir productos al carrito.  
* El carrito muestra los productos seleccionados y su precio total.

	**HU-18:**

* Existe una barra de búsqueda visible.  
* Los resultados se muestran en función de las palabras usadas.

 	**HU-19:**

* El usuario puede seleccionar varios filtros a la vez.  
* Los resultados se actualizan automáticamente.

	**HU-20:**

* El catálogo muestra una lista general de productos disponibles.  
* El usuario puede navegar y acceder a los detalles de cada producto.

 	**HU-21:**

* El artista puede ver un panel con estadísticas actualizadas.  
* Los datos se muestran de forma clara.

	**HU-22:**

* Ciertos datos son visibles sin iniciar sesión.  
* No se muestra información personal o privada.

 	**HU-23:**

* El sistema muestra sugerencias personalizadas.  
* Las recomendaciones se actualizan según la actividad del usuario.

	**HU-24:**

* La discográfica puede registrarse con su nombre, logo e información básica.  
* El perfil queda visible en la plataforma.

 	**HU-25:**

* El usuario puede acceder al perfil de la discográfica.  
* Se muestra su catálogo de artistas y álbumes.

	**HU-26:**

* La discográfica puede editar sus datos o eliminar su cuenta.  
* Los cambios se reflejan en tiempo real.

 	**HU-27:**

* El usuario puede seleccionar y comprar una tarjeta regalo.  
* Recibe un código o enlace para canjearla.

	**HU-28:**

* El usuario puede ver los productos añadidos, modificar cantidades o eliminarlos.  
* Se actualiza el precio total automáticamente.

 	**HU-29:**

* La navegación entre páginas es fluida (sin recarga completa).  
* Los tiempos de carga son menores a 3 segundos.

	**HU-30:**

* La interfaz presenta menús claros y accesibles.  
* Las secciones principales están visibles desde la página de inicio.

 	**HU-31:**

* Si ocurre un error, los cambios no se pierden (autoguardado o aviso).  
* El sistema muestra un mensaje claro de error o confirmación.

# **8\. Relaciones entre requisitos.**  {#8.-relaciones-entre-requisitos.}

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

Práctica 1 \- Semana 3

# **9\. Cálculo de capacidad de esfuerzo del equipo.**  {#9.-cálculo-de-capacidad-de-esfuerzo-del-equipo.}

Para llevar a cabo el proyecto será necesario conocer el tiempo del que se dispone en cada una de las semanas de trabajo. Por ello, se recoge a continuación la disponibilidad de los miembros del equipo, teniendo en cuenta su tiempo de trabajo, descansos, reuniones y otros aspectos adheridos a una jornada de trabajo común, manteniendo el tiempo suficiente para completar el proyecto. 

|  | Horas por semana | Otros proyectos | Tiempo Personal | Actividades SCRUM | Horas esfuerzo disponibles  |
| ----- | :---: | :---: | :---: | :---: | :---: |
| **David** | 37 | 15 | 1 | 1 | 20 |
| **Adrián** | 38 | 16 | 1 | 1 | 20 |
| **Carmen** | 34 | 12 | 1 | 1 | 20 |
| **José Manuel** | 37 | 12 | 4 | 1 | 20 |
| **Samuel** | 36 | 14 | 1 | 1 | 20 |
| **TOTAL** |  |  |  |  | 100 |

Donde…:

- **Horas por semana**: Son las horas que una persona tiene disponible en una semana.  
- **Otros proyectos**: Horas a la semana dedicadas a otras actividades adicionales.  
- **Tiempo personal**: Horas a la semana dedicadas para descanso en tiempo laboral.  
- **Actividades SCRUM**: Horas a la semana que se esperan que se dediquen a actividades SCRUM  
- **Horas de esfuerzo disponibles**: Horas restantes aplicables a trabajo crudo.

**10\. Priorización de los requisitos.**  
Para la ejecución de la priorización de los requisitos generados para el desarrollo del  proyecto se utilizará la técnica de MoSCoW (must have 8-10 / should have 5-7 / could have 2-4 / won’t have 0-1). Asignándoles una puntuación de importancia a los requisitos. Antes de nada, se definen las prioridades de los requisitos obtenidos, en función de la necesidad del requisito para poder continuar el desarrollo de otros que dependen directamente de su finalización (todos aquellos requisitos con una dependencia Finish-Start), o la necesidad del mismo en la página web.

| Característica | Requisito funcional | Prioridad |
| :---: | :---: | :---: |
| Usuarios | Registrarse  | 10 |
|  | Login | 10 |
|  | Visualizar usuario | 9 |
|  | Modificar usuario | 9 |
|  | Eliminar usuario | 8 |
|  | Añadir método de pago | 5 |
|  | Eliminar método de pago | 5 |
| Pistas | Subir pista | 6 |
|  | Modificar pista | 6 |
|  | Eliminar pista | 6 |
|  | Reproducir pista | 8 |
| Álbumes | Crear álbum | 10 |
|  | Modificar álbum | 10 |
|  | Eliminar álbum | 8 |
|  | Ver contenido del álbum | 9 |
|  | Añadir canción al álbum | 10 |
|  | Comprar álbum | 10 |
| Canciones | Crear canción | 10 |
|  | Modificar canción | 10 |
|  | Eliminar canción | 8 |
|  | Visualizar canción | 9 |
|  | Comprar canción | 10 |
| Merchandising | Subir merchandising | 5 |
|  | Modificar merchandising | 5 |
|  | Eliminar merchandising | 3 |
|  | Ver merchandising | 4 |
|  | Comprar merchandising | 4 |
| Sistema de estadísticas | Obtener estadísticas de canción | 7 |
|  | Obtener estadísticas del artista | 7 |
|  | Obtener recomendaciones para usuario | 8 |
| Discográficas | Crear discográfica | 4 |
|  | Modificar discográfica | 4 |
|  | Eliminar discográfica | 2 |
|  | Ver discográfica | 3 |
| Misc | Comprar tarjetas regalo | 3 |
|  | Catálogo de contenido | 8 |
|  | Barra de búsqueda | 7 |
|  | Sistema de filtros de búsqueda de productos | 6 |
|  | Añadir producto al carrito | 7 |
|  | Eliminar producto del carrito | 7 |
|  | Ver contenido del carrito | 7 |
| **Característica** | **Requisito NO funcional** | **Prioridad** |
| General | Interfaz intuitiva | 5 |
|  | Rapidez de carga | 9 |
|  | Mensajes de error | 8 |
|  | Tolerancia a fallos | 8 |
|  | Validación de datos | 9 |
| **Característica** | **Requisito fuera de alcance** | **Prioridad** |
| Descartado | División en roles | 1 |

# **11\. Priorización de los requisitos, organizada con MoSCoW** {#11.-priorización-de-los-requisitos,-organizada-con-moscow}

Una vez establecida la prioridad, se utilizan los criterios de MoSCoW y finalmente se obtiene la siguiente tabla, ordenada por dichos criterios.

| MoSCoW | Requisito funcional | Prioridad | ID |
| :---: | :---: | :---: | :---: |
| **Must Have 8-10** | Registrarse | 10 | R1 |
|  | Login | 10 | R2 |
|  | Crear álbum | 10 | R12 |
|  | Modificar álbum | 10 | R13 |
|  | Añadir canción al álbum | 10 | R16 |
|  | Comprar álbum | 10 | R17 |
|  | Crear canción | 10 | R18 |
|  | Modificar canción | 10 | R19 |
|  | Comprar canción | 10 | R22 |
|  | Visualizar usuario | 9 | R3 |
|  | Modificar usuario | 9 | R4 |
|  | Ver contenido del álbum | 9 | R15 |
|  | Visualizar canción | 9 | R21 |
|  | Eliminar usuario | 8 | R5 |
|  | Reproducir pista | 8 | R11 |
|  | Eliminar álbum | 8 | R14 |
|  | Eliminar canción | 8 | R20 |
|  | Obtener recomendaciones para usuario | 8 | R29 |
|  | Catálogo de contenido | 8 | R35 |
| **Should Have 5-7** | Obtener estadísticas de canción | 7 | R27 |
|  | Obtener estadísticas del artista | 7 | R28 |
|  | Barra de búsqueda | 7 | R36 |
|  | Subir pista | 6 | R8 |
|  | Modificar pista | 6 | R9 |
|  | Eliminar pista | 6 | R10 |
|  | Sistema de filtros de búsqueda de productos | 6 | R37 |
|  | Añadir método de pago | 5 | R6 |
|  | Eliminar método de pago | 5 | R7 |
|  | Subir merchandising | 8 | R23 |
|  | Modificar merchandising | 8 | R24 |
|  | Añadir producto al carrito | 7 | R38 |
|  | Eliminar producto del carrito | 7 | R39 |
|  | Ver contenido del carrito | 7 | R40 |
|  | Ver merchandising | 7 | R26 |
| **Could Have 2-4** | Crear discográfica | 4 | R30 |
|  | Modificar discográfica | 4 | R31 |
|  | Comprar merchandising | 4 | R47 |
|  | Eliminar merchandising | 3 | R25 |
|  | Ver discográfica | 3 | R33 |
|  | Comprar tarjetas regalo | 3 | R34 |
|  | Eliminar discográfica | 2 | R32 |
| **MoSCoW** | **Requisito no funcional** | **Prioridad** | **ID** |
| **Must Have 8-10** | Rapidez de carga | 9 | R42 |
|  | Validación de datos | 9 | R45 |
|  | Mensajes de error | 8 | R43 |
|  | Tolerancia a fallos | 8 | R44 |
| **Should Have 5-7** | Interfaz intuitiva | 5 | R41 |
| **MoSCoW** | **Fuera de alcance** | **Prioridad** | **ID** |
| **Won’t have 0-1** | División en roles | 1 | R46 |

Como se puede comprobar, existen requisitos como el R46 que no serán implementados en el proyecto debido a la falta de tiempo y la dificultad de su desarrollo para un equipo pequeño y con limitaciones por otros proyectos.

En el caso de los requisitos que se encuentran entre las prioridades 2-4 (Could Have), se incluirá en todos los gráficos y cálculos de planificación del proyecto pero, en caso de que el tiempo no sea suficiente, aquellas tareas menos relevantes podrán ser descartadas debido a su baja relevancia.

Como es evidente, el resto de requisitos son aquellos que es esencial tenerlos en el sistema, ya que sin ellos no se podría realizar un uso completo y funcional de la página web, y pese a ello, la diferencia de importancia (prioridad) en cada requisito va ligada a su necesidad para el inicio del desarrollo de otro requisito o por ser una parte esencial como puede ser el registro de un usuario.

# **12\. Estimación de los requisitos.** {#12.-estimación-de-los-requisitos.}

Dado que se ha definido que el proyecto consta de 3 sprints de 100 horas por semana, y siendo el total 300 horas, se realizará un reparto estimado de las mismas para el desarrollo de todos los requisitos obtenidos.  
Las estimaciones se han realizado en función de la complejidad técnica, el número de componentes a desarrollar (front-end, back-end y base de datos), el nivel de interacción del usuario, y la necesidad de integración con otros módulos.  
Además, se ha considerado que cada requisito incluye tareas de diseño, implementación, pruebas unitarias y verificación.  
Las horas indicadas representan una estimación media por tarea individual, suponiendo que serán realizadas por desarrolladores con experiencia intermedia y un entorno de desarrollo ya configurado.

| ID | Requisito funcional | Estimación | Sprint Asignado |
| :---: | :---: | :---: | :---: |
| R1 | Registrarse | 6 h | 1 |
| R2 | Login | 4 h | 1 |
| R12 | Crear álbum | 4 h | 2 |
| R13 | Modificar álbum | 4 h | 2 |
| R16 | Añadir canción al álbum | 4 h | 2 |
| R17 | Comprar álbum | 6 h | 3 |
| R18 | Crear canción | 6 h | 1 |
| R19 | Modificar canción | 4 h | 1 |
| R22 | Comprar canción | 6 h | 3 |
| R3 | Visualizar usuario | 6 h | 1 |
| R4 | Modificar usuario | 6 h | 1 |
| R15 | Ver contenido del álbum | 6 h | 2 |
| R21 | Visualizar canción | 6 h | 1 |
| R5 | Eliminar usuario | 6 h | 1 |
| R11 | Reproducir pista | 9 h | 2 |
| R14 | Eliminar álbum | 9 h | 2 |
| R20 | Eliminar canción | 9 h | 1 |
| R29 | Obtener recomendaciones para usuario | 6 h | 3 |
| R35 | Catálogo de contenido | 9 h | 2 |
| R27 | Obtener estadísticas de canción | 6 h | 3 |
| R28 | Obtener estadísticas del artista | 6 h | 3 |
| R36 | Barra de búsqueda | 8 h | 3 |
| R8 | Subir pista | 7 h | 1 |
| R9 | Modificar pista | 7 h | 1 |
| R10 | Eliminar pista | 7 h | 1 |
| R37 | Sistema de filtros de búsqueda de productos | 7 h | 3 |
| R6 | Añadir método de pago | 6 h | 3 |
| R7 | Eliminar método de pago | 6 h | 3 |
| R23 | Subir merchandising | 6 h | 2 |
| R24 | Modificar merchandising | 6 h | 2 |
| R47 | Comprar merchandising | 6h | 3 |
| R38 | Añadir producto al carrito | 4 h | 2 |
| R39 | Eliminar producto del carrito | 4 h | 2 |
| R26 | Ver merchandising | 4 h | 2 |
| R30 | Crear discográfica | 4 h | 2 |
| R31 | Modificar discográfica | 4 h | 2 |
| R33 | Ver discográfica | 3 h | 2 |
| R25 | Eliminar merchandising | 3 h | 2 |
| R40 | Ver contenido del carrito | 2 h | 2 |
| R34 | Comprar tarjetas regalo | 3 h | 3 |
| R32 | Eliminar discográfica | 2 h | 2 |
| **ID** | **Requisito no funcional** | **Estimación** | **Sprint Asignado** |
| R42 | Rapidez de carga | 10 h | 1 | 2 | **3** |
| R45 | Validación de datos | 1 h | **1** | 2 | 3 |
| R43 | Mensajes de error | 6 h | **1** | 2 | 3 |
| R44 | Tolerancia a fallos | 9 h | **1** | 2 | 3 |
| R41 | Interfaz intuitiva | 6 h | 1 | 2 | **3** |
| **ID** | **Fuera de alcance** | **Estimación** | **Sprint Asignado** |
| R46 | División en roles | 1 h | 3 |

Sprint 1 → Usuarios y canciones.

Sprint 2 → CRUD de los componentes básicos del sistema.

Sprint 3 → Compras, estadísticas y búsquedas.

Una vez que ya se han establecido las historias de usuario, los requisitos, sus duraciones estimadas y el sprint en el que estarán asignados, se puede pasar a la distribución de estas tareas a los miembros del equipo. Para ello se realizará el cálculo de aprovechamiento de recursos y el cálculo de aprovechamiento de plazos pudiendo comprobar así la viabilidad del proyecto.

# **13\. Diagrama de red de requisitos** {#13.-diagrama-de-red-de-requisitos}

Este es el diagrama de red que se consigue a partir de los requisitos obtenidos. 

![][image2]

# **14\. Viabilidad del proyecto: Cálculos de aprovechamiento de recursos y plazo** {#14.-viabilidad-del-proyecto:-cálculos-de-aprovechamiento-de-recursos-y-plazo}

Comenzando con el cálculo de la viabilidad de **aprovechamiento de plazo** se muestra la duración total de cada uno de los sprints establecidos, siendo estos 93 horas para el primer sprint, 88 para el segundo y 78 para el tercero, excluyendo las tareas de gestión de los mismos, (que de igual forma seguirían mostrando un gráfico viable, ya que tan solo suman unas 5 horas a cada sprint, pero se realizan de forma conjunta entre todos los miembros del equipo)

| Sprint | Horas | Aprovechamiento | Viable |
| :---: | :---: | :---: | :---: |
| Sprint 1 | 93 | 93% | Sí |
| Sprint 2 | 88 | 88% | Sí |
| Sprint 3 | 78 | 78% | Sí |

En cuanto a la viabilidad para el **aprovechamiento de recursos** se muestra en la siguiente tabla el trabajo realizado por cada uno de los recursos a lo largo de cada sprint.

| Recurso | Sprint 1 | Sprint 2 | Sprint 3 |
| :---: | :---: | :---: | :---: |
| David de Miguel Palomino | 18 h | 18 h | 15,5 h |
| Adrián Sánchez Galera | 17 h | 16 h | 15,5 h |
| Carmen Torres Oliva | 19 h | 18 h | 16 h |
| José Manuel de Torres Domínguez | 20 h | 19 h | 16 h |
| Samuel Monasterio Pérez | 19 h | 17 h | 15 h |

Como se puede comprobar, todas las gráficas muestran que la viabilidad del proyecto está asegurada, ya que la viabilidad de los recursos en los 3 sprints no excede el límite establecido.

# **15\. Justificación del camino seguido y longitud** {#15.-justificación-del-camino-seguido-y-longitud}

La planificación de nuestro proyecto ha sido escogido tras evaluar diferentes métricas para optimizar el tiempo y el esfuerzo necesario. En concreto, el camino que hemos seleccionado, y el que está dispuesto de tal forma en el ProjectLibre, es el mejor camino que hemos observado al jugar con la organización temporal de las diferentes tareas y subtareas a realizar en el proyecto.

En ProjectLibre podemos observar que en el último sprint, la tarea *HU-27 Sistema de tarjeta de regalo*, asociada al recurso *Samuel Monasterio Pérez*, está marcada en rojo. Esta tarea indica el camino crítico, es decir, si se retrasaría esta tarea se retrasaría la terminación del proyecto.

De tal forma, podemos concluir finalmente con un camino de longitud total de 20 días aproximadamente, siendo una media de 54,5 horas por cada miembro del equipo, y un total de 272,5 horas en total de trabajo realizado (sin ser en paralelo).

# **16\. Tareas de gestión del Sprint.** {#16.-tareas-de-gestión-del-sprint.}

Adicionalmente, a las tareas correspondientes a cada Sprint se debe añadir la duración y coste de la gestión de los mismos, las reuniones y el tiempo invertido en la planificación del proyecto.

* *Sprint Grooming*: se determinan los requisitos a implementar en el siguiente sprint.  
    
* Planificación del *sprint*: se establece un plan para implementar los requisitos que se han obtenido (backlog) del *sprint grooming*.

* Revisión del *sprint*: se analizan los resultados obtenidos tras el sprint, en el cual se elabora un informe sobre qué cosas tienen que cambiarse, mejorarse, o implementarse en el siguiente *sprint*.  
    
* Retrospectiva del *sprint*: se analiza el informe que se generó en la revisión y se inicia un nuevo sprint teniendo en cuenta la información del mismo.

# **17\. Reuniones del equipo.** {#17.-reuniones-del-equipo.}

1. ## **Sesión 1 \- 24/09/2025** {#sesión-1---24/09/2025}

* **Integrantes presentes:**   
  * David de Miguel Palomino  
  * Adrián Sánchez Galera  
  * Carmen Torres Oliva  
  * José Manuel de Torres Domínguez  
  * Samuel Monasterio Pérez  
* **Actividades realizadas durante la sesión:**

  Esta sesión fue dedicada al arranque de la gestión del proyecto. El equipo realizó la definición de la empresa y empezó la elaboración del Team Charter. 

2. ## **Sesión 2 \- 01/10/2025** {#sesión-2---01/10/2025}

* **Integrantes presentes:**  
  * David de Miguel Palomino  
  * Adrián Sánchez Galera  
  * Carmen Torres Oliva  
  * José Manuel de Torres Domínguez  
  * Samuel Monasterio Pérez  
* **Actividades realizadas durante la sesión:**

  En esta sesión, y con las normas y convenciones del equipo establecidas, se procedió al trabajo en sí mismo. Los requisitos deberían haber estado planteados para esta sesión, pero por un malentendido, no fue el caso; por ello, además de plantear la elaboración de los requisitos, cada integrante empezó a considerar las horas-esfuerzo de las que eran capaces.

3. ## **Sesión 3 \- 08/10/2025** {#sesión-3---08/10/2025}

* **Integrantes presentes:**  
  * David de Miguel Palomino  
  * Adrián Sánchez Galera  
  * Carmen Torres Oliva  
  * José Manuel de Torres Domínguez  
  * Samuel Monasterio Pérez  
* **Actividades realizadas durante la sesión:**

  En esta sesión, el equipo comenzó la elaboración de los archivos de ProjectLibre, considerando los requisitos e historias de usuario que se elaboraron con anterioridad. 
