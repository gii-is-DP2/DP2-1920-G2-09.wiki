# Wiki del grupo 9 de prácticas de la asignatura de DP2

Este proyecto es una nueva versión del ya existente PetClinic, el cual es una aplicación para dar soporte a clinicas veterinarias u otros establecimientos dedicado a los animales.

Las nuevas funcionalidades que vamos a añadir permitirá a los usuarios disponer de las recetas que el veterinario le mande a su mascota para poder consultarla si tiene alguna duda con las tomas. Tambien podrá ojear el catálogo de productos (los cuales podran ser valorados y comentados por los usuarios) disponibles en la tienda, asi como realizar un pedido. La funcion más novedosa y util para los usuarios es la sección "paseos". Si los clientes no tienen tiempo de pasear a su mascota, puede consultar los paseos disponibles y escoger el que más se adapte a sus necesidades.



## **Entidades nuevas a añadir**

* Producto
* Carrito de la compra
* Pedido
* Paseos
* Comentarios
* Recetas

Nuestro proyecto es una extensión de "Pet Clinic" y por lo tanto, consideramos que todas las entidades que existen en el proyecto base también serán utilizadas en el desarrollo.

***

## **Historias de usuario**
## **HU01**

**Funcionalidad:** Un usuario de la web puede ver los productos disponibles.

**Como** usuario de la web 

**Quiero** poder ver los productos que ofrece la clínica junto con su nombre, precio y stock 

**Para** ver que productos puedo comprar en la web

**Ejemplos de uso:**
* **Positivo:** Un usuario entra a la web, selecciona la sección de productos y se le muestra los productos que ofrece la clínica junto con la información de los mismos.

* **Negativo:** Un usuario entra a la web, selecciona la sección de productos y no se le muestra ningún producto porque no hay ningún producto añadido al sistema.

***
## **HU02**

**Funcionalidad:** Un usuario de la web puede ver la información completa de un producto

**Como** usuario de la web 

**Quiero** poder ver la información completa de un producto que ofrece la clínica

**Para** decidir si cumple con mis necesidades y debo comprarlo

**Ejemplos de uso:**
* Un usuario entra a la web, selecciona la sección de productos, se le muestra los productos que ofrece la clínica, selecciona el producto deseado y se le expone la información completa del mismo.

* Un usuario entra a la web, selecciona la sección de productos, se le muestra los productos que ofrece la clínica, selecciona el producto deseado y el stock que aparece en esta vista no se corresponde con el que se mostraba en la vista anterior porque otro usuario lo ha comprado en ese intervalo de tiempo.

***

## **HU03**

**Funcionalidad:** Un usuario de la web puede añadir un producto a su carrito de la compra

**Como** usuario de la web 

**Quiero** poder añadir un producto a mi carrito de la compra

**Para** tenerlo guardado en esa sección y comprarlo posteriormente

**Ejemplos de uso:**
* Un usuario entra a la web, selecciona la sección de productos, se le muestra los productos que ofrece la clínica, selecciona el producto deseado, elige la cantidad de unidades que desea, hace clic en el botón de añadir al carrito y el producto se añade.

* Un usuario entra a la web, selecciona la sección de productos, se le muestra los productos que ofrece la clínica, selecciona el producto deseado, elige la cantidad de unidades que desea, hace clic en el botón de añadir al carrito y el producto no se añade porque la cantidad seleccionada es superior al stock disponible.

***

## **HU04**

**Funcionalidad:** Un usuario de la web puede gestionar un producto en su carrito de la compra

**Como** usuario de la web 

**Quiero** poder gestionar los productos en mi carrito de la compra

**Para** modificar lo guardado en esa sección y comprarlo posteriormente, o no

**Ejemplos de uso:**
* Un usuario entra a la web, selecciona su carrito, se le muestra los productos almacenados en esta sección, selecciona el producto deseado, elige la  nueva cantidad de unidades que desea, hace clic en el botón de guardar y el producto se modifica.

* Un usuario entra a la web, selecciona su carrito, se le muestra los productos almacenados en esta sección, selecciona el producto deseado, elige la nueva cantidad de unidades que desea, hace clic en el botón de guardar y el producto no se modifica porque la cantidad seleccionada es superior al stock disponible.

***

## **HU05**

**Funcionalidad:** Un usuario de la web puede hacer un pedido 

**Como** usuario de la web 

**Quiero** poder hacer un pedido del producto añadido a mi carrito

**Para** completar la compra online

