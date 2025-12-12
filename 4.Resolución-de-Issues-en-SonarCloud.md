# 1\. Introducción
En esta sección dedicada a la entrega 4º de la asignatura se recogen los resultados generados por cada uno de los microservicios analizados usando la plataforma de análisis de código, SonarQube, así como los distintos _commits_ realizados y la evolución de sus estadísticas de _issues_ a lo largo de las ediciones y parches agregados al código base. Para cada uno de los microservicios se adjuntan además los enlaces de los distintos repositorios usados para cada _fork_ usado.  

> [!WARNING] 
> Nótese que, para poder tener la versión más reciente del código en Github, se ha subido un nuevo conjunto de repositorios públicos en el directorio de la Universidad de Extremadura con el mismo nombre que el anterior en combinación con el sufijo _"-SonarCloud"_. De estos repositorios con la base más reciente se ha entonces _forkeado_ el código a un repositorio personal público en la cuenta de cada uno de los integrantes del grupo.  
>  
> Los enlaces a continuación son a estos repositorios personales públicos.

Repositorio del frontend (FND)  
[FND GitHub](https://github.com/Driox07/proyecto-gps-25-26-gb02-FND-SonarCloud)  
[FND SonarCloud](https://sonarcloud.io/project/overview?id=Driox07_proyecto-gps-25-26-gb02-FND-SonarCloud)  

Repositorio Sesiones y Usuarios (SYU)  
[SYU GitHub](https://github.com/Driox07/proyecto-gps-25-26-gb02-SYU-SonarCloud)  
[SYU SonarCloud](https://sonarcloud.io/project/overview?id=Driox07_proyecto-gps-25-26-gb02-SYU-SonarCloud)  

Repositorio Temas y Artistas (TYA)  
[TYA GitHub](https://github.com/PiporGames/proyecto-gps-25-26-TYA-SonarCloud)  
[TYA SonarCloud](https://sonarcloud.io/project/overview?id=PiporGames_proyecto-gps-25-26-TYA-SonarCloud)  

Repositorio Recomendaciones y Estadísticas (RYE)  
[RYE GitHub](https://github.com/Plumiel/proyecto-gps-25-26-gb02-RYE-SonarCloud)  
[RYE SonarCloud](https://sonarcloud.io/project/overview?id=Plumiel_proyecto-gps-25-26-gb02-RYE-SonarCloud)  

Repositorio Tienda y Pasarela de Pago (TPP)  
[TPP GitHub](https://github.com/dmiguelp/proyecto-gps-25-26-gb02-TPP-SonarCloud)  
[TPP SonarCloud](https://sonarcloud.io/project/overview?id=dmiguelp_proyecto-gps-25-26-gb02-TPP-SonarCloud)  

Repositorio Proveedor de Tracks (PT)  
[PT GitHub](https://github.com/sKaiZk/proyecto-gps-25-26-gb02-PT-SonarCloud)  
[PT SonarCloud](https://sonarcloud.io/project/overview?id=sKaiZk_proyecto-gps-25-26-gb02-PT-SonarCloud)  

# 2\. SonarCloud de Frontend (FND)  
El estado inicial del proyecto, al momento de realizar la integración de SonarCloud era el siguiente:
<img width="365" height="187" alt="image" src="https://github.com/user-attachments/assets/f0fb085d-3321-47a6-b183-c91eba292e85" />

## 1. Severidad alta: Define a constant instead of duplicating this literal...
Este problema se reporta repetidas veces en todo el código debido a que en lugar de crear constantes con los mensajes de error o información que se repetirán con frecuencia para poder referenciarlas, se repiten una y otra vez.
<img width="1124" height="138" alt="image" src="https://github.com/user-attachments/assets/949b0a05-b85c-4967-a6e1-19f38ac7bf5c" />

Se ha solucionado mediante la creación de una clase en la que se definen constantes con los mensajes de error que se repetirán de forma habitual, y sustituyendo los literales duplicados por referencias a estas constantes.
<img width="866" height="631" alt="image" src="https://github.com/user-attachments/assets/f621b971-dca3-4a1b-a507-b72882d269e5" />

Tras realizar el cambio en la rama **hot-fix/define-constants-instead-of-duplicating-literals**, los resultados son los siguientes:
<img width="1116" height="136" alt="image" src="https://github.com/user-attachments/assets/07e348b1-5eda-43c2-bbc1-5bac679e146b" />
Se han solucionado 22 problemas y han aparecido 11 nuevos.

## Descenso en el gráfico
<img width="652" height="575" alt="image" src="https://github.com/user-attachments/assets/b1dff11f-a747-40c4-a915-7516474f1f1b" />  

Se puede ver que tras arreglar ese problema, el gráfico de **issues** ha comenzado a bajar.

# 3\. SonarCloud de Sesiones y Usuarios (SYU)
Para cada issue resuelta se ha creado una rama llamada **hot-fix/\<nombre-del-issue\>** en la cual se han realizado los cambios necesarios para solucionar dicho problema. Al commit realizado para solucionar el problema se le da como descripción la dada por SonarQube al analizar el código. Por ejemplo: “*Use try-with-resources or close this "PreparedStatement" in a "finally" clause.*“

Una vez solucionado el problema en la rama creada para el propósito, se realiza un **merge \--no-ff** para llevar estos cambios a main. 

Al realizar un primer análisis, sólo mostraba dos problemas repetidos varias veces, de tipo *blocker*. 

<img width="583" height="309" alt="image" src="https://github.com/user-attachments/assets/46f21424-c820-4aa2-af6b-ec430d23b375" />

El primero de ellos era:  
*“*Use try-with-resources or close this "PreparedStatement" in a "finally" clause.“

<img width="886" height="104" alt="image" src="https://github.com/user-attachments/assets/01cb0821-6a54-4f73-87da-d592ab486f90" />

El segundo:

*“Use try-with-resources or close this "Statement" in a "finally" clause.”*

<img width="886" height="107" alt="image" src="https://github.com/user-attachments/assets/464efab8-c712-46be-a41a-a8ddb3054612" />

Ambos estaban repetidos hasta haber un total de 39 problemas, por lo que se ha procedido a solucionar el primero de ellos.

## 1. Blocker Issue: Use try-with-resources or close this "PreparedStatement" in a "finally" clause.

Se ha solucionado en la rama *“hot-fix/close-prepared-statement-in-finally”*. Tras realizar el arreglo y hacer merge a la rama principal, se ha vuelto a analizar el proyecto, y han aparecido una gran cantidad de problemas de diversos tipos.

<img width="453" height="225" alt="image" src="https://github.com/user-attachments/assets/471fd82a-11ae-49b7-a4cd-2f8b8b6898e6" /><img width="367" height="392" alt="image" src="https://github.com/user-attachments/assets/f89cc834-4c3a-4611-a6c0-5b63aff85feb" />

Se puede ver que se incumplen tres condiciones importantes, y que además ahora existen muchos problemas nuevos.

## 2. Blocker Issue: Use try-with-resources or close this "Statement" in a "finally" clause.

Este problema es similar al primero resuelto, y se repite un total de xx veces a lo largo del código, la solución es tan sencilla como cerrar el *statement* en la cláusula *finally* durante las consultas a la base de datos en los *DAO* del proyecto.

<img width="886" height="107" alt="image" src="https://github.com/user-attachments/assets/cab0e276-6570-4fbe-a049-464cde6786d6" />

Tras realizar dicho cambio en la rama *“hot-fix/close-statement-in-finally”* se ha efectuado el *commit* con el mensaje del *issue* como descripción, y se ha hecho *merge* con main.

Este *fix* ha dado como resultado:

<img width="886" height="107" alt="image" src="https://github.com/user-attachments/assets/bdadf714-1310-49ce-a901-344b27378c74" />

36 problemas solucionados, han surgido 6 nuevos.

## 3. Blocker Issue: ResultSet indices start at 1\.

Este problema, que se reporta 4 veces tiene origen en el mismo fichero, y se debe a que por error se ha utilizado el índice 0 para acceder a los resultados de una consulta, pero el índice de los resultados empieza por 1\.

<img width="886" height="110" alt="image" src="https://github.com/user-attachments/assets/92f5b10d-a197-4bf4-818b-b1384d9a92d6" />

Esto se soluciona sencillamente cambiando el 0 por un 1 en el código. Dicha solución se ha aplicado en la rama *“hot-fix/result-set-indices-start-at-1”*. Tras hacer el merge, se ha obtenido como resultado:

<img width="886" height="107" alt="image" src="https://github.com/user-attachments/assets/aa6aa660-7c43-448c-8a93-84dcc6c5d87f" />

Se han solucionado 4 problemas, y no han aparecido problemas nuevos.

## 4. Blocker Issue: Change this code to not construct the path from user-controlled data.

Este problema se reporta tres veces en el mismo fichero de código, el cual se encarga de gestionar las imágenes en base 64\.

<img width="886" height="106" alt="image" src="https://github.com/user-attachments/assets/4d532908-7639-41a1-bfe9-eb3d3c081ff6" />

El problema es que se pueden realizar *path-injections* en el nombre de usuario, que irían directos al método que se encarga de guardar la imagen del usuario usando su *username*, en el cuál podría existir dichos *path-injections*.

La solución ha sido añadir un método que se encarga de *“sanear”* los nombres de usuario, para que en caso de entrar un nombre de usuario que podría causar problemas, este sea tratado de manera que no se de ningún tipo de perjuicio.

<img width="886" height="99" alt="image" src="https://github.com/user-attachments/assets/312ba280-6c77-45c2-bfde-9ac74ec22b83" />

Ahora cualquier nombre de usuario pasa por el *“saneador”* antes de utilizarse para construir directorios.

Tras solucionar el problema en la rama *“hot-fix/not-construct-path-from-user-controlled-data”*, se ha hecho *merge* a main. Los resultados han sido:

<img width="886" height="110" alt="image" src="https://github.com/user-attachments/assets/730dd956-5199-4352-a882-ae969b1efd95" />
Se han solucionado 3 problemas, y no han aparecido nuevos.

En este punto, los problemas con severidad *Blocker* han sido eliminados, no existiendo ninguno de ellos.

## 5. Severidad alta: Define a constant instead of duplicating this literal…

Este problema se reporta una gran cantidad de veces, y el motivo es que algunas expresiones de tipo cadena se repiten muchas veces al imprimir, en lugar de definirse una vez como una constante y posteriormente referenciarse.

<img width="886" height="106" alt="image" src="https://github.com/user-attachments/assets/5413651c-d4b0-45af-b2bf-5a91428f3075" />

La solución es tan sencilla como definir constantes para cada literal que se repita una cantidad considerable de veces y utilizar dichas constantes. Este problema ha ocurrido en los mensajes de error, que habitualmente imprimen texto idéntico en diferentes casos.

Para solucionarlo, se ha creado una clase “*ErrorMessages”* en la cual se han definido los mensajes de error posibles, a los cuales se les hace referencia para mostrarlos cuando es necesario.

<img width="886" height="475" alt="image" src="https://github.com/user-attachments/assets/358a4969-340b-4421-b295-df36183460eb" />

Tras implementar la solución en la rama *“hot-fix/constants-instead-of-duplicated-literals”*, se ha obtenido el siguiente resultado:

<img width="886" height="112" alt="image" src="https://github.com/user-attachments/assets/6fdc5eb1-e674-4d9e-a745-8990f360dd89" />

Se han solucionado 9 problemas pero han aparecido 4 nuevos.

## Estado del proyecto tras aplicar los *fixes*

Como se puede ver en el gráfico, tras realizar estos 5 *fixes*, que el número de *issues* se ha visto ligeramente disminuido. Por cada *fix* aplicado se han reducido más de uno y además, en las dos ocasiones en las que se han producido problemas nuevos, el número de estos ha sido inferior al número de problemas solucionados.

<img width="464" height="409" alt="image" src="https://github.com/user-attachments/assets/fbc3f934-f2a8-429e-8177-c5fcba395941" />

También se puede observar que tras los arreglos, se ha pasado de incumplir 3 condiciones a incumplir 2\. Además el ratio de duplicidad se ha visto reducido de un 60.41% a un 45.49%.

<img width="419" height="388" alt="image" src="https://github.com/user-attachments/assets/e350dc00-2d10-4b96-8bc8-f03cdbf6b960" />

## Historial de *workflow runs*
Se puede observar cómo se ha realizado el análisis del proyecto tras cada *merge* a la rama principal desde ramas en las que se aplicaron *fixes*.  
<img width="886" height="261" alt="image" src="https://github.com/user-attachments/assets/f28ae30f-bc74-48c0-9483-becc45a4f96b" />

# 4\. SonarCloud de Temas y Artistas (TYA)  
Inicialmente la salud del repositorio reportado por SonarCloud es la siguiente:  
<img width="1188" height="795" alt="image" src="https://github.com/user-attachments/assets/cd75ebc7-de71-4c4e-9779-9ca8cf382ce9" />
> [!NOTE] 
> La reducción de _issues_ que se puede notar en la gráfica inicial es fruto de una previa limpieza del repositorio, eliminando los tests de la API basados en Python, entre otras especificaciones, esquemas SQL y documentación adicional.  
>  
> El _commit_ de la limpieza se encuentra es el siguiente:  
> [Commit 741c87988b0430ace78091477487760a425e3418](https://github.com/UniExtremadura/proyecto-gps-25-26-TYA-SonarCloud/commit/741c87988b0430ace78091477487760a425e3418)  
  
He escogido los 4 primeros _issues_ más importantes marcados en el reporte de salud de SonarCloud y me he dispuesto a parchearlos:  

## _Issue_ 1: Avoid expanding secrets in a run block
Esto no es un _issue_ como tal, sino un problema de seguridad crítico, catalogado como _issue_ de categoría _Low_. Aparentemente el script de compilación de .NET de SonarCloud viene con problemas de seguridad, lo cual es _curioso_, por decirlo de alguna manera.  
<img width="1165" height="609" alt="image" src="https://github.com/user-attachments/assets/5ba1951d-f8f2-469c-9d87-86e6e04fe749" />
Se han corregido los problemas actualizando el código para evitar este fallo.  
<img width="1304" height="207" alt="image" src="https://github.com/user-attachments/assets/77af585a-9ec6-4f16-b749-fb3d1e4dce26" />
Y tras el análisis de SonarCloud, se procede al merge correcto con la rama MAIN.  
<img width="944" height="604" alt="image" src="https://github.com/user-attachments/assets/e307e866-e40c-4fe3-a4c5-360b0c07bd67" />
> [!NOTE] 
> Rama del _issue_: [SonarCloud-ISSUE-1-Security-Hotspot](https://github.com/PiporGames/proyecto-gps-25-26-TYA-SonarCloud/tree/SonarCloud-ISSUE-1-Security-Hotspot)

## _Issue_ 2: Switch this use of the '+' operator to the '&'.  
Este _issue_ de mantenibilidad categoría _High_ indica que se debería usar `&` en vez de `+` para concatenar Strings.  
Esto es porque `&`, a parte de concatenar, realiza una conversión a _string_ para cada uno de las variables presentes en la concatenación de forma automática, si es posible.  
El operador `+` no realiza esta conversión automática.  
<img width="580" height="235" alt="image" src="https://github.com/user-attachments/assets/9c83904e-f3ef-489b-8ab2-8ae16d08a6ac" />  
<img width="1180" height="215" alt="image" src="https://github.com/user-attachments/assets/ba4b3f5f-52da-48df-a10b-ee16eb30b5fb" />  
He corregido todas las instancias de este error en el programa y, tras el análisis de SonarCloud, se procede al merge correcto con la rama MAIN.  
<img width="947" height="666" alt="image" src="https://github.com/user-attachments/assets/b11de73f-c463-48c2-a94c-a2ef416381b0" />
> [!NOTE] 
> Rama del _issue_: [SonarCloud-ISSUE-2-Switch-this-use-of-the-+-operator-to-the-&](https://github.com/PiporGames/proyecto-gps-25-26-TYA-SonarCloud/tree/SonarCloud-ISSUE-2-Switch-this-use-of-the-%2B-operator-to-the-%26)

## _Issue_ 3: Configure 'Option Strict On' for assembly 'tya'
Este _issue_ de mantenibilidad categoría _Medium_ indica que se debe activar la opción de _casteo_ estricto en Visual Basic .NET.
Esto es debido a que, de otra forma, se permitiría el uso indebido de variables sin asignación aparente de un tipo, lo cual podría permitir el escenario de que una variable tuviese un valor no válido para castear en el momento de ejecución.  
<img width="1158" height="495" alt="image" src="https://github.com/user-attachments/assets/ec2c0ab4-8487-4b15-b9a4-58910a8f1411" />  
Añado la corrección necesaria (y confirmo que compila bien)  
<img width="955" height="404" alt="image" src="https://github.com/user-attachments/assets/b9a594be-f69e-4166-8482-f29fe9259005" />  
<img width="914" height="312" alt="image" src="https://github.com/user-attachments/assets/adcf9725-b57d-489c-9978-4483c8da0d26" />  
Y tras el análisis de SonarCloud... Falla.  
<img width="961" height="550" alt="image" src="https://github.com/user-attachments/assets/f9662673-96d6-41b8-aa5f-af4db0f23a86" />  
Aquí SonarCloud le apeteció AHORA analizar la contraseña de la conexión con la base de datos. El servidor está localizado en una red VPN privada, por lo que no es un riesgo de seguridad. No es un riesgo de seguridad como tal, pero hace que falle el proyecto. Se procede al merge correcto con la rama MAIN y lo corregiremos más adelante si vuelve a salir el problema.  

> [!NOTE] 
> Rama del _issue_: [SonarCloud-ISSUE-3-Configure-Option-Strict-On-for-assembly-tya](https://github.com/PiporGames/proyecto-gps-25-26-TYA-SonarCloud/tree/SonarCloud-ISSUE-3-Configure-Option-Strict-On-for-assembly-tya)  

## _Issue_ 4: "password" detected here, make sure this is not a hard-coded credential.
Este _issue_ de autenticación categoría _High_ indica que se han encontrado credenciales _hardcodeadas_ en el código.  
Esto ocurre para el _String_ de conexión con la base de datos. No es realmente un problema grave, pues como hemos mencionado antes, realmente no es un riesgo para la seguridad en nuestro caso, pero aún así podemos adoptar medidas de seguridad más eficaces para futuros usos que se le pueda dar a este software.  
<img width="1189" height="686" alt="image" src="https://github.com/user-attachments/assets/745fa76b-3a4f-4ac7-a5dd-f142e38e4ded" />  
Para corregir esto, cambio la lógica del programa y muevo las credenciales a un archivo diferente que no se sube al repositorio, pero del que se hace referencia desde el programa. También añado un archivo de configuración de ejemplo.  
<img width="1393" height="700" alt="image" src="https://github.com/user-attachments/assets/8213be6a-fc6c-43c1-9d99-9aaa7bab40d1" />  
<img width="1385" height="837" alt="image" src="https://github.com/user-attachments/assets/f545127c-8f8d-4381-8a5e-2864719b40e9" />  
<img width="662" height="335" alt="image" src="https://github.com/user-attachments/assets/9819a356-45ae-4ced-8cfa-7ae2876cb441" />  
Tras el análisis de SonarCloud, se procede al merge correcto con la rama MAIN.  
<img width="946" height="668" alt="image" src="https://github.com/user-attachments/assets/1bdcc422-abb1-438f-a06d-95af12536fd3" />  

> [!NOTE] 
> Rama del _issue_: [SonarCloud-ISSUE-4-password-detected-here-make-sure-this-is-not-a-hard-coded-credential](https://github.com/PiporGames/proyecto-gps-25-26-TYA-SonarCloud/tree/SonarCloud-ISSUE-4-password-detected-here-make-sure-this-is-not-a-hard-coded-credential)

## Resultado final
La salud del proyecto una vez terminado las ediciones es la siguiente:  
<img width="1169" height="802" alt="image" src="https://github.com/user-attachments/assets/4806bdd2-89dd-4966-8d68-27e01b0e36ce" />  
Como se puede ver en la imagen, el proyecto está sano. Se han arreglado problemas importantes de seguridad y otros problemas menores.  
En la gráfica podemos ver que los _issues_ bajan cuando hacemos los parches. Omitiendo el primer salto, que es al eliminar los archivos de depuración, documentación, etc. nos posicionamos en 162 _issues_. Después de aplicar los 4 parches, nos quedamos con 155 _issues_.  
Dando un total de 8 _issues_ resueltas + 1 _issue_ nuevo (véase merge de parche 4) = 7 _issues_ arreglados.
> [!IMPORTANT] 
> Puesto que los test de unidad no son obligatorios en esta asignatura, se han desactivado como requerimiento obligatorio en el cómputo de la salud de SonarCloud. De otra forma, SonarCloud reportaría que el proyecto no está listo debido a fallos de cobertura de código.


# 5\. SonarCloud de Tienda y Pasarela de Pago (TPP)

Para cada issue resuelta se ha creado una rama llamada `hotfix/"nombre-issue"` y se han realizado los commits pertinentes con su merge `--no-ff` correspondiente a la rama main. Cada mensaje escrito consta de `"fix: [descripción]"`.

Análisis Inicial

En el primer análisis el proyecto estaba en el siguiente estado:

![Figura X. 35 issues en primer análisis](https://i.imgur.com/AZiS0OK.png)


_Figura X. 35 issues en primer análisis_

---

Primer Commit TPP

![Figura X. Primera issue solucionada](https://imgur.com/U6bf0gp.png)

_Figura X. Primera issue solucionada_

Se ha creado la rama `hotfix/rename-dbconectar`. En el primer commit se ha solucionado la issue **"Rename function "dbConectar" to match the regular expression ^[a-z_][a-z0-9_]*$."**, solucionando a la vez otras issues similares relacionadas con la nomenclatura de funciones.

![Figura X. Código modificado Primer Commit TPP](https://imgur.com/TfZfjsk.png)

_Figura X. Código modificado Primer Commit TPP._

![Figura X. Resultado visual en SonarCloud](https://imgur.com/XJJLlZv.png)

_Figura X. Resultado visual en SonarCloud_

Con esto finaliza el primer "issue" para TPP, pasando de igual forma a los demás con el mismo procedimiento: crear una rama para el nuevo issue, commit y merge `--no-ff` a la rama main. Se mostrará el análisis de SonarCloud después de cada commit.

---

Segundo Commit TPP

Se ha creado la rama `hotfix/Add-replacement-fields-or-use-a-normal-string-instead-of-an-f-string`. En el segundo commit se ha solucionado la issue **"Add replacement fields or use a normal string instead of an f-string"**.

![Figura X. Código resuelto del segundo commit TPP](https://imgur.com/cJAbVmh.png)

_Figura X. Código resuelto del segundo commit TPP._

Posteriormente se obtuvieron los siguientes resultados:

![Figura X. Análisis de SonarQube después del segundo Commit para TPP](https://imgur.com/CrKX7Jk.png)

_Figura X. Análisis de SonarQube después del segundo Commit para TPP._

Había varias issues iguales con este nombre, así que se resolvieron varias de la misma índole sobre diferentes archivos del repositorio.

---

Tercer Commit TPP

Se ha creado la rama `hotfix/Define-a-constant-instead-of-duplicating-this-literal`. En el tercer commit se ha solucionado la issue **"Define a constant instead of duplicating this literal \"Error al conectar con la base de datos\""**.

![Figura X. Código arreglado para commit 3 de TPP](https://imgur.com/qoWcSq1.png)

_Figura X. Código arreglado para commit 3 de TPP._

![Figura X. Análisis de SonarQube después del tercer Commit para TPP](https://imgur.com/hfZjraM.png)

_Figura X. Análisis de SonarQube después del tercer Commit para PT._

---

Cuarto Commit TPP

Se ha creado la rama `hotfix/Return-a-value-of-type-connection`. En el cuarto commit se ha solucionado la issue **"Return a value of type \"connection\" instead of \"NoneType\" or update function \"db_conectar\" return type hint"**.

![Figura X. Código cambiado cuarto Commit TPP](https://imgur.com/aWDlaID.png)


![Figura X. Análisis de SonarQube después del cuarto Commit para TPP](https://imgur.com/APwNEjO.png)

_Figura X. Análisis de SonarQube después del cuarto Commit para TPP._

---

Resultado Final

A continuación, se muestra la gráfica final, detallando el instante antes de resolver las issues, y después de resolverlas:

![Figura X. Gráfica final issues resueltas TPP](https://imgur.com/OyO9Zko.png)

_Figura X. Gráfica final issues resueltas TPP._

Como se puede apreciar de las 35 issues que había en un principio, se han resuelto unas 14. Al finalizar el trabajo, el proyecto presenta una mejor calidad de código según los estándares de SonarCloud.

Todas las issues resueltas han sido del tipo de **"Mantenibilidad"**. El estado del repositorio que se puede observar en SonarCloud es el siguiente:

![Figura X. Estado del repositorio TPP tras issues resueltas en SonarCloud](https://imgur.com/lqktrUP.png)

_Figura X. Estado del repositorio TPP tras issues resueltas en SonarCloud._

Tras estas gráficas y análisis finaliza la modificación del repositorio TPP, completando así los cuatro commits requeridos, solucionando un total de **14 issues en 4 commits**, generando el siguiente gráfico en red:

![Figura X. Gráfico en red resultante en GitHub](https://imgur.com/G8q4Uth.png)

_Figura X. Gráfico en red resultante en GitHub._

Los cambios realizados para arreglar esas issues se ven reflejados realmente en estas GitHub Actions:

![Figura X. Actions ejecutadas al realizar los commits sobre TPP](https://imgur.com/s6qV5sx.png)

_Figura X. Actions ejecutadas al realizar los commits sobre TPP._



---

Resumen

- **Issues iniciales:** 35
- **Issues resueltas:** 14
- **Commits realizados:** 4
- **Tipo de issues:** Mantenibilidad
- **Metodología:** Creación de ramas `hotfix/`, commits con formato `fix:` y merge `--no-ff` a main


# 6\. SonarCloud de Recomendaciones y Estadísticas (RYE)
 
Cada issue se ha resuelto en una rama que sigue la nomenclatura “hotfix/\<nombre-del-issue\>”. En cada rama, cada commit se llamará “fix: \<nombre-del-issue\>”.  
Después, a cada rama se le hará merge con main mediante merge –no-ff. Con estas convenciones en cuenta, se prosigue a la resolución de los problemas. 

<img width="1110" height="193" alt="1" src="https://github.com/user-attachments/assets/c5b6f3ab-1c08-49c2-a745-238b77d6436b" />
<img width="666" height="620" alt="2" src="https://github.com/user-attachments/assets/b323ee44-9b2f-4c84-afff-3fe1828beccd" />


## Primer issue: Rename function “dbConectar” to match the regular expression ^\[a-z\_\]\[a-z0-9\_\]\*$.  
<img width="672" height="222" alt="3" src="https://github.com/user-attachments/assets/29ea01f5-d4a5-4ab4-8364-86ab54d7f5c2" />

El problema  aquí era que un par de funciones en el archivo db\_connection.py no seguían las convenciones de nombres correctas para python. 
<img width="1104" height="214" alt="4" src="https://github.com/user-attachments/assets/4d43996f-2a20-4ecd-9b65-8a3366e0710e" />
  
Para arreglarlo, lo único que había que hacer era cambiar el nombre de la función de dbConectar a db\_conectar. Se creó la rama hotfix/rename-function-dbconectar para hacerlo.  
Al ser problemas similares, se aprovechó este issue para solucionar la función dbDesconectar de la misma manera. Tras renombrar y cambiar los nombres donde era necesario, se hizo commit y merge a la rama principal, solventando así el primer problema.

<img width="429" height="160" alt="5" src="https://github.com/user-attachments/assets/ee2795e8-94d3-49f9-be5f-b487d320258f" />
<img width="1141" height="177" alt="6" src="https://github.com/user-attachments/assets/6f1e1298-b49c-4b35-b485-ebc85d0aa656" />


## Segundo issue: Revoke and change this password, as it is compromised.

<img width="730" height="224" alt="7" src="https://github.com/user-attachments/assets/6301227a-a39d-4f2b-a486-e00aaa22a1ee" />

El problema en este segundo issue es que ve como un problema de seguridad que la clave de la base de datos esté integrada en el código. Para solucionarlo, SonarQube sugirió obtener el dato del entorno, así que se trató de solucionar por esa ruta.   
Primeramente, se creó la rama hotfix/revoke-and-change-password y se instaló python-dotenv para poder emplear el entorno.  
<img width="551" height="108" alt="8" src="https://github.com/user-attachments/assets/b016a1be-f699-4db4-bb45-bf6b7b04f109" />


Después de eso, se crea un fichero .env que será el entorno del que se obtienen las credenciales.  
<img width="265" height="190" alt="9" src="https://github.com/user-attachments/assets/e930cd8e-a00b-4a09-a9d6-b7bde556fe5c" />

Y, finalmente, se modifica el código para acomodarlas.

<img width="493" height="431" alt="10" src="https://github.com/user-attachments/assets/e3c4286c-5499-4c4a-a1dc-adb3be249320" />

Una vez realizado, se hizo merge a main. 
Como se puede observar, este problema levantó 1 nuevo, aunque resultó ser uno que ya estaba ahí desde antes y que simplemente se “duplicó” al reescribir el archivo y duplicar return None.

<img width="1141" height="188" alt="11" src="https://github.com/user-attachments/assets/778dd389-2bc7-43a9-b705-096b5683fbfc" />
<img width="1151" height="316" alt="12" src="https://github.com/user-attachments/assets/6118d8c7-bf01-45f1-82cf-8fa963b39a5c" />


## Tercer issue: Return a value of type "connection" instead of "NoneType" or update function "db\_conectar" type hint.

Ya que la aplicación vio prudente notificar este error dos veces, se procedió con su resolución para no dejar la anterior tareas a medias. Se creó la rama hotfix/return-value-type-connection para hacerlo.

<img width="703" height="264" alt="13" src="https://github.com/user-attachments/assets/7472f85d-cd80-4967-865b-cc0e586fae2b" />


Este problema era un poco más complicado, ya que el código estaba preparado para que, si connection era None, se disparasen las alarmas del código. Para arreglarlo, y que cumpliese con la petición del método, se optó por eliminar “None” de los retornos del método y lanzar errores.  
Para que en el código no hubiese problemas, se inicializó connection \= None antes de cada intento de acceso a la base de datos de modo que, si fallase la conexión, saltase la excepción.  
<img width="693" height="378" alt="14" src="https://github.com/user-attachments/assets/51784fd6-2781-4846-a05c-051e9bba7c88" />
<img width="416" height="222" alt="15" src="https://github.com/user-attachments/assets/53226677-6d66-4615-a376-c9cbe9d500f3" />

Con esto se hizo merge a main y finalmente se resolvieron ambos problemas.

<img width="1153" height="187" alt="16" src="https://github.com/user-attachments/assets/63b7b911-87fb-44a3-816d-9c4c7bb68589" />

## Cuarto issue: Provide a value for field "artistId" & Provide a value for field "songId" 

<img width="530" height="188" alt="17" src="https://github.com/user-attachments/assets/1225901f-01e4-4192-a84e-daf0ec577a1c" />

Este apartado tratará dos errores similares, encontrados en el archivo test\_statistics\_controller.py. Con fin de unificarlos, se realiza en la rama hotfix/provide-value-artistId-songId  
<img width="1142" height="325" alt="18" src="https://github.com/user-attachments/assets/cfc2a65b-7086-4c07-8390-2387ec74bb27" />


El problema reside en la discordancia entre la nomenclatura del valor que se pide, artistId, y el valor que se le ofrece, artist\_id.  
<img width="586" height="127" alt="19" src="https://github.com/user-attachments/assets/e9bab8cb-a6f9-4591-90ac-f28f1fda2703" />


Para resolverlo, lo único que se necesitó hacer fue cambiar artist\_id=56 por artistId=56. Igual para songId.

<img width="1175" height="192" alt="20" src="https://github.com/user-attachments/assets/98bf5e42-e1da-420f-a472-72701d03f66f" />


## Quinto issue: Define a constant instead of duplicating this literal "Internal server error" 6 times.

<img width="658" height="222" alt="21" src="https://github.com/user-attachments/assets/6c065cc2-a876-4852-a5c7-32793f188456" />


Este problema era una cuestión de repetición de mensajes de error innecesaria. Para resolverla, tan sólo se tenía que definir una constante y emplearla donde fuese necesaria; en este caso, en el archivo history\_controller.py.  
Ya que este error se repite de nuevo en otros archivos, a esta rama se la llama hotfix/define-constant-internal-server-error-history

Siguiendo la recomendación de SonarQube, se creó una única constante que poder poner en el mensaje, de manera que fuese más sencillo modificarlo.   
<img width="227" height="230" alt="22" src="https://github.com/user-attachments/assets/33545dbd-f4ba-4d79-adba-6ee95489b9e5" />
<img width="412" height="103" alt="23" src="https://github.com/user-attachments/assets/0ea68c0d-273f-45c2-a520-e466b5ec0f56" />


Una vez acabado, se hace merge a main y queda resuelto el problema.  
<img width="1129" height="170" alt="24" src="https://github.com/user-attachments/assets/64f33e6d-143e-423e-a6a4-d81cdd6a87ae" />

Debido a que había un error similar en statistics\_controller.py, se optó por crear otra rama, hotfix/define-constant-internal-server-error-stats, y arreglarlo ahí también.

<img width="1138" height="180" alt="25" src="https://github.com/user-attachments/assets/2d573df8-6cd4-4ae6-b562-c936acc10db0" />

## Resultado

Al final del ejercicio, obtenemos una reducción de 11 issues, que se ven reflejados en el sector de Actions de GitHub y en la sección Activity del proyecto.

<img width="1312" height="711" alt="26" src="https://github.com/user-attachments/assets/760c2359-2149-4ad5-a9cf-e776f7475375" />
<img width="681" height="619" alt="27" src="https://github.com/user-attachments/assets/e1a02198-29a2-41f0-b1a8-a28a4db0842d" />
<img width="1138" height="696" alt="28" src="https://github.com/user-attachments/assets/8380fa3c-841a-4f2a-bf16-c647d30599fa" />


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