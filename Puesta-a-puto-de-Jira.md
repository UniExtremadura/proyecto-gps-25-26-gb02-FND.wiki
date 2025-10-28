# 1\. Introducción

El objetivo de esta práctica ha sido trasladar la planificación inicial del proyecto, previamente desarrollada en ProjectLibre, a la herramienta de gestión Jira Software. Con ello, se busca aplicar los principios de gestión del progreso del desarrollo de software SCRUM en un entorno colaborativo y ágil, familiarizando al equipo con las funcionalidades de Jira: definición de épicas, tareas, subtareas, sprints y seguimiento del avance.

Este ejercicio constituye la segunda entrega y toma como base la planificación elaborada en la Práctica 1, manteniendo los mismos requisitos y estructura general del proyecto.

# 2\. Proceso de traslado de la planificación desde ProjectLibre a Jira

## 2.1 Creación de la organización y del proyecto

El primer paso fue crear una organización en Jira con el formato indicado por la práctica: **GB02-GPS25**.  
Posteriormente, se creó el proyecto dentro de esta organización con el mismo nombre, seleccionando la plantilla “Scrum software development” para aprovechar las funcionalidades de gestión ágil y planificación en sprints.

## 2.2 Configuración inicial

Se configuró el tablero básico del proyecto, se invitó al resto de los integrantes del grupo y se les asignaron permisos de administrador.  
Esta configuración inicial permitió que todos los miembros pudieran crear, editar y seguir las tareas asignadas, manteniendo una visión compartida del progreso.

### 

## 2.3 Campos utilizados correspondientes con ProjectLibre

Para cada historia de usuario se incluyeron los **campos más relevantes** que ya existían en la planificación original de *ProjectLibre*, de forma que la información fuera consistente entre ambas herramientas.

Los campos principales utilizados fueron:

* **Nombre** → Se usará como **Nombre** en Jira.  
* **Nombre del recurso** → Se usará como **Asignación de responsable** en Jira.  
* **Trabajo** → Se usará como **Estimación original** (de tiempo) en Jira.  
* **Duración** → Se usará como **Estimación original** (de tiempo) en Jira.  
* **Inicio** → Se usará como **Fecha de inicio** en Jira.  
* **Terminado** → No se usará en Jira.  
* **Predecesores** → Se usará para coordinar las **actividades vinculadas** en Jira.  
* **Sucesores** → Se usará para coordinar las **actividades vinculadas** en Jira.

Adicionalmente, aunque no esté incluido en el Projectlibre, podemos extraer otros datos provenientes de la documentación de la anterior entrega:

* **Prioridad (MoSCoW)**  → Se usará para la **prioridad** en Jira.

La **estimación del esfuerzo** se configuró en Jira usando la unidad de **tiempo (horas/días)**, habilitando la conversión automática (1 día \= 8 horas de trabajo) para mantener la equivalencia con la planificación de *ProjectLibre*.

## 2.4 Definición de conceptos de Jira y correspondencia con la planificación de ProjectLibre

Cada categoría designada como **épica** en el proyecto definido en la práctica anterior fue trasladada a Jira como una **tarea** **épica**. Estas tareas épicas son las siguientes:

* Tareas de administración de sprints  
* Funcionalidad general de la web  
* Funcionalidades adicionales  
* Gestión de las discográficas  
* Gestión del merchandising  
* Sistema de Recomendaciones y estadísticas  
* Funcionalidad del Catálogo, Filtros y Búsqueda  
* Funcionalidad con Canciones, Álbumes y Pistas

A partir de las **historias de usuario o tareas** del cronograma de *ProjectLibre*, se crearon las **historias de usuario** correspondientes en Jira, sub dividiéndolas en **subtareas** cuando fue necesario para reflejar con mayor precisión la carga de trabajo individual.

En cuanto a las tareas de gestión de planificación de Sprints, se identifican como **tareas (Tasks)**, ya que representan actividades planificables dentro del sprint. Podemos resumirlas en las siguientes cuatro tareas:

* La **Planificación del sprint,** que se realiza al inicio de cada iteración.

* **Sprint Grooming (Backlog Refinement)** aunque tradicionalmente esta actividad se lleva a cabo de forma continua, en nuestro caso se integra dentro de los **Scrum Semanales (Weekly Scrum)** del sprint para mantener la coherencia del trabajo.

  * En estos **Scrum Semanales** se realiza una reunión semanal de seguimiento con una duración aproximada de 1 hora como máximo.

* **Sprint Review** al finalizar cada sprint, se realiza una revisión del sprint para evaluar el trabajo completado frente a los objetivos planificados.

* **Sprint Retrospective** enfocada en la mejora continua.

La definición de las **subtareas** provienen del listado de **requisitos** de la documentación del anterior proyecto, que se puede encontrar a su vez en la organización de *ProjectLibre* en forma de **subtareas** de la misma forma.

Así entonces, de forma detallada, podemos concluir que cada **tarea épica, historia de usuario y subtarea** incluye, por lo menos:

* **Nombre** de la épica/historia/subtarea, que describe de forma clara y simple de qué trata dicho concepto.

* **Codificación,** en la que encontramos dos:  
  * La codificación propia de Jira, con el esquema SCRUM-XXX  
  * La codificación según la numeración de ProjectLibre, con los tipos EP-X para las épicas, HU-X para las historias de usuario, y ST-X para las subtareas.

* **Descripción detallada** del componente, ya sea la descripción de la épica, de una historia de usuario, o del trabajo a realizar en una subtarea.

* **Etiquetas**: teniendo en cuenta las operaciones CRUD y otros aspectos del sistema podemos distinguir entre:  
  * creación  
  * usuario  
  * pista  
  * pago  
  * lectura  
  * tienda  
  * álbum  
  * discográfica  
  * carrito  
  * producto  
  * canción  
  * modificación  
  * borrado  
  * error  
  * sistema

* **Relaciones de dependencia**, en las que se define qué tareas/historias de usuario se bloquean entre sí, mediante tipos *is blocked by…* *(Sólo para las historias de usuario)*.

* **Asignación de responsables,** en el que se designa quién es la única persona responsable de llevar a cabo el desarrollo de tal tarea/historia de usuario o subtarea *(No se aplica para las tareas épicas)*.

* **Asignación de informadores,** en el que se designa quién es la persona que informó originalmente de la necesidad de desarrollar esta tarea/historia de usuario o subtarea *(No se aplica para las tareas épicas)*.

* **Sprint** al que pertenece dicha tarea/historia de usuario o subtarea *(No se aplica para las épicas)*.

Exclusivamente, para las tareas/historias de usuario:

* **Tarea épica** a la que pertenece la tarea/historia de usuario.  
* **Fecha de inicio (Start date)**, fecha en la que comienza la tarea/historia de usuario.  
* **Estimación original** de tiempo que se espera que la tarea/historia de usuario tome para completarse.  
* **Seguimiento de tiempo**, un campo calculado de Jira que muestra el progreso de la tarea en función de las horas trabajadas.

Exclusivamente, para las subtareas:

* **Prioridad** en concordancia con la clasificación **MoSCoW** desarrollada previamente en la anterior entrega. El criterio es el siguiente:  
  * Must have (Prioridad nivel 10 \- 8\)  
  * Should have (Prioridad nivel 7 \- 5\)  
  * Could have (Prioridad nivel 4 \- 2\)   
  * Won’t have (Prioridad nivel 1 \- 0\)

## 2.5 Activación de funcionalidades de Jira

Se habilitaron las siguientes funcionalidades para el proyecto:

* **Reports (Informes):** activados para poder analizar el progreso del trabajo. Aunque en esta práctica los informes no son esenciales, se prevé su uso más intensivo en la práctica 3\.

* **Backlog, List, Calendar y Sprints:** activados para permitir la planificación, visualización y gestión de los elementos del proyecto.

