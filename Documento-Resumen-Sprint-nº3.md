# RESUMEN DEL SPRINT 3 DEL GRUPO 9
## Nos presentamos a un nivel de **9** puntos

# Introducción
* La asignación de dichas historias de usuario es la que se muestra al final de la página principal de la wiki de Github.
* Hemos creado una sola tarea y rama para implementar la funcionalidad que se indica en cada historia de usuario.
* Para implementar el código hemos utilizado la metodología de programación por parejas. De esta forma mientras un miembro de la pareja programaba el otro integrante observaba el proceso para detectar el máximo nº de errores posibles durante el desarrollo.
* Las respectivas pruebas unitarias que se han añadido, han sido realizadas por la pareja que implementaba la funcionalidad correspondiente que explica la historia de usuario.

P1: Francisco Antonio Arroyo Aponte y Francisco Javier Romero González-Regueral

P2: Alejandro Blanco Pérez y Carlos Cruz Martínez

P3: Adrián Fernández Fernández y Maria de Gracia Piñero Pastor


# Desarrollo de cada uno de los criterios de aceptación
* Para llegar al **nivel de 6 puntos** hemos realizado las pruebas de integración con una base de datos de tipo MySQL. Para ellos creamos el fichero de configuración que se muestra a continuación.
![](https://user-images.githubusercontent.com/56021961/81474672-61b68780-9207-11ea-8673-7db8c4d2b315.png)
Adicionalmente modificamos las pruebas unitarias de los servicios que contenían la anotación @DataJpaTest, añadiendo la anotación @AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE) tal y como se nos indicó en el contenido teórico. Finalmente creamos dos "Run Configuration", una para poder lanzar todos los tests y otra para iniciar la aplicación completa, con esta configuración mencionada.
De la misma forma y como se verá a continuación, los tests "End to End" también están configurados para poder ser lanzados con esta configuración de la base de datos.

* Para llegar al **nivel de 8 puntos** hemos implementado las pruebas "End to End" de los controladores. Como se comentaba anteriormente, dichas pruebas están configuradas para poder ser lanzadas tanto con la base de datos MySQL como para la base de datos en memoria. Hemos creado pruebas para todos los métodos de los controladores, teniendo en cuenta los casos positivo y negativo siempre que estos fuesen realizables.
A continuación se muestra una imagen con el paquete del proyecto que contiene a todos los tests de esta categoría.

![](https://user-images.githubusercontent.com/56021961/81475118-616bbb80-920a-11ea-8d55-a70f3a365890.png)

* Para llegar al **nivel de 9 puntos**  en primer lugar hemos implementado las pruebas de integración con el servicio externo que usabamos, Mailjet. Para ellos hemos hecho uso del contenido teórico que disponíamos, de tal forma que las hemos implementado utilizando las librerías REST Assured y Hamcrest. El principal problema que tuvimos fue que nuestra implementación del servicio externo no nos permitía probarlo de la forma que se nos requería por lo que hemos cambiado la implementación del mismo utilizando RestTemplate. De esta forma la funcionalidad que ofrece el servicio externo se mantiene y podemos realizar pruebas de integración con el mismo. La implementación del servicio externo se muestra a continuación:

![](https://user-images.githubusercontent.com/56021961/81474980-5fedc380-9209-11ea-8799-3b37409a41cd.png)

En segundo lugar hemos implementado un total de 24 pruebas de interfaz de usuario, para 12 historias de usuarios teniendo en cuenta el caso negativo y el caso positivo para cada una de ellas. Hemos utilizado la extensión de Chrome, Katalon Recorder, para generar el código fuente de las pruebas. Para la ejecución de las mismas utilizamos JUnit y usamos el driver de "Gecko" para el navegador Mozilla Firefox, ya que la versión de Google Chrome nos ocasionó algunos problemas.
Adicionalmente modificamos brevemente el código de las pruebas para solventar algunos fallos que se producían durante la ejecución y para facilitar la lectura del código al usuario, creando funciones que engloban ejecuciones más concretas. Un ejemplo de esto se muestra a continuación:

![](https://user-images.githubusercontent.com/56021961/81475107-48fba100-920a-11ea-8de6-a09ad244e86c.png)

Como apunte adicional, también configuramos la aplicación para que las pruebas automatizadas que se ejecutan en Travis se realicen sobre una base de datos MySQL. Para ellos modificamos algunos elementos del fichero "travis.yml" como se indicaba en el contenido teórico y creamos el siguiente archivo de configuración (bastante similiar al primero que aparece en este documento):

![](https://user-images.githubusercontent.com/56021961/81475182-d7702280-920a-11ea-860a-24a0d1793825.png)

***
## Horas de trabajo y retrospectiva por parejas

El Tercer Sprint se ha desarrollado según lo previsto, terminando todos el contenido entregable antes de la fecha de final. Hemos tenido varías dificultades en la implementación de ciertas pruebas, como las de interfaz de usuario y las de integración con el servicio externo. Sin embargo han sido solucionados en un tiempo razonable mediante la consulta de los errores en Internet o a nuestro tutor.
De nuevo la programación en pareja ha sido clave para agilizar el proceso de programación gracias a la detección de errores por el miembro de la pareja que no programaba. La comunicación dentro del equipo ha sido excelente y consideramos que es uno de los aspectos que nos ha ayudado a terminar este sprint en un buen tiempo.


**Pareja 1** Miembros: Francisco Javier Romero González-Regueral (21) y Francisco Antonio Arroyo Aponte (18)

Esta pareja ha realizado un esfuerzo total de **39** horas.

Análisis retrospectivo de la Pareja 1 sobre el primer Sprint:

**Que seguir haciendo:** La programación en pareja nos ha venido muy bien para detectar fallos rápidamente. 

**Que dejar de hacer:** Dejar alguna sección de código con fallos o problemas menores y pasar a otro asunto por no saber como solucionar dicho error.

**Que empezar a hacer:** Fijar unas fechas para realizar la implementación de las funcionalidades de forma que el trabajo sea continuo.

***

**Pareja 2** Miembros: Carlos Cruz Martínez (19) y Alejandro Blanco Pérez (19)

Esta pareja ha realizado un esfuerzo total de **38** horas.

Análisis retrospectivo de la Pareja 2 sobre el segundo Sprint:

**Que seguir haciendo:** Mantener el ritmo de trabajo actual, con la buena calendarización realizada hasta el momento.

**Que dejar de hacer:** Dar por finalizadas partes del desarrollo sin revisar el formato del código, provocando que algunas partes no estén bajo el formato común del grupo y dificultando la legibilidad del mismo.

**Que empezar a hacer:** Llevar la teoría a aplicar durante la sesión vista de forma previa a la misma para maximizar la eficacia del tiempo invertido en el desarrollo y no invertir una parte del mismo en revisar el contenido subido.

***

**Pareja 3 Miembros:** María de Gracia Piñero Pastor (12) y Adrián Fernández Fernández (11)

Esta pareja ha realizado un esfuerzo total de **23** horas.

Análisis retrospectivo de la Pareja 3 sobre el segundo Sprint

**Que seguir haciendo:** Preveer un tiempo "de colchón" para imprevistos, por si aparece algún problema que nos ocupe más tiempo del esperado, poder solventarlo y llegar a tiempo al "Milestone"

**Que dejar de hacer:** No consultar a los compañeros cuando nos quedamos atascados en un problema. Esto solo ralentiza la implementación del proyecto.

**Que empezar a hacer:** Desglosar y planificar la implementación de las funciones para una mejor organización y eficiencia.