**Ejemplos de uso:**
* Un usuario entra a su carrito, selecciona la opción de hacer pedido, completa los datos de envío y el pedido se completa correctamente.

* Un usuario entra a su carrito, selecciona la opción de hacer pedido, pero el producto que había seleccionado se ha quedado sin stock en lo que él ha tardado en hacer el pedido.

* Un usuario entra a su carrito, selecciona la opción de hacer pedido, pero no ha completado los datos de su tarjeta de crédito y no puede finalizar la compra.

***

## **HU06**

**Funcionalidad:** Un usuario de la web puede valorar un producto

**Como** usuario de la web 

**Quiero** poder añadir valoraciones en los productos

**Para** que otros usuarios vean qué productos son mejores y expresar mi opinión sobre el producto

**Ejemplos de uso:**
* Un usuario selecciona el producto que ha comprado, sale la información completa y añade una valoración positiva.

* Un usuario selecciona el producto deseado, sale la información completa, inserta en la valoración un valor superior a los permitidos y no se permite añadir la valoración.

***

## **HU07**

**Funcionalidad:** Un usuario de la web puede añadir comentarios

**Como** usuario de la web 

**Quiero** poder añadir comentarios a los productos

**Para** expresar mi opinión sobre el producto de una forma más amplia que con una valoración.

**Ejemplos de uso:**
* Un usuario selecciona un producto, sale toda la información y en un recuadro escribe su opinión sobre el producto, añade el comentario y este se muestra públicamente.

* Un usuario selecciona un producto, sale toda la información y en un recuadro escribe su opinión sobre el producto, pero no le permite añadir el comentario ya que este tiene que tener una longitud mínima.

***

## **HU08**

**Funcionalidad:** El administrador de la web puede gestionar los comentarios

**Como** administrador de la web 

**Quiero** poder gestionar los comentarios a los productos

**Para** moderar posibles debates que tengan lugar sobre un producto.

**Ejemplos de uso:**
* El administrador selecciona un producto, sale toda la información, incluidos los comentarios. Observa que uno de ellos es SPAM y lo suprime.

* El administrador selecciona un producto, sale toda la información, incluidos los comentarios. Elimina uno de ellos porque lo considera inapropiado. El usuario que lo había escrito realiza otro comentario indicando su descontento por la censura recibida.

***

## **HU09**

**Funcionalidad:** El administrador del sistema puede gestionar los productos que vende la clínica

**Como** administrador del sistema

**Quiero** poder añadir, actualizar y quitar de la venta los productos que ofrece clínica

**Para** mostrar a los clientes los productos disponibles y no mostrar los que dejan de estar en venta

**Ejemplos de uso:**
* El administrador del  sistema accede a la sección de administración del sistema, selecciona "añadir producto", rellena la información al completo, hace clic en el botón de añadir y el producto se muestra correctamente a los usuarios.

*  El administrador del  sistema accede a la sección de administración del sistema, selecciona "añadir producto",rellena parte de la información requerida, hace clic en el botón de añadir y se le muestra un mensaje informando de que toda la información debe ser rellenada en el formulario.

*  El administrador del  sistema accede a la sección de administración del sistema, selecciona "añadir producto",rellena el precio unitario con un valor negativo o igual a cero, hace clic en el botón de añadir y se le muestra un mensaje informando de que el precio del producto debe ser mayor que cero.

*   El administrador del  sistema accede a la sección de administración del sistema, selecciona "actualizar productos", hace clic sobre el producto que desea actualizar, cambia los campos deseados, pulsa sobre el botón de actualizar y el producto con la información actualizada se muestra correctamente a los usuarios.

* El administrador del  sistema accede a la sección de administración del sistema, selecciona "actualizar productos", hace clic sobre el producto que desea actualizar, deja vacío algún campo del formulario, pulsa sobre el botón de actualizar y se le muestra un mensaje informando de que toda la información debe ser rellenada en el formulario.

* El administrador del  sistema accede a la sección de administración del sistema, selecciona "actualizar productos", hace clic sobre el producto que desea actualizar, selecciona la opción de "quitar de la venta", pulsa el botón de actualizar y el producto no se muestra a los usuarios de la web.

***

## **HU10**

**Funcionalidad:** El veterinario puede introducir una receta a un usuario

**Como** veterinario de la clínica 

**Quiero** poder adjuntar a un usuario una receta

**Para** que la tenga siempre accesible.

**Ejemplos de uso:**
* El veterinario busca a un usuario y le adjunta a su perfil una receta con el tratamiento que debe seguir su mascota.