* **Forms:** mantenidos **desactivados**, ya que no resultan necesarios en esta fase.

* **Estimation mode:** cambiado a **Time** en lugar de *Story Points* para facilitar la correspondencia con el cronograma original.

## 2.6 Configuración de sprints y estimaciones

Se planificaron **tres sprints**, manteniendo coherencia con las iteraciones definidas en la planificación inicial.

Cada sprint tiene **cuatro actividades de gestión de sprint**, las mencionadas anteriormente, dando una suma total de **11 actividades** en total para el primer Sprint, con una duración de **97.5h**; **16 actividades** para el segundo Sprint, con una duración de **92.5h**, y **16 actividades** para el tercer Sprint, con una duración de **82.5h**.

Las tareas se distribuyeron entre los sprints de forma equilibrada, considerando la complejidad estimada y la capacidad media del equipo, que es alrededor de **93 horas** a la semana.

Las estadísticas en las que se basan estas estimaciones proceden de los cálculos que se hicieron en la entrega anterior, en concreto las estadísticas de **capacidad de trabajo** por persona y las **estimaciones de tiempo** de las actividades a desarrollar en cada una de las tareas/historias de usuario definidas.

Jira provee adicionalmente un resumen de estas mismas estadísticas, que deberían coincidir en su mayor parte con las estimadas en el Projectlibre. De ser así, indicaría que las tareas épicas, historias y subtareas añadidas están bien definidas en cuestión de organización temporal.

# 3\. Decisiones tomadas

## 3.1 Estructura organizativa y asignación de roles

Cada integrante del grupo asumió la responsabilidad de introducir los requisitos que había gestionado en ProjectLibre. Dicho esto, hablando sobre la asignación en ProjectLibre, la asignación de las tareas a los diferentes miembros del equipo no fue particularmente especial.

A cada miembro del equipo se le asignó una serie de tareas equilibradas arbitrarias, coincidiendo, generalmente, para que se mantenga un equilibrio de esfuerzo entre todos los integrantes.  
De esta forma también se mantuvo la coherencia entre las tareas planificadas inicialmente y las creadas en Jira.

Además, todos los miembros fueron configurados como administradores del proyecto para permitir la gestión compartida y la edición colaborativa.

## 3.2 Nivel de detalle de las tareas

Se decidió llegar hasta el **nivel de subtarea**, siguiendo la estructura típica de *Scrum*, en la que las épicas se dividen en historias de usuario y éstas, a su vez, en tareas o subtareas técnicas. Este nivel de granularidad permitió descomponer las historias en unidades de trabajo manejables dentro de cada sprint y asignarlas individualmente a los miembros del equipo.

## 3.3 Enlaces y dependencias

Se configuraron **enlaces entre tareas bloqueantes** pertenecientes a mismos o distintos sprints, reflejando las dependencias que ya se habían definido en *ProjectLibre*.  
Esto permitió visualizar claramente el orden de ejecución y evitar solapamientos.

## 3.4 Etiquetas y categorización

Se utilizaron **etiquetas (labels)** para identificar el tipo de tarea o módulo funcional, lo que permite tener un tablero mejor organizado y poder filtrar por conceptos más concretos.

## 

## 3.5 Campos de Jira seleccionados

En nuestro proyecto decidimos utilizar estos campos de Jira porque nos permiten mantener una gestión clara, estructurada y trazable de todo el trabajo. Al incluir un **nombre** descriptivo para cada épica, historia y subtarea, aseguramos una identificación rápida y precisa de cada elemento. La **codificación doble** (tanto la de Jira como la de ProjectLibre) nos facilita la integración entre ambas herramientas.

La **descripción detallada** de cada componente nos permite con rapidez poder saber en mayor profundidad de qué trata la tarea en cuestión. Las **etiquetas** nos ayudan a clasificar las tareas según su función o ámbito dentro del sistema (por ejemplo, CRUD o componentes específicos), lo que mejora la organización y la búsqueda.

