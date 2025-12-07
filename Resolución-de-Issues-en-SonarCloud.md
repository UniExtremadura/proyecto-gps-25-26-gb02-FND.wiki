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
[https://github.com/dmiguelp/proyecto-gps-25-26-gb02-TPP-SonarCloud](https://github.com/dmiguelp/proyecto-gps-25-26-gb02-TPP-SonarCloud)

Enlace a SonarQube (TPP)
[https://sonarcloud.io/project/overview?id=dmiguelp_proyecto-gps-25-26-gb02-TPP-SonarCloud](https://sonarcloud.io/project/overview?id=dmiguelp_proyecto-gps-25-26-gb02-TPP-SonarCloud)

Repositorio Proveedor de Tracks (PT)  
[https://github.com/sKaiZk/proyecto-gps-25-26-gb02-PT-SonarCloud](https://github.com/sKaiZk/proyecto-gps-25-26-gb02-PT-SonarCloud)

Enlace a SonarQube (PT)  
[https://sonarcloud.io/project/overview?id=sKaiZk\_proyecto-gps-25-26-gb02-PT-SonarCloud](https://sonarcloud.io/project/overview?id=sKaiZk_proyecto-gps-25-26-gb02-PT-SonarCloud)

# 2\. SonarCloud de Frontend (FND)


# 3\. SonarCloud de Sesiones y Usuarios (SYU)


# 4\. SonarCloud de Temas y Artistas (TYA)


# 5\. SonarCloud de Tienda y Pasarela de Pago (TPP)

## TPP

Para cada issue resuelta se ha creado una rama llamada `hotfix/"nombre-issue"` y se han realizado los commits pertinentes con su merge `--no-ff` correspondiente a la rama main. Cada mensaje escrito consta de `"fix: [descripción]"`.

### Análisis Inicial

En el primer análisis el proyecto estaba en el siguiente estado:

![Figura X. 35 issues en primer análisis](<img width="886" height="328" alt="image" src="https://github.com/user-attachments/assets/95dc4428-eb2f-4871-a4fb-49da809bddc0" />)

_Figura X. 35 issues en primer análisis_

---

## Primer Commit TPP

![Figura X. Primera issue solucionada](<img width="886" height="326" alt="image" src="https://github.com/user-attachments/assets/7b694248-339f-4a0f-a28b-6c06133a92a3" />)

_Figura X. Primera issue solucionada_

Se ha creado la rama `hotfix/rename-dbconectar`. En el primer commit se ha solucionado la issue **"Rename function "dbConectar" to match the regular expression ^[a-z_][a-z0-9_]*$."**, solucionando a la vez otras issues similares relacionadas con la nomenclatura de funciones.

![Figura X. Código modificado Primer Commit TPP](<img width="894" height="55" alt="image" src="https://github.com/user-attachments/assets/66e35940-59d8-46c7-9d77-390a0c6553f5" />)

_Figura X. Código modificado Primer Commit TPP._

![Figura X. Resultado visual en SonarCloud](<img width="886" height="104" alt="image" src="https://github.com/user-attachments/assets/054fbc46-3821-4fe1-86f3-ce0429092ae2" />)

_Figura X. Resultado visual en SonarCloud_

Con esto finaliza el primer "issue" para TPP, pasando de igual forma a los demás con el mismo procedimiento: crear una rama para el nuevo issue, commit y merge `--no-ff` a la rama main. Se mostrará el análisis de SonarCloud después de cada commit.

---

## Segundo Commit TPP

Se ha creado la rama `hotfix/Add-replacement-fields-or-use-a-normal-string-instead-of-an-f-string`. En el segundo commit se ha solucionado la issue **"Add replacement fields or use a normal string instead of an f-string"**.

![Figura X. Código resuelto del segundo commit TPP](<img width="885" height="538" alt="image" src="https://github.com/user-attachments/assets/28b25b82-ccba-420b-9e82-263c27284a70" />)

_Figura X. Código resuelto del segundo commit TPP._

Posteriormente se obtuvieron los siguientes resultados:

![Figura X. Análisis de SonarQube después del segundo Commit para TPP](<img width="886" height="206" alt="image" src="https://github.com/user-attachments/assets/6e4c87d2-4fa9-45d5-a412-5025931fc9e7" />)

_Figura X. Análisis de SonarQube después del segundo Commit para TPP._

Había varias issues iguales con este nombre, así que se resolvieron varias de la misma índole sobre diferentes archivos del repositorio.

---

## Tercer Commit TPP

Se ha creado la rama `hotfix/Define-a-constant-instead-of-duplicating-this-literal`. En el tercer commit se ha solucionado la issue **"Define a constant instead of duplicating this literal \"Error al conectar con la base de datos\""**.

![Figura X. Código arreglado para commit 3 de TPP](<img width="885" height="596" alt="image" src="https://github.com/user-attachments/assets/59fc0997-ab09-4b49-a414-5845a6a24005" />)

_Figura X. Código arreglado para commit 3 de TPP._

![Figura X. Análisis de SonarQube después del tercer Commit para TPP](<img width="886" height="104" alt="image" src="https://github.com/user-attachments/assets/25161b1c-0b6b-4de7-aadb-bad69d95b418" />)

_Figura X. Análisis de SonarQube después del tercer Commit para PT._

---

## Cuarto Commit TPP

Se ha creado la rama `hotfix/Return-a-value-of-type-connection`. En el cuarto commit se ha solucionado la issue **"Return a value of type \"connection\" instead of \"NoneType\" or update function \"db_conectar\" return type hint"**.

![Figura X. Código cambiado cuarto Commit TPP](<img width="733" height="159" alt="image" src="https://github.com/user-attachments/assets/cba99a09-57e4-478f-9692-7bc833fb2591" />)


![Figura X. Análisis de SonarQube después del cuarto Commit para TPP](<img width="886" height="110" alt="image" src="https://github.com/user-attachments/assets/4d7d10cb-7a74-4ab2-b4f8-3186c563e56c" />)

_Figura X. Análisis de SonarQube después del cuarto Commit para TPP._

---

## Resultado Final

A continuación, se muestra la gráfica final, detallando el instante antes de resolver las issues, y después de resolverlas:

![Figura X. Gráfica final issues resueltas TPP](<img width="886" height="796" alt="image" src="https://github.com/user-attachments/assets/8a490af3-ce8b-43fa-ac58-d24a69985c04" />)

_Figura X. Gráfica final issues resueltas TPP._

Como se puede apreciar de las 35 issues que había en un principio, se han resuelto unas 14. Al finalizar el trabajo, el proyecto presenta una mejor calidad de código según los estándares de SonarCloud.

Todas las issues resueltas han sido del tipo de **"Mantenibilidad"**. El estado del repositorio que se puede observar en SonarCloud es el siguiente:

![Figura X. Estado del repositorio TPP tras issues resueltas en SonarCloud](<img width="886" height="233" alt="image" src="https://github.com/user-attachments/assets/d168c561-9d2e-439a-8282-bdfbe7459ed8" />)

_Figura X. Estado del repositorio TPP tras issues resueltas en SonarCloud._

Tras estas gráficas y análisis finaliza la modificación del repositorio TPP, completando así los cuatro commits requeridos, solucionando un total de **14 issues en 4 commits**, generando el siguiente gráfico en red:

![Figura X. Gráfico en red resultante en GitHub](<img width="886" height="547" alt="image" src="https://github.com/user-attachments/assets/94bc6b18-a78c-4009-9b86-a6c7e110747a" />)

_Figura X. Gráfico en red resultante en GitHub._

Los cambios realizados para arreglar esas issues se ven reflejados realmente en estas GitHub Actions:

![Figura X. Actions ejecutadas al realizar los commits sobre TPP](<img width="886" height="449" alt="image" src="https://github.com/user-attachments/assets/0e274881-3373-4e49-b596-221ea852d17e" />)

_Figura X. Actions ejecutadas al realizar los commits sobre TPP._



---

## Resumen

- **Issues iniciales:** 35
- **Issues resueltas:** 14
- **Commits realizados:** 4
- **Tipo de issues:** Mantenibilidad
- **Metodología:** Creación de ramas `hotfix/`, commits con formato `fix:` y merge `--no-ff` a main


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