* El veterinario busca a un usuario y no puede añadir la receta porque la mascota aún no ha sido añadida al sistema.

***

## **HU11**

**Funcionalidad:** El usuario puede ver el histórico de sus recetas

**Como** usuario de la web

**Quiero** poder ver un histórico de mis recetas

**Para** conocer las veces que mi mascota ha estado enferma y la evolución que ha ido teniendo.

**Ejemplos de uso:**
* El usuario selecciona la sección de todas las recetas y observa una lista donde se muestran todas las recetas que ha tenido en algún momento.

* El usuario selecciona la sección de todas las recetas y no le aparece ninguna porque nunca ha tenido recetas.

***

## **HU12**

**Funcionalidad:** El administrador del sistema puede cancelar un pedido

**Como** administrador del sistema

**Quiero** poder cancelar un pedido

**Para** evitar que un pedido se quede sin atender.

**Ejemplos de uso:**
* El administrador del sistema recibe un pedido que no puede ser atendido por problemas con el stock y lo cancela.

* El administrador del sistema recibe un pedido pero por problemas de personal es incapaz de atenderlo y lo cancela

***

## **HU13**

**Funcionalidad:** El administrador puede añadir un paseo

**Como** administrador de la web

**Quiero** poder añadir paseos

**Para** recomendar diferentes rutas a los usuarios por donde pasear a sus mascotas.

**Ejemplos de uso:**
* El administrador descubre una ruta idónea para pasear a las mascotas y la añade a la web.

* El administrador descubre una ruta idónea para pasear a las mascotas, sin embargo, dada la naturaleza de la misma, no es posible añadirla.

***

## **HU14**

**Funcionalidad:** El administrador puede gestionar los paseos

**Como** administrador de la web

**Quiero** poder gestionar los paseos

**Para** que recomendar siempre las mejores rutas a los usuarios por donde pasear a sus mascotas.

**Ejemplos de uso:**
* El administrador descubre que uno de los paseos puede mejorar, lo selecciona y lo edita para hacer una ruta mejor.

* El administrador descubre que uno de los paseos ya no puede realizarse y, por tanto, lo elimina.

***

## **HU15**

**Funcionalidad:** El usuario puede ver los paseos disponibles

**Como** usuario de la web

**Quiero** poder ver los paseos existentes

**Para** conocer las mejores rutas para pasear a mi mascota

**Ejemplos de uso:**
* El usuario selecciona la sección de paseos y observa una lista donde se muestran todas los paseos recomendados.

* El usuario selecciona la sección de paseos y no le aparece ninguno porque no hay paseos recomendados.

***

## **HU16**

**Funcionalidad:** Un veterinario puede añadir una valoración prioritaria a un producto

**Como** veterinario

**Quiero** poder añadir comentarios a los productos

**Para** dar a conocer mi visión como experto

**Ejemplos de uso:**
* Un veterinario selecciona un producto, sale toda la información y en un recuadro escribe su opinión sobre el producto, añade el comentario y este se muestra de forma destaca y con mayor prioridad sobre los demás comentarios.

* Un veterinario selecciona un producto, sale toda la información y en un recuadro escribe su opinión sobre el producto, pero no le permite añadir el comentario ya que este tiene que tener una longitud mínima.

***

## **HU17**

**Funcionalidad:** Un usuario de la web puede ver la información de los pedidos que ha realizado

**Como** usuario de la web 

**Quiero** poder ver la información completa de los pedidos que he realizado en la web

**Para** llevar un registro de los productos que compro

**Ejemplos de uso:**
* Un usuario entra a la web, selecciona la sección de pedidos, se le muestra los pedidos que ha realizado y hace clic sobre uno para ver los productos asociados al mismo.

* Un usuario entra a la web, selecciona la sección de pedidos y no se muestra ningún pedido ya que no ha realizado ningún pedido aún en la web.

***
## **HU18**

**Funcionalidad:** El administrador puede ver los pedidos que se han realizado en la clínica

**Como** administrador de la web

**Quiero** poder ver los pedidos que se han realizado a la clínica

**Para** saber que productos tengo que preparar para el envío

**Ejemplos de uso:**
* El administrador entra a la web, selecciona la sección de pedidos y se le muestran todos los pedidos realizados a la clínica.

* El administrador entra a la web, selecciona la sección de pedidos y no se le muestran ningún pedido ya que no se ha realizado ningún pedido a la clínica.

***

## **HU19**

**Funcionalidad:** Un usuario de la web puede filtrar los productos por categoría

**Como** usuario de la web

**Quiero** poder filtrar los productos por su categoría