Las **relaciones de dependencia** son esenciales para coordinar correctamente el orden de desarrollo y evitar bloqueos no previstos. La **asignación de responsables e informadores** garantiza una gestión clara de roles y comunicación, evitando duplicidades y confusiones.

La organización en 3 **sprints** y la **asociación de las tareas con tareas épicas** permite estructurar el trabajo de forma ágil y mantener la trazabilidad entre niveles de detalle. Los campos de **fecha de inicio**, **estimación original** y **seguimiento de tiempo** nos proporcionan control del tiempo sobre la planificación, el progreso y el rendimiento del equipo.

Finalmente, la **prioridad MoSCoW** aplicada a las subtareas nos ayuda a enfocar el esfuerzo en lo más importante, optimizando los recursos y asegurando que el producto final cumpla con los requisitos esenciales. En conjunto, estos campos nos ofrecen una gestión integral, ágil y alineada con los objetivos del proyecto.

# 4\. Resultados y análisis

## 4.1 Resumen de los resultados

Con el fin de facilitar la trazabilidad entre los elementos de planificación se definieron unos ***work types*** específicos. Podemos resumir entonces en que el proyecto en Jira quedó estructurado de la siguiente manera:

* **3 sprints** con duración estimada equivalente a las iteraciones de la planificación original.  
* **8 tareas épicas principales**, en las que organizar las diferentes historias de usuario.  
* **31 historias de usuario (HU-?) o tareas** distribuidas en cada sprint.  
* **4 tareas de gestión de Scrum (GEST-SPR-?)** por cada sprint, con un total de **12** tareas.  
* **Enlaces de dependencia** entre tareas de una misma o diferente épica.  
* **Subtareas** por cada HU, y con **asignaciones individuales** por subtarea.

## 4.2 Análisis de los informes de Jira

El tablero de Backlog de SCRUM nos permitió visualizar el progreso de cada sprint y monitorear el avance individual. Es una especie de tablero Kanban, en el que poder asignar las diferentes actividades, como historias de usuarios/tareas y subtareas, a diferentes sprints.  
En los **informes de Jira** podemos observar el **Informe de diagrama de flujo acumulado**, útil para analizar la cantidad de tareas y su evolución en estado en el tiempo.

