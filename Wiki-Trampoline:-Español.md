## Indice
1. [Información General] (#información-general)
2. [Soy Nuevo] (#soy-nuevo)
   * [Registra tu Primer Microservicio] (#registra-tu-primer-microservicio)
   * [Administra tu Primera Instancia] (#administra-tu-primera-instancia)
3. [Características Avanzadas] (#características-avanzadas)
   * [Grupo de Microservicios] (#grupo-de-microservicios)
   * [Instancias Externas] (#instancias-externas)
   * [Conexión GIT] (#conexión-git)


## Información General

Bienvenido a Trampoline.

¿Administras Spring Boot en local? ¿Estás cansado de ese conjunto de scripts? Relájate, Trampoline ha llegado a tu vida.

El objetivo es ayudarte durante el curso del desarrollo de una aplicación basada en el paradigma de microservicios con Spring Boot. ¿Cómo? Fácil, gracias a una interfaz cómoda, puedes hacer todo lo que tu cerebro pueda imaginar con respecto a tus instancias de spring boot ... bueno, casi todo.

## Soy Nuevo

Vamos a empezar registrando un microservicio y jugando con él.

### Registra tu Primer Microservicio

Lo primero que debe hacer para poder registrar su primera instancia es visitar la sección de *Settings*

Si vas a trabajar con Maven como herramienta de compilación, deberás configurar la ubicación de Maven en el formulario de *Maven Settings*.

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/maven_form.png)

Luego, para registrar su primer microservicio, encontrarás dos opciones:

* Registrar un spring-boot **desde su sistema de archivos**
* Registrar un spring-boot **desde un repositorio Git**

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/registered_ms_forms.png)

Después de seleccionar una opción y completar el formulario adecuado, su microservicio aparecerá en la lista *Microservices Registered*.

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/registered_ms.png)

Usando los botones de la derecha, podrás:

* Copie su información en el *File System Registery From*, para poder reducir el tiempo en un nuevo registro.
* Checkout y pull de otra rama OR Checkout y pull de otra rama y reiniciar instancias.
* Editar su información.
* Eliminarlo.

¡Felicidades, ya puedes arrancar una instancia de este microservicio!

### Administra tu Primera Instancia

Ahora que ha registrado un ms, comencemos una instancia. Para hacerlo, pasemos a la sección *Instances* y seleccione el ms previamente creado dentro del formulario *Launch Instance*.

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/launch_instance_form.png)

Cuando se selecciona el ms, el resto del formulario se completará automáticamente, ¡solo tiene que hacer clic en el botón de *launch*!

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/launched_instance.png)

Automáticamente, la nueva instancia aparecerá en la *Instance List*. Después de un tiempo, dependiendo del rendimiento de su PC, su estado debe ser *deployed*. Para cada instancia, podrás:

* Verificar la información de Git (mire los ejemplos de ms proporcionados y vea los *plugins* de Gradle y Maven utilizados).
* Revisar los logs (eche un vistazo a los ejemplos de ms proporcionados y vea los spring-boot properties).
* Comprobar *Traces*.
* Comprobar las métricas.
* Reiniciarlo.
* Mátalo.

¡Bien hecho, ahora solo necesita registrar tantos ms como puedas necesitar!

## Características Avanzadas

¡Ahora que tuvo su primer contacto con Trampoline, puede pasar a las funcionalidades avanzadas!

### Grupo de Microservicios

La mayoría de las veces, tendrás que iniciar varios microservicios. No parece realmente fácil de usar empezarlos uno por uno. Aquí es cuando *Microservices Groups* vienen a ayudarte.

Si accede a la sección de *Settings*, encontrará un formulario llamado *Register Microservices Group*:

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/groups_form.png)

Allí puede establecer un nombre para el grupo de microservicios y seleccionar aquellos ms que se incluirán en él. Una vez que hagas clic en el botón *Create Group*, podrás configurar el orden de lanzamiento y el retraso de lanzamiento para cada uno de ellos.

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/groups_form_detail2.png)

Por ejemplo, puede usar estos retrasos para esperar a que cierto servicio/recurso esté listo (podría ser un caché o un servidor de configuración).

Después de este paso, verá cómo se crea en la lista *Microservice Group*.

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/groups_list.png)

Al hacer clic en cada icono de información, recordará qué microservicios se han incluido y también su retraso.

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/groups_list_detail.png)

Ahora todo está listo para comenzar su grupo, así que vaya a la sección *Instances* y seleccionalo en el formulario *Launch Group*.

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/launch_group_form.png)

## External Instances

Sometimes, you may need to monitor other instance which is not running locally. If that's your case, you can use this features.

Go to *Settings* section and fill *Register External Instance* form.

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/external_instance_form.png)

You can check all your external instances on the following list:

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/external_instance_list.png)

Now, if you move to *Instances* section and you select it on the *External Instance* form:

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/launch_external_instance_form.png) 

You will be able to add it on *Instances List*, there, as long as will be properly set, you will be able to:

* Check Git info (take a look on ms-examples provided and see gradle and maven plugins used).
* Check Logs (take a look on ms-examples provided and see spring-boot properties).
* Check Traces.
* Check Metrics.

Notice that you will not be able to kill or restart it, unless they are running under your localhost ip (127.0.0.1).

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/launched_instance.png)

## GIT Connection

If you are not working in an opensource enviroment, you may need to set up Git creed in order to be able to make an intetraction between Tramponline and GIT.

To do so, go to *Settings* section and set up Git info on *GIT Settings* form. Notice that you can use HTTP or SSH methods:

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/git_form.png)

After that you will can go to *Microservices Registered* list:

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/registered_ms.png)

and click on Github button and Checkout and Pull another branch OR Checkout and Pull another branch and Restart instances.

![](https://github.com/ErnestOrt/Trampoline/blob/master/docs/wiki/git_detail.png)

