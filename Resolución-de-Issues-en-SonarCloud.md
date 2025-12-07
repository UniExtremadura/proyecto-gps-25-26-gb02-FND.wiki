# 1\. Introducción
En esta sección dedicada a la entrega 4º de la asignatura se recogen los resultados generados por cada uno de los microservicios analizados usando la plataforma de análisis de código, SonarQube, así como los distintos _commits_ realizados y la evolución de sus estadísticas de _issues_ a lo largo de las ediciones y parches agregados al código base. Para cada uno de los microservicios se adjuntan además los enlaces de los distintos repositorios usados para cada _fork_ usado.  

> [!WARNING] 
> Nótese que, para poder tener la versión más reciente del código en Github, se ha subido un nuevo conjunto de repositorios públicos en el directorio de la Universidad de Extremadura con el mismo nombre que el anterior en combinación con el sufijo _"-SonarCloud"_. De estos repositorios con la base más reciente se ha entonces _forkeado_ el código a un repositorio personal público en la cuenta de cada uno de los integrantes del grupo.  
>  
> Los enlaces a continuación son a estos repositorios personales públicos.

Repositorio del frontend (FND)  
	
Repositorio Sesiones y Usuarios (SYU)

Repositorio Temas y Artistas (TYA)  

Repositorio Recomendaciones y Estadísticas (RYE)

Repositorio Tienda y Pasarela de Pago (TPP)  
	
Repositorio Proveedor de Tracks (PT)  
[https://github.com/sKaiZk/proyecto-gps-25-26-gb02-PT-SonarCloud](https://github.com/sKaiZk/proyecto-gps-25-26-gb02-PT-SonarCloud)

Enlace a SonarQube (PT)  
[https://sonarcloud.io/project/overview?id=sKaiZk\_proyecto-gps-25-26-gb02-PT-SonarCloud](https://sonarcloud.io/project/overview?id=sKaiZk_proyecto-gps-25-26-gb02-PT-SonarCloud)

# 2\. SonarCloud de Frontend (FND)


# 3\. SonarCloud de Sesiones y Usuarios (SYU)


# 4\. SonarCloud de Temas y Artistas (TYA)


# 5\. SonarCloud de Proveedor de Tracks (PT)


# 6\. SonarCloud de Recomendaciones y Estadísticas (RYE)


# 7\. SonarCloud de Proveedor de Tracks (PT)

Primer Commit PT:  
	En el primer commit se ha solucionado la issue “[Rename function "dbConectar" to match the regular expression](https://github.com/sKaiZk/proyecto-gps-25-26-gb02-PT-SonarCloud/commit/4a1ed9df9882bd950328b1c92c6b490c680e1f6b)”, solucionando a la vez aquellos casos para “dbDesconectar”, obteniendo los siguientes resultados.  

![Figura 1](https://imgur.com/khKiqbY.png)
Github Actions tras realizar el commit.

![Figura 2](https://imgur.com/NvFe3ue.png)

Primer gráfico de “issues” resueltos para PT.

![Figura 3](https://imgur.com/CuF77b5.png)
Análisis de SonarQube después del primer Commit para PT.

Con esto finaliza el primer “issue”, pasando de igual forma a los demás con el mismo procedimiento, mostrando la gráfica y análisis para cada una de ellas:

Segundo Commit PT:  
	En el segundo commit se ha solucionado la issue “[Remove the unused function parameter "body"](https://github.com/sKaiZk/proyecto-gps-25-26-gb02-PT-SonarCloud/commit/39d28a779a5241732bcecfb688c91b88881372ee)”, para la que se obtienen las siguientes salidas:

![Figura 4](https://imgur.com/6jnYy06.png)  
Segundo gráfico de “issues” resueltos para PT.  

![Figura 5](https://imgur.com/mllqaLY.png)  
Análisis de SonarQube después del segundo Commit para PT.

Tercer Commit PT:  
En el tercer commit se ha solucionado la issue “[Define a constant instead of duplicating](https://github.com/sKaiZk/proyecto-gps-25-26-gb02-PT-SonarCloud/commit/d7e846eaaddce9e97ac9cceb3811ed7ad687ab1c)”, para la que se obtienen las siguientes salidas:   

![Figura 6](https://imgur.com/5L40ivF.png)  
Tercer gráfico de “issues” resueltos para PT. 

![Figura 7](https://imgur.com/9AcL7Ib.png)   
Análisis de SonarQube después del tercer Commit para PT.

Cuarto Commit PT:  
En el cuarto commit se ha solucionado la issue “[Remove the unused function parameter "required\_scopes"](https://github.com/sKaiZk/proyecto-gps-25-26-gb02-PT-SonarCloud/commit/382d510f0114ecf03f5c7d7b1c12532867594cf0)”, para la que se obtienen las siguientes salidas: 

![Figura 8](https://imgur.com/9Y5lm9L.png)   
Cuarto gráfico de “issues” resueltos para PT.  

![Figura 9](https://imgur.com/wr16ZKU.png)   
Análisis de SonarQube después del tercer Commit para PT.

Tras estas gráficas y análisis finaliza la modificación del repositorio PT, completando así los cuatro commits requeridos, solucionando un total de 7 issues en 4 commits, generando los siguientes Actions en el repositorio.

![Figura 10](https://imgur.com/ZYYGO43.png)   
Actions ejecutadas al realizar los commits sobre PT.