![Informe de Jira](https://imgur.com/dYY7wvV.png)

Sin embargo, nos hemos encontrado con que este diagrama muestra las actividades por su “fecha de creación” en vez de la fecha en la que comienza esa actividad. Eso significa que el diagrama no enseña realmente cómo evoluciona la cantidad de tareas con el tiempo, sino cómo se han ido añadiendo las tareas conforme las hemos ido diseñando en el Jira a lo largo de esta semana (por eso el diagrama solo se muestra desde el 15 al 24 de octubre.

Por ende, no podemos usar este diagrama para sacar conclusiones de provecho para nuestro proyecto, más allá de lo bien que se nos da introducir datos en Jira.

Adicionalmente, en el *homepage* de Jira podemos observar esta información resumida:

![Diagrama actividades](https://imgur.com/iSMUk7g.png)   ![Carga de trabajo](https://imgur.com/kxX8XQJ.png)

![Tareas totales y distribución de carga](https://imgur.com/EtJg0yz.png)

En la primera imagen podemos observar la **cantidad de tareas totales por realizar**, una mezcla del número de tareas épicas, historias de usuario o tareas y subtareas, con un total de **99** actividades en total.

En la segunda imagen podemos observar la **distribución de la** **carga de trabajo del equipo**. En ella podemos observar que un **21%** de las tareas no tienen asignado un encargado, pues representan a las actividades que deben de realizarse por todos los miembros del equipo, como son las **tareas épicas y las tareas de gestión de SCRUM**.  
En el resto de la imagen podemos ver el porcentaje de carga de trabajo para cada miembro del equipo, variando de entre un **17**% para Carmen Torres Oliva, hasta un **15%** para José Manuel de Tfanáorres Domínguez (cortado fuera de la imagen) y otros 2 integrantes más. En total, un **2%** de varianza extra entre los miembros del equipo.

En la tercera imagen podemos observar la **cantidad de actividades ordenadas por prioridad**. La mayoría de las actividades (unas **45 actividades**) están designadas con una prioridad de **Must have**. Esta categoría está compuesta principalmente por **tareas épicas**, **tareas de gestión de SCRUM** y **subtareas** provenientes de **historias de usuario** de importancia. Le sigue **Could have** con **38 actividades**, principalmente subtareas de historias de usuario. Y finalmente **Should have** con **16 actividades**, de nuevo principalmente subtareas de historias de usuario.  
Esto nos indica que la mayoría de las propuestas de tareas se deben cumplir, al mismo tiempo que existe también una porción importante de otras tareas que están en el margen de “poder” ser implementadas, si el tiempo y los recursos lo permiten.

En la cuarta imagen podemos observar la **cantidad de actividades ordenadas por tipo**. La mayoría de las actividades, como cabría esperar, son las de **subtarea**, con una cantidad del **57%.**  
Le siguen las **historias de usuario o tareas con un 31%** de las actividades, **tareas de gestión** con un **12%,** y finalmente **tareas épicas** con un **9%** de las actividades.

Todo esto nos demuestra que el proyecto parece tener una buena estructura y que progresa correctamente.

## 

# 5\. Conclusiones

El uso de *Jira* representó una mejora significativa respecto a *ProjectLibre* en cuanto a la gestión colaborativa, la trazabilidad de las tareas y la monitorización del avance del proyecto.

La propia naturaleza colaborativa en tiempo real de Jira ya supone una gran ventaja frente a ProjectLibre, que solo puede administrada por una sola persona, la que tenga el archivo del proyecto.

De aquí, podemos extraer una serie de conclusiones sobre Jira en correspondencia con nuestro proyecto:

* La metodología ágil de Jira facilita la adaptación continua del plan y el seguimiento en tiempo real.

* La posibilidad de desglosar las tareas en subtareas individuales mejora la asignación y el control de la carga de trabajo.

* Los informes automáticos y tableros visuales proporcionan una visión clara del estado del proyecto.

Al trabajar con Jira, podemos visualizar de manera clara la asignación de los recursos y el seguimiento de las tareas, lo que facilita la gestión del proyecto y la colaboración entre los miembros del equipo. Además, esta integración nos permitirá en el futuro vincular y trabajar directamente con el código alojado en GitHub, mejorando la trazabilidad entre las incidencias y los cambios realizados en el repositorio.

Por el momento no hay ningún sprint iniciado hasta el 29 de Octubre, así que existen métricas de Jira que no son posibles analizar. 

En resumen, la práctica permitió comprender de manera aplicada cómo integrar herramientas tradicionales de planificación con entornos ágiles de gestión, reforzando la importancia del trabajo colaborativo en proyectos de desarrollo de software.

# 

# 6\. Reuniones del equipo.

1. ## Sesión 4 \- 15/10/2025

* **Integrantes presentes:**

  * David de Miguel Palomino  
  * Adrián Sánchez Galera  
  * Carmen Torres Oliva  
  * José Manuel de Torres Domínguez  
  * Samuel Monasterio Pérez

* **Actividades realizadas durante la sesión:**

  En esta sesión, el equipo comenzó a preparar *Jira*, la Herramienta de Atlassian para la gestión de proyectos, orientada a la gestión de tareas y tiempos en proyectos software. Adrián Sánchez Galera creó la cuenta en jira Cloud con la versión gratuita e invitó a los demás miembros al grupo GB02-2025. Posteriormente, todos los integrantes se unieron al proyecto GB02-2025. la preparación del entorno se detalla en el documento. En esta sesión comenzamos a crear los primeros sprints y a crear las primeras historias de usuario hasta el final de la reunión.