**Para** encontrar más rápido el producto que busco

**Ejemplos de uso:**
* El usuario entra a la web, selecciona la sección de productos, se le muestran todos los productos a la venta, selecciona una categoría para filtrar, hace clic en el botón de filtrar y se le muestran todos los productos que coincidan con la categoría seleccionada.

* El usuario entra a la web, selecciona la sección de productos, se le muestran todos los productos a la venta, selecciona una categoría para filtrar, hace clic en el botón de filtrar y no se le muestra ningún producto ya que no hay ninguno a la venta que cumpla con la categoría seleccionada.

***

## **HU20**

**Funcionalidad:** El sistema debe poner como "no disponible" un producto sin stock

**Como** administrador de la web

**Quiero** que los productos que no tengan stock no estén disponibles para la compra

**Para** evitar que los usuarios tengan la opción de comprarlos cuando no hay stock

**Ejemplos de uso:**
* El usuario entra a la web, selecciona la sección de productos, se le muestran todos los productos a la venta, selecciona un producto sin stock, se le muestra la información completa y en lugar del botón de añadir al carrito aparece un mensaje informando de que el producto no está disponible.
* El usuario entra a la web, selecciona la sección de productos, se le muestran todos los productos a la venta, selecciona una categoría para filtrar, hace clic en el botón de filtrar y no se le muestra ningún producto ya que no hay ninguno a la venta que cumpla con la categoría seleccionada.

***

## **HU21**

**Funcionalidad:** Un usuario puede registrarse en la web

**Como** usuario de la web

**Quiero** poder registrarme en la web de la clínica

**Para** poder acceder y usar los servicios disponibles

**Ejemplos de uso:**
* El usuario entra a la web, hace clic sobre el botón de registro, introduce todos los datos en el formulario y se le crea una cuenta en el sistema.

* El usuario entra a la web, hace clic sobre el botón de registro, introduce algunos datos en el formulario y se le muestra un mensaje informando de que todos los datos son obligatorios para el registro.

***

## **HU22**

**Funcionalidad:** El administrador de la web puede añadir nuevos veterinarios

**Como** administrador de la web

**Quiero** poder añadir nuevos veterinarios al sistema

**Para** que puedan iniciar sesión en la web y realizar sus tareas 

**Ejemplos de uso:**
* El administrador entra a la web, hace clic en la sección de veterinario, pulsa el botón de añadir veterinario, rellena todos los datos del formulario, selecciona el botón de guardar y la cuenta de veterinario se crea correctamente.

* El administrador entra a la web, hace clic en la sección de veterinario, pulsa el botón de añadir veterinario, rellena algunos datos del formulario, selecciona el botón de guardar y se le muestra un mensaje informando de que todos los datos son obligatorios para el registro.
***

## **HU23**

**Funcionalidad:** Un usuario de la web puede añadir comentarios sobre un paseo

**Como** usuario de la web 

**Quiero** poder añadir comentarios a un paseo

**Para** expresar mi opinión sobre el paseo de una forma más amplia que con una valoración.

**Ejemplos de uso:**
* Un usuario selecciona un paseo, sale toda la información y en un recuadro escribe su opinión sobre el paseo, añade el comentario y este se muestra públicamente.

* Un usuario selecciona un paseo, sale toda la información y en un recuadro escribe su opinión sobre el paseo, pero no le permite añadir el comentario ya que este tiene que tener una longitud mínima.

***

## **HU24**

**Funcionalidad:** El administrador de la web puede eliminar comentarios sobre paseos

**Como** administrador de la web

**Quiero** poder eliminar comentarios sobre los paseos

**Para** evitar posible spam, bulos o comentarios ofensivos

**Ejemplos de uso:**
* El administrador entra a la web, entra en los comentarios sobre un paseo y se encuentra con un mensaje de spam, pulsa sobre eliminar comentario y este se elimina correctamente.

* El administrador entra a la web, entra en los comentarios sobre un paseo, y no hay ningún comentario, por lo tanto no puede eliminar.
***
## Planificación y distribución de las historias de usuario en los distintos sprints

![hu ORG](https://user-images.githubusercontent.com/56021961/75624223-ca9fd480-5bb2-11ea-9d71-865a49514509.png)

***
## **[Plantilla de historias de usuario](https://imgur.com/MMzxu0c)**
Cada historia de usuario debe contener ejemplos de uso/especificación y al menos un escenario positivo y negativo.
Toda esta información se encuentra explicada en las diapositivas del Tema 2 de DP2.

***



***
