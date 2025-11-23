# 1\. Introducción {#1.-introducción}

El objetivo de esta práctica ha sido enlazar la aplicación de *Jira* con el desarrollo del proyecto. A partir de los repositorios de la organización UEX en Github, trata de relacionar cada commit de una tarea a su equivalente en Jira para que la aplicación registrase el proceso de desarrollo.

Este ejercicio constituye la tercera entrega y toma como base el proyecto de *Jira* elaborado en la anterior entrega, con las historias de usuario y tareas ya creadas.

# 2\. Inclusión y análisis de informes de Jira {#2.-inclusión-y-análisis-de-informes-de-jira}

En la anterior entrega para la práctica 2, los únicos informes disponibles a los que había acceso eran el Informe de diagrama de flujo acumulado y cierta información resumida del proyecto. 

Determinamos que no iba a ser posible llegar a las metas propuestas por los Sprints en el tiempo establecido, especialmente si se tenía en cuenta la distribución de tareas en la asignatura con la que se comparte el proyecto. Por esta razón, y debido a que se mencionó en clase que esta era una posibilidad, se decidió que sería más viable subir todos los commits de una sola vez.  
Por esta razón, los diagramas reflejan el pequeño marco de tiempo en el que se han “realizado” las tareas (que, puesto en tiempo real, se extendería a lo largo de las semanas que se dispusieron).

El diagrama de flujo acumulado, también realizado en la anterior entrega, refleja este aspecto de forma bastante clara. Este es el diagrama que obtuvimos en la práctica 2:

<img width="886" height="329" alt="image" src="https://github.com/user-attachments/assets/754038ff-8b9b-4458-9ea1-8795f476f7bd" />

Mientras que este es el diagrama que hemos obtenido en esta práctica 3:

<img width="886" height="469" alt="image" src="https://github.com/user-attachments/assets/7a63aef5-b76a-4884-81e4-b02de6ac2cea" />

Como se puede observar, las actividades en progreso (fina linea azul) y actividades completas (color verde) suben en pico al final, aunque las tareas ya estuviesen planteadas desde antes. 

La misma lógica se aplica para los 3 gráficos **burn-up**, que registran la actividad de tareas completas y, efectivamente, reflejan el punto presentado anteriormente.

Sprint 1:

<img width="886" height="518" alt="image" src="https://github.com/user-attachments/assets/2a20fba3-aae8-487e-96c2-2a73f3f3a449" />

Sprint 2:

<img width="886" height="506" alt="image" src="https://github.com/user-attachments/assets/b10ee2b9-8182-4825-86ad-14aad0fd5941" />

Sprint 3:

<img width="886" height="493" alt="image" src="https://github.com/user-attachments/assets/2e2d250d-d54b-4010-bc26-9da5e0ff4a54" />

Los informes de **trabajo pendiente** representan el trabajo pendiente. En nuestro caso son la inversa de los tres gráficos anteriormente mostrados y muestran básicamente la misma información.

Por otra parte, podemos observar el **informe de velocidad** que nos muestra las diferentes cargas de trabajo entre los tres sprints, así como el tiempo estimado para cada uno de ellos, el promedio y la cantidad de trabajo completado en cada uno.

<img width="886" height="503" alt="image" src="https://github.com/user-attachments/assets/b4d9fc07-adc6-4dde-9f76-37a63c3524d5" />

	Una vez que se han finalizado todos los Sprints, podemos obtener el resumen de la finalización del proyecto, encontrando el número de las tareas finalizadas, las últimas actualizaciones, y finalmente el gráfico del resumen de estado, en el cual anteriormente se podían visualizar las tareas pendientes, las tareas en curso y las completadas, pero actualmente solo se pueden visualizar todas ellas como completas.

<img width="886" height="642" alt="image" src="https://github.com/user-attachments/assets/5569e77f-70d1-4b35-b292-d8471c2b437a" />

# 3\. Configuración de la conexión GitHub {#3.-configuración-de-la-conexión-github}

La estructura del proyecto en Github consta en 5 repositorios, uno para cada microservicio:

* **Sesiones y Usuarios** (SYU)  
* **Recomendaciones y Estadísticas** (SRE)  
* **Temas y Artistas** (TYA)  
* **Tienda y Pasarela de Pago** (TPP)  
* **Proveedor de Tracks** (PT)

Existen **dos versiones** de cada repositorio, el \<\<oficial\>\> adherido a la organización de la Universidad de Extremadura; y el de \<\<trabajo\>\>, que es privado y contiene pruebas en sucio y con commits que no cumplen la nomenclatura correcta.

En cuanto al funcionamiento de cada microservicio, se conecta con su propia base de datos. A su vez, cada microservicio se comunica en base a peticiones HTTP con otros microservicios. Por último, el frontend se comunica con estos microservicios. Como “cerebro” entre estos microservicios se encuentra el Front End, que coordina la ejecución de estas peticiones y provee la interfaz gráfica al usuario.

<img width="513" height="364" alt="image" src="https://github.com/user-attachments/assets/ebe8e5d7-5ac9-4283-b65c-f90cced4ef4c" />

Tras recibir el permiso de la organización para conectar Jira con nuestros repositorios asignados, el SM (Adrían Sanchez Galera) inició la rama develop para cada una, se le aplicó las protecciones a MAIN y DEVELOP, y se fue iniciando cada uno de los sprints, adjuntando los commits realizados de los repositorios privados a los de la organización, usando una nomenclatura compatible con los SMARTCOMMITS para poder enlazarlos a su vez con los de Jira.

La nomenclatura en cuestión es:  
**SCRUM-\<ID\_JIRA\> \<TIPO\_INCIDENCIA\>-\<ID\_PROJ.LIBRE\> \<NOMBRE\_INCIDENCIA\>**

Donde:  
	\- **HU**: Historia de Usuario  
	\- **ST**: Subtarea

En cuanto a la organización de cómo se realizaron las tareas e historias de usuario en el Github, todas las historias de usuario se realizaron creando ramas partiendo de develop, y dentro de estas ramas se hacen los commits para satisfacer las diferentes tareas dentro de cada una de las historias de usuario.

Finalmente, se hace un merge \+ squash en modo Pull Request contra develop, que debe ser aprobado por al menos un miembro adicional del equipo para confirmar el Pull Request.

Cuando todas las historias de usuario para todos los sprints se han satisfecho, finalmente se hace merge \+ squash con Pull Request de develop contra MAIN.