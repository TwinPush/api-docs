Manual de TwinPush
===========================

**TwinPush** es una Plataforma de Marketing Mobile que permite enviar Notificaciones Push a Smartphones. TwinPush ofrece un nuevo Canal de Comunicación Directa entre tu Empresa y tus Usuarios.

Si ya has creado tu Aplicacion Móvil integrando nuestros SDK Android o iOS, pueden empezar en esta sección. Si no lo has hecho todavía, te enseñaremos cómo en nuestra sección Developers.

Regístrate para obtener tu cuenta TwinPush en [app.twinpush.com](https://app.twinpush.com/), crea el espacio de trabajo para tu App, sube tu certificado CGCM de Google o APNS de Apple y empieza a enviar notificaciones Push. Puedes regresar y revisar nuestro Manual de Usuario cuando lo necesites.

¿Problemas? visita nuesta Sección de Preguntas Frecuentes o Contáctanos, estaremos felices de ayudarte con TwinPush.

## Registro e inicio de sesión
Si no tienes una cuenta en TwinPush, puedes registrarte en [app.twinpush.com](https://app.twinpush.com/). Los clientes Enterprise, disponen de un subdominio personalizado para el acceso: [tudominio.twinpush.com](mailto:info@twincoders.com), contáctanos para obtener tu propio sub-dominio.

Desde esta pantalla podrás:

1. **Registrarte como nuevo usuario** en: Crear una cuenta de TwinPush
2. **Recuperar tu contraseña** en: ¿Has olvidado la contraseña?
3. **Iniciar sesión en TwinPush** con tu usuario y contraseña, si ya te has registrado previamente.


[![](https://i.imgur.com/j1RPtbDl.png)](https://i.imgur.com/j1RPtbD.png)

### Registro
Escribe tu correo electrónico y contraseña. Recuerda que al registrarte estas aceptando las [condiciones de uso](https://app.twinpush.com/res/terms-of-service-es.pdf).

[![](https://i.imgur.com/LWlppqTl.png)](https://i.imgur.com/LWlppqT.png)


### Recuperación de tu Contraseña
Escribe la dirección de correo que usaste para registrarte y en breve tiempo recibirás un correo con instrucciones para restaurar tu contraseña.

[![](https://i.imgur.com/GXDfEmOl.png)](https://i.imgur.com/GXDfEmO.png)

### Introducir OTP

Si tienes activada la autenticación en 2 factores, tendrás que introducir un código de 6 dígitos de un único uso (también llamado OTP) para poder iniciar sesión tras introducir tu contraseña correctamente. La manera de obtener este código depende del método de autenticación escogido (ver [más adelante](#autenticaci-n-en-2-factores)).

![](https://i.imgur.com/8IyiBYH.png)

También tienes la opción de **Recordar este dispositivo** para que no se solicite introducir OTP en el navegador actual durante cierto periodo de tiempo (puede variar según entorno).

En el caso de que hayas extraviado el dispositivo con la app *Authenticator* necesaria para iniciar sesión, deberás ponerte en [contacto con soporte](mailto:support@twincoders.com).

## Mi cuenta

Desde el menú de usuario, pulsando sobre la imagen de perfil en la barra de navegación, se puede acceder a la sección de Mi cuenta.

![](https://i.imgur.com/X5bcAqe.png)

En esta página tendremos las opciones de Editar perfil, consultar el detalle de accesos o gestionar la autenticación en 2 factores.

![](https://i.imgur.com/GuYjJNc.png)

### Editar perfil

Por defecto TwinPush obtendrá tu nombre de usuario en la plataforma a partir de tu email, y la imagen se extraerá del avatar establecido en Gravatar.

Puedes cambiar el nombre de usuario pulsando en "Editar perfil" e introduciendo el nuevo. Tiene un límite de 30 caracteres.

Para cambiar la imagen de perfil, debes acceder a [gravatar.com](http://gravatar.com), una plataforma de terceros que ofrece a través de API imágenes de perfil enlazadas a un email.

### Detalle de accesos

En esta sección puramente informativa podrás revisar información sobre el último login a la plataforma, incluyendo el detalle de la fecha y la IP de origen, así como tu IP actual y el número total de inicios de sesión.

### Autenticación en 2 factores

Desde esta sección tienes la opción de activar la Autenticación en 2 factores para añadir para añadir una capa adicional de protección adicional a tu cuenta de TwinPush. Al activarla se solicitará un código de acceso de un único uso, además de tu contraseña, en cada inicio de sesión.

Dispones de dos opciones para la autenticación en dos factores, según el método para obtener el código de un único uso (también llamado OTP) para el inicio de sesión: recibirlo a través de **email** o generarlo  mediante **App de autenticación**.

#### Email

Utilizando la autenticación de dos factores mediante email, cada vez que quieras iniciar sesión recibirás un código de 6 dígitos a través de correo electrónico. Para activarlo, debes incluir del mismo modo el código OTP recibido por email.

En el caso de no recibir el correo pasados unos minutos, puedes revisar la bandeja de spam, comprueba también que la dirección de email es correcta, que no tienes filtros de entrada en el buzón o algún otro motivo que pueda estar rechazando el mensaje. Para volver a intentar el envío, puedes cerrar la ventana modal y volver a abrirla para realizar el reenvío.

#### App de autenticación

Dispones de la opción es generar un código mediante una app de autenticación en tu teléfono móvil (normalmente conocidas como *Authenticator*). Esto tiene la ventaja de que no requiere acceso al correo electrónico ni conexión a internet en el dispositivo que genera la OTP.

![](https://i.imgur.com/tZOrcpB.png)

Para configurarlo, basta con utilizar instalar una de las aplicaciones compatibles, como por ejemplo [Google Authenticator](https://support.google.com/accounts/answer/1066447?hl=es&co=GENIE.Platform%3DAndroid), [Microsoft Authenticator](https://www.microsoft.com/es-es/security/mobile-authenticator-app) o [Authy](https://authy.com/download/).

Una vez escogida e instalada la app *Authenticator*, deberás escanear el código QR mostrado en pantalla, o introducir manualmente la clave de autenticación. Después, introduce el código generado por la aplicación y pulsa en Activar para confirmar.

Es importante que canceles la autenticación en dos factores si vas a dejar de tener acceso a la aplicación Authenticator actual, ya que podrías perder el acceso a tu cuenta si no.

#### Cancelar autenticación

Puedes eliminar el método de autenticación si quieres reemplazarlo por otro o dejar de utilizarlo. Al desactivarlo se borrará también el registro de dispositivos recordados.


### Información de la licencia

Solo el propietario de la cuenta puede consultar esta información desde el menú de usuario, en **Ver información de licencia**.

[![](https://i.imgur.com/r1f8Yetl.png)](https://imgur.com/r1f8Yet)


En esta ventana TwinPush muestra el uso actual de la licencia de la cuenta, incluyendo:

* **Dispositivos activos**: número de dispositivos activos respecto al límite contratado.
* **Campañas activas**: número de campañas simultáneamente activas respecto al máximo permitido.

TwinPush basa sus licencias en el número de **dispositivos activos**. Un dispositivo activo es aquel que se ha registrado en la plataforma y que ha mostrado actividad al menos una vez dentro del periodo configurado para la cuenta. Por defecto, este periodo es de **6 meses**. Si un dispositivo permanece ese tiempo sin actividad, pasará a considerarse inactivo, dejará de recibir notificaciones, dejará de reportar estadísticas y dejará de contar dentro de la licencia.

El propietario también recibe un aviso por correo electrónico cuando el uso de dispositivos alcanza el **90%** o el **95%** de la cuota, o cuando la supera. El correo muestra el porcentaje real de uso.



## Aplicaciones

La primera vez que accedes, te pediremos que crees tu primera App, por el momento sólo será necesario el Nombre de tu App y un ícono para tu propia referencia. Más adelante podrás modificar estos parámetros. Al hacer clic en Crear App, estarás creando el espacio de trabajo para tu App.

* **Nombre para tu App**: al crear un nuevo nombre para tu app, intenta describirla tanto como te sea posible, una buena descripción ayudará a que sea facilmente identificable para ti y para tus compañeros. Ejemplo: Clientes Premium Europa Android Production.
* **Icono**: No necesariamente tiene que ser el mismo icono que usarás en el Market sirve para que puedas identificar rápidamente tu app.


[![](https://i.imgur.com/kg02TTel.png)](https://i.imgur.com/kg02TTe.png)



### Tu Primera App
El espacio de trabajo para tu App en TwinPush ya está creado y en la pantalla podrás ver el Dashboard o la Vista general de tu App. A continuación, deberás integrar el SDK de TwinPush en tus aplicaciones móviles y subir tu certificado para empezar a enviar notificaciones. Sigue las instrucciones del [SDK aquí](https://developers.twinpush.com/developers). 


[![](https://i.imgur.com/jRaQHctl.png)](https://i.imgur.com/jRaQHct.png)


### Inicio o Dashboard
La pantalla de Inicio te ofrece una vista general de la evolución de tu App. En ella podrás ver gráficamente cómo se van registrando los Dispositivos en tu App, las Notificaciones que vas enviando, la Actividad que van desarrollando tus Usuarios en tu App y cómo van reaccionando tus Usuarios a tus Notificaciones. Puedes seleccionar el rango de tiempo de visualización arriba a la derecha.

[![](https://i.imgur.com/z2OsIHzl.png)](https://i.imgur.com/z2OsIHz.png)


### Tus Siguientes Apps
Una vez creada tu primera App, podrás añadir más Apps en cualquier momento. Si sólo tienes una App, deberás clicar en sobre el ícono o el nombre de tu primera App que se ubica en la barra superior y se desplegará un menú, elige la opción Todas las aplicaciones, a continuación obtendrás una pantalla con todas tus aplicaciones. Clicando sobre Nueva App podrás añadir más Apps. Si ya tienes más de una App, llegarás a esta pantalla al iniciar sesión. Cuando llegues a tener muchas Apps en tu cuenta dispondrás de una cajita de búsqueda para que puedas acceder rápidamente a cualquiera. Clica sobre una App para entrar en la Vista general de la misma.

[![](https://i.imgur.com/NIiy0lDl.png)](https://i.imgur.com/NIiy0lD.png)


## Notificaciones
### Tu Primera Notificación
Para enviar notificiaciones, deberás acceder al Dashboard o Vista general de tu aplicación, clica sobre Push, en la barra lateral izquierda. Si es la primera vez que envías una notificación con esa aplicación verás una pantalla como la siguiente. Clica en Crear notificación:

[![](https://i.imgur.com/nqQ8oapl.png)](https://i.imgur.com/nqQ8oap.png)


o también sobre Crear nueva notificación arriba a la derecha. 

[![](https://i.imgur.com/EvNVdjxl.png)](https://i.imgur.com/EvNVdjx.png)


Si ya has enviado notificaciones con esa aplicación el botón Push te llevará a la siguiente pantalla. Desde aquí podras ver estadísticas de tus notificaciones enviadas, tus grupos de notificaciones, tus últimas notificaciones, tus campañas, etc. También podras reutilizar grupos, notificaciones o campañas, más adelante te explicaremos cómo. Para crear una nueva notificación desde esta pantalla, clica sobre Crear nueva notificación arriba a la derecha.


[![](https://i.imgur.com/4shkHVTl.png)](https://i.imgur.com/4shkHVT.png)


### Editor de Notificaciones
Al clicar sobre Crear nueva notificación entrarás en el Editor de notificaciones.


El editor de notificaciones se presenta como una serie de pestañas: Push, Contenido, Audiencia, Programación y Avanzado, llevándote por defecto a la primera pestaña, Push. También cuenta con una simulación, en la parte derecha de la pantalla, donde se muestra cómo se verá tu notificación al recibirla desde un dispositivo Android o iOS. 

Para enviar una notificación cualquiera, los campos mínimos que hay que completar son: la Alerta, bajo la pestaña Push, y al menos un Target, el resto de opciones del editor te ayudarán a enriquecer tus notificaciones, a realizar acciones cuando el usuario pulse sobre la notificación, a segmentar tus envíos y a programar la hora y el día en que quieres que se envíen tus notificaciones.


[![](https://i.imgur.com/JDS3z9wl.png)](https://i.imgur.com/JDS3z9w.png)



#### Push 
Utiliza la pestaña Push para componer tu notificación. La notificación en sí se envía en texto plano. Al componer el mensaje ten en cuenta que los smartphones con sistemas operativos no actualizados estan limitados a un tamaño de notificación de alrededor de 250 caracteres, en estos 250 caracteres están incluidos el texto plano de la notificación y el texto enriquecido o la URL, que se introducen en la pestaña *Contenido*.

TwinPush también soporta el envío de emojis tanto en el título del mensaje como en el cuerpo del mensaje, sólo tienes que habilita en tu Ordenador el teclado de emojis y podrás enviarlos.

Si quieres que tus notificaciones llegue correctamente a la mayoría de dispositivos, crea mensajes concisos y utiliza URL's cortas cuando puedas.

* **Título**: Es la primera línea de la notificación que aparecerá resaltada en los dispositivos.
* **Alerta**: Escribe aquí el cuerpo de tu mensaje en texto plano.
* **Buzón**: Marca este checkbox para que la notificación se almacene en el buzón de mensajes del usuario, de esta manera el usuario podrá consultarla cuando quiera.

[![](https://i.imgur.com/frfnqNhl.png)](https://i.imgur.com/frfnqNh.png)


#### Contenido
En Contenido podrás seleccionar qué acción adicional realizará la notificación cuando el usuario la abra, de esta manera, podrás enviar a tus usuarios una pantalla con texto enriquecido o una URL externa, adicional a la notificación. Esta función es muy útil en campañas en dónde la notificación lleva un mensaje que despierta el interés del usuario y que puede derivar en acciones inmediatas.

* **Ninguno**: Selecciona esta opción para que al abrir la notificación resulte en la apertura de tu App, de manera similar que si lo hiciera desde el ícono de tu App.
* **URL**: introduce una URL con una landing page que se abrirá en el smartphone al momento de abrir la notificación enviada.
* **HTML**: Define un mensaje en texto rico HTML, que podrá contener enlaces externos a URL's o imagenes que se presentará al usuario al momento de abrir la notificación.

[![](https://i.imgur.com/IuzlnQMl.png)](https://i.imgur.com/IuzlnQM.png)



#### Audiencia
Utiliza la pestaña Audiencia para seleccionar qué usuarios quieres que reciban esta notificación. Podrás enviar la notificación a todos los usuarios de tu App, a uno o más usuarios o dispositivos seleccionados manualmente, a tus segmentos, o también podrás importar un fichero que contenga una lista de usuarios o dispositivos.

* **Todos**: Seleccionando Todos, la notificación se enviará a todos los usuarios registrados en la plataforma y activos en el momento del envío.
* **Usuario**: Aquí podrás elegir uno o más usuarios o dispositivos escribiéndolos manualmente uno a uno, para ello, identifica a tus usuarios por su Alias, o a los dispositivos por su Device ID. Recuerda que un usuario tiene un Alias, pero puede tener uno o más dispositivos. También podrás seleccionar rapidamente un grupo de Dispositivos 
* **Por propiedad**: de acuerdo a los valores que tienen una determinada *propiedad* y además añadirle filtros por segmento con el fin de extraer una audiencia muy personalizada. Recuerda que las propiedades o "Custom Properties" las defines tu mismo en tu propia App y registras en TwinPush, y que una Propiedad puede ser cualquier información que te interese capturar de tus usuarios, como por ejemplo: edad, género, ocupación, intereses o cualquier otra información

[![](https://i.imgur.com/zY3EeNYl.png)](https://i.imgur.com/zY3EeNY.png)


* **Segmento**: Elige uno o más segmentos que previamente hayas creado en la sección Segmentos, escribe el nombre del segmento uno a uno en el cuadro de texto.
* **Archivo**: Importa un fichero CSV (.cvs) o de texto plano (.txt) con la lista de usuarios o dispositivos. Podrás personalizar el mensaje que enviarás a cada usuario o dispositivo. [Aquí](https://developers.twinpush.com/faq/es#importar-fichero-de-destino) encontrarás las reglas para la creación del fichero.

    * *Filtrar por segmento*: Puedes añadir uno o más filtros por segmento al fichero de usuarios o dispositivos que importes, en ese caso, la notificación se enviará sólo a los usuarios o dispositivos que cumplan las condiciones de los segmentos.

[![](https://i.imgur.com/6iGQc4jl.png)](https://i.imgur.com/6iGQc4j.png)





#### Programación
En Programación eliges cuándo enviar tu notificación, también programar tu envío para que se realice a una hora o día determinados. Twinpush también pone a disposición una potente herramienta para programar campañas de marketing en Crear campaña. En una campaña podrás enviar una notificación, la que podrás repetir el número de veces que indiques, dentro de un periodo establecido. El periodo lo estableces tu mismo seleccionando la fecha de inicio y fin, o el número de días, el rango de horas, y los días de la semana. 

* **Ahora**: La notificación se enviará inmediatamente despues de clicar Enviar que encontrarás al pulsar Guardar y previsualizar.
* **Elegir fecha**: La notificación se enviará en el día y hora establecidos.


[![](https://i.imgur.com/8cIDa1ml.png)](https://i.imgur.com/8cIDa1m.png)

* **Crear campaña**: Se enviará la misma notificación repetida un número de veces dentro del periodo establecido, pudiendo establecer los límites de envíos a un mismo dispositivo en un periodo de tiempo.

Esta configuración permite establecer un periodo de tiempo entre dos fechas donde TwinPush realizará los envíos de manera automática, comprobando los dispositivos que cumplen con las condiciones establecidas.

 * **Fecha de inicio y fin de campaña**: Día que la campaña pasará a estar activa, y por lo tanto TwinPush comprobará periodicamente (máximo cada 30 minutos) qué dispositivos deben ser notificados. Así como el día de fin de campaña.
 * **Horario**: Horario de actividad de la campaña.
 * **Días de la semana**: Permite seleccionar los días de la semana que la campaña debe ser envíada.
 * **Límites**: Se deben establecer los límites de envíos por cada dispositivo. Número de envíos totales, frecuencia mínima y el tiempo mínimo entre dos notificaciones a un mismo dispositivo.


[![](https://i.imgur.com/yE7QKjAl.png)](https://i.imgur.com/yE7QKjA.png)


#### Avanzado
En Avanzado, podemos establecer la velocidad de envío de la notificación y también interactuar con la aplicación residente en el smartphone.
Podrás asociar esta notificación a un determinado grupo, de esta manera podrás agrupar tus notificaciones por campañas, periodos, productos, clientes objetivo o lo que tu quieras.

La velocidad de envío es útil cuando se quiere enviar una notificación que conlleve a una acción en enlaces externos a un número elevado de usuarios. Es posible que el pico de tráfico generado por ese gran número de usuarios en ese instante repercuta en la disponibilidad de los servicios de los enlaces externos, perjudicando la experiencia del usuario. TwinPush nos permite distribuir en el tiempo el envío de una misma notificación a un gran número de usuarios. 

Podremos interactuar con la App residente en el Smartphone del usuario, pudiendo alterar el número de Badge de la App, (el badge es el número que aparece en el ícono de la App), el tono musical que sonará al recibir la notificación o la etiqueta que identifica en la App el tipo de notificación recibida, pudiendo configurar en la Aplicaciones acciones concretas según el Tag recibido.

* **Nombre**: Pon el nombre que quieras darle, para uso interno, para que puedas identificar tus propias campañas más facilmente.
* **Grupo de notificaciones**: Añade esta notificación a un grupo existente o a un nuevo grupo, escribe el nombre del grupo aquí.
* **Velocidad de envío**: Elige la velocidad en que se distribuirá la notificación a tus usuarios.
* **Badge**: Escribe el badge que aparecerá en el Smartphone, por defecto +1 al número que ya tenga el ícono.
* **Sonido**: Elige el tono musical que sonará al recibir la notificación, en el caso que tu App disponga de varios sonidos.
* **Tags**: Envía al Smartphone el tipo de notificación que estas enviando, en el caso que tu App disponga de diferentes tipos.
* **Propiedades personalizadas**: Las propiedades añadidas a las notificaciones permiten enviar información (clave/valor) a la aplicación que puede ser interpretada para realizar ciertas acciones, como dirigir al usuario a una sección en concreto de la Aplicación o mostrar contenido o funcionalidades específicas.


[![](https://i.imgur.com/gCMX9JDl.png)](https://i.imgur.com/gCMX9JD.png)



* **Ajustes avanzados de iOS**: A partir de iOS 10 es posible enviar adjuntos en la propia notificación para mostrar al usuario imágenes, videos, audios... Que se mostrarán sin necesidad de abrir la Aplicación

[![](https://camo.githubusercontent.com/ffe9d4528c9e8a2d3bf35294b6e9fb731077bfcb/687474703a2f2f692e696d6775722e636f6d2f66526b55716b482e676966)](https://camo.githubusercontent.com/ffe9d4528c9e8a2d3bf35294b6e9fb731077bfcb/687474703a2f2f692e696d6775722e636f6d2f66526b55716b482e676966)


### Guardar y Previsualizar

Una vez hayas completado tu notificación, podrás salvarla y enviarla clicando sobre Guardar y previsualizar abajo a la derecha. TwinPush guardará tu notificación configurada y te mostrará una pantalla resumen. Comprueba que tu notificación este correcta y envíala con el boton Enviar. Si no lo está, podrás editarla con Edit, o borrarla con Delete. El botón Duplicate te será de gran utilidad para reutilizar notificaciones o para crear tus propias plantillas sobre las cuales puedas hacer variaciones sobre un duplicado de una plantilla original.


[![](https://i.imgur.com/CEWk6mol.png)](https://i.imgur.com/CEWk6mo.png)

_Atención_: sólo en el caso que hayas seleccionado a "Todos" en tu audiencia, antes de enviar la Notificación TwinPush solicitará tu confirmación, una vez confirmes la notificación se enviará:

[![](https://i.imgur.com/zp8r3t0l.png)](https://i.imgur.com/zp8r3t0.png)

### Detalle de Campaña Enviada
Al clicar sobre una de las campañas podremos ver toda la información relativa al envío.

Estadísticos de la campaña

* **Dispositivos Alcanzados**: Número de dispositivos objetivo de la campaña.
* **Total de envíos Push**: Número de dispostiivos a los que se le ha realizado un envío de notificación Push.
* **Ratio de Apertura**: % de dispositivos que ha abierto la notificación desde la pantalla principal del teléfono o desde el centro de notificación.
* **Impacto en la Retención**: % de mejora en la retención de la Aplicación ( usuarios que han accedido a la Aplicación en ese momento) comparado conla media de accesos de usuarios en los últimos 30 días previos al envío.
* **Descarga de CSV con resultados de la campaña**: Generación y descarga de un fichero CSV con los resultados de los envío, usuarios impactados, sus datos y las aperturas recibidas.

[![](https://i.imgur.com/1WZ3vKLl.png)](https://i.imgur.com/1WZ3vKL.png)



## Segmentos
TwinPush incluye una potente herramienta para segmentar a los usuarios de tu App. Con esta herramienta podrás crear segmentos de usuarios según su ubicación, según las características de su dispositivo como marca, modelo o versión de su sistema, según el perfil de uso de tu aplicación o la información del usuario como su idioma u otra información que tu aplicación haya obtenido del usuario y la haya registrado en la plataforma a través de los "Custom Properties", como por ejemplo: edad, género, ocupación, intereses o cualquier otra información. 



### Tu Primer Segmento
Para crear segmentos, accede al Dashboard o Vista general de tu aplicación y clica sobre Segmentos en la barra lateral izquierda. Si es la primera vez que crear un segmento en esa aplicación, verás una pantalla como la siguiente. 

[![](https://i.imgur.com/DoqbGUil.png)](https://i.imgur.com/DoqbGUi.png)

O también clica en Crear nuevo segmento arriba a la derecha.

[![](https://i.imgur.com/TkkJ3kfl.png)](https://i.imgur.com/TkkJ3kf.png)



Si ya tienes segmentos creados en tu aplicación verás la siguiente pantalla. Desde aquí obtendrás una rápida vista de todos tus segmentos, donde se muestra para cada uno de ellos, el número de dispositivos, el porcentaje de dispositivos objetivo del segmento (barra verde) sobre el universo de dispositivos totales (barra gris de fondo) y el tipo de filtrado del segmento: por posición, por propiedades del dispositivo o por estadísticas de uso. Para crear un nuevo segmento desde esta pantalla, clica sobre Crear nuevo segmento arriba a la derecha.

[![](https://i.imgur.com/mzb26tDl.png)](https://i.imgur.com/mzb26tD.png)


### Editor de Segmentos
Al clicar sobre Crear nuevo segmento entrarás en el Editor de Segmentos. El editor te llevará por defecto al filtro por Ubicación. El editor de segmentos se presenta como una lista de filtros sobre el margen izquierdo de la pantalla, que podrás ir añadiendo al segmento creado. Los filtros son de tres tipos: por Ubicación, por Datos de Usuario o por Datos del Dispositivo. En el centro de la pantalla encontrarás las opciones de configuración del filtro seleccionado. Sobre la derecha de la pantalla podrás añadir una condición a todos los filtros seleccionados y dar un nombre al segmento recién creado. 
Cada filtro que vas añadiendo al segmento se verá representado a través de un pequeño índice en su correspondiente sección. Este índice indica la cantidad total de filtros totales de esa sección. Así por ejemplo, si añades 2 idiomas distintos, el sub índice en la sección de idiomas será 2, y si añades 3 ciudades, el sub índice en ciudades será 3.

[![](https://i.imgur.com/P1wCBq5l.png)](https://i.imgur.com/P1wCBq5.png)

#### Filtros por Ubicación
TwinPush ofrece diferentes maneras de filtrar un grupo de usuarios de acuerdo a su ubicación: puedes crear uno o más geocercos, especificar uno o más países, estados, regiones, o ciudades, para ello clica sobre Coordenadas, País, Estado, Región o Ciudad.  

[![](https://i.imgur.com/naXogjpl.png)](https://i.imgur.com/naXogjp.png)



##### Creación de Geocercos
Los geocercos no son más que una superficie circular determinada por una coordenada que identifica el centro del círculo y un radio especificado en metros. Para crear un nuevo geocerco, clica sobre Coordenadas a la izquierda para seleccionar este tipo de filtro y luego sobre Añadir, en la parte superior derecha del mapa. En la pantalla te aparecerá un mapa como muestra la siguiente imagen. En esta pantalla deberás ubicar el marcador o POI en la posición deseada y elegir un radio con la barra deslizante de la parte inferior.  La región seleccionada aparecerá sombreada en el mapa. En la parte superior hay un cuadro de búsqueda, en él puedes escribir el nombre de la ciudad que te interesa, también podrás navegar sobre el mapa con el ratón. Una vez establecida la región de interés sobre el mapa, clica sobre Añadir abajo a la derecha.

[![](https://i.imgur.com/6CgZDVJl.png)](https://i.imgur.com/6CgZDVJ.png)


#### Filtros por Datos de Usuario
En esta sección podrás segmentar a tus usuarios de acuerdo a la información que tu aplicación haya obtenido del usuario. Para ello tu aplicación deberá registrar esta información en la plataforma Twinpush a través de los "Custom Properties", puedes ver cómo hacerlo en el manual descrito [aquí](https://developers.twinpush.com/developers/api?class=sidebar-header#post-set-custom-property). Por defecto Twinpush te ofrece información del idioma de tus usuarios.

[![](https://i.imgur.com/OduTrRwl.png)](https://i.imgur.com/OduTrRw.png)



Con los "Custom Properties" podrás segmentar a tus usuarios por: edad, género, ocupación, intereses o cualquier otra información que quieras personalizar. Para añadir un filtro, clica sobre Otras propiedades, y luego sobre Añadir arriba a la derecha, te aparecerá una pantalla como la siguiente. En ella podrás añadir un filtro sobre cualquiera de las propiedades que encontrarás en un menu desplegable.

[![](https://i.imgur.com/63WxCwNl.png)](https://i.imgur.com/63WxCwN.png)



#### Filtros por Datos del Dispositivo
TwinPush pone a tu disposición la información obtenida del dispositivo con el cual el usuario accede a tu aplicación. Información como: Plataforma (iOS o Android), Fabricante, Modelo, Versión del sistema, Version de tu App, etc. Podrás segmentar a tus usuarios añadiendo un filtro sobre dicha información.

[![](https://i.imgur.com/ywmGskIl.png)](https://i.imgur.com/ywmGskI.png)




##### Estadísticas de uso de tu App
TwinPush también te permite segmentar a tus usuarios según el tiempo que usan tu App. Con esta funcionalidad podrás crear campañas que incentiven el uso de tu App, pudiendo premiar a tus usuarios con ofertas exclusivas para ese segmento. Para añadir un filtro de uso de tu App, clica sobre Estadísticas de uso, y luego sobre Añadir, arriba a la dechecha, a continuación verás una pantalla como la siguiente. Podrás añadir un filtro sobre: el tiempo total de uso, el periodo de inactividad, el tiempo medio de uso diario o el tiempo transcurrido desde la instalación.

[![](https://i.imgur.com/syT86bBl.png)](https://i.imgur.com/syT86bB.png)

#### Segmentos a usuarios con valores NO coincidentes
TwinPush ofrece la posibilidad de crear condiciones destinadas a envíos de usuarios que NO cumplan ciertas condiciones.
Para establecerlo, basta con selecionar la propiedad y asignarle el valor negativo.

[![](https://i.imgur.com/wik5yH6l.png)](https://i.imgur.com/wik5yH6.png)


#### Resumen
Una vez establecidos tus filtros, podrás añadir una condición a todos ellos en la sección Resumen, a la derecha de la pantalla. Recuerda que cada filtro creado se mostrará con un sub indice en su sección. Selecciona entre "Cualquiera" o "Todas" en el menú desplegable.

* **cualquiera**: tu segmento incluirá a los usuarios que cumplan cualquiera de los filtros, por ejemplo: si has creado dos filtros por ubicación, uno en Madrid y otro en Barcelona, al seleccionar *cualquiera*, tu segmento incluirá a los usuarios con dispositivos ubicados en Madrid o en Barcelona, es decir, en ambas ubicaciones. La opción *cualquiera*, abre más tu segmento.
* **todas**: tu segmento incluirá a los usuarios que cumplan todos los filtros a la vez, por ejemplo has creado un filtro por ubicación en Madrid y otro filtro por plataforma iOS, al seleccionar *todas*, tu segmento incluirá a todos los usuario de iOS y a la vez ubicados en Madrid. La opción *todas* restringe más tu segmento.

Finalmente, dale un nombre a tu segmento y guárdalo clicando Crear Segmento.

[![](https://i.imgur.com/1b4AEHal.png)](https://i.imgur.com/1b4AEHa.png)



## Dispositivos

En la vista de "Dispositivos", TwinPush permite la consulta de toda nuestra base de Usuarios y sus datos. 


La vista muestra los dispositivos con actividad más reciente registrada, así como un buscador por Alias para realizar una busqueda de un usuario en concreto. En tabla principal mostramos la información más relevante sobre el dispositivo:

* **Push**: Este campo mostrará un check cuando el usuario haya aprobado recibir notificaciones Push en su dispositivo.
* **Activo**: Este campo mostrará un check cuando el usuario sea activo (Haya registrado actividad al menos una vez en los últimos 6 meses).
* **Alias**: Muestra el alias asociado al dispositivo.
* **Plataforma**: Mostrará un icono de el sistema Operativo, iOS o Android, así como la versión del mismo.
* **Device ID**: Identificador interno del dispositivo en TwinPush.
* **Fecha de Registro**: Fecha de primer registro del dispositivo.
* **Fecha de última apertura**: Fecha de ultima apertura de la Aplicación.

[![](https://i.imgur.com/1q0oBlJl.png)](https://i.imgur.com/1q0oBlJ.png)


Al clicar sobre cualquiera de los dispositivos se mostrará un modal con toda la información relativa a este dispositivo, además de la información general, se mostrará:

#### Información del Dispositivo:
* Fabricante
* Modelo
* Código de dispositivo:
* Versión del Sistema Operativo
* Versión de la App
* Versión del SDK

Un botón permitirá ver las notficaciones enviadas y recibidas por el Dispositivo.

##### Notificaciones Recibidas:
Al clicar sobre el botón Ver notificaciones recibidas, la vista cargará nuevamente la información del dispositivo y también todas las notificaciones enviadas al mismo. Para cada notificación, padrás ver la siguiente información:

* Tipo: Simple o Rica
* Nombre / Mensaje: título de la notificación
* Creación: fecha y hora de creación
* Envío push: fecha y hora de envío
* Confirmación: fecha y hora de confirmación de recepción de Push
* Apertura: fecha y hora en la que el usuario la abrió
* Buzón: si se guardó o no en el buzón del usuario

[![](https://i.imgur.com/86Olyd2l.png)](https://i.imgur.com/86Olyd2.png)


#### Información de Localización:
Siempre que se haya realizado una [integración del SDK](https://developers.twinpush.com/developers) con la geolocalización activa de dispositivos, TwinPush mostrará información relativa a la ubicación del mismo.

* País
* Estado
* Ciudad

#### Datos de Usuario (Custom Properties):
El [SDK](https://developers.twinpush.com/developers) permite el registro de propiedades de usuario en TwinPush que también se mostrarán en la vista de Dispositivos.

[![](https://i.imgur.com/YGhcmOpl.png)](https://i.imgur.com/YGhcmOp.png)


### Exportación:
TwinPush permite la Descarga de toda nuestra base de usuarios mediante la Exportación de un fichero CSV que contiene toda la información de cada uno de los registros de dispositivos.

Al tratarse de una tarea "pesada" TwinPush ofrece la posibilidad de descargarse siempre el último fichero generado así como lanzar el proceso de nuevo para actualizar el fichero.

[![](https://i.imgur.com/D3bhOful.png)](https://i.imgur.com/D3bhOfu.png)



## Ajustes

En los ajustes de la aplicación puedes configurar la consola, gestionar las claves de API de tus integraciones e invitar a las personas que trabajan en ella.

### Detalle de Aplicación:
Podremos modificar los datos principales de nuestra aplicación, tales como:

[![](https://i.imgur.com/ygcawyal.png)](https://i.imgur.com/ygcawya.png)

* **Nombre**: Nombre de la aplicación que se muestra en TwinPush.

* **Subdominio**: Subdominio de TwinPush al que pertenece la aplicación. Este campo es informativo y no puede modificarse desde esta pantalla.

* **Zona horaria**: Permite modificar la zona horaria por defecto de nuestra aplicación. Esto influirá en el envío de notificaciones y en la programación horaria de las campañas. No obstante, en cada campaña podremos definir una zona horaria específica.

* **Icono**: Permite subir una imagen con el icono que identificará nuestra aplicación en TwinPush.

* **Badge por defecto**: Este parámetro configura el número que aparece sobre el icono de nuestra aplicación en los dispositivos iOS. Su valor por defecto es +1.

* **Valores por defecto**:
    * Incluir por defecto las notificaciones nuevas en el buzón de usuario: esta casilla habilita el uso por defecto del buzón, almacenando todas las notificaciones nuevas en el buzón de cada usuario.
    * Notificaciones con "contenido mutable" activado por defecto: marcando esta casilla se habilitará el uso de contenido mutable en las notificaciones a dispositivos iOS, siempre que se haya realizado una integración adecuada con TwinPush.

* **Velocidad de envío máxima permitida**: Aquí puedes ajustar la velocidad máxima de envío de notificaciones. Este parámetro afectará al menú desplegable de velocidad de envío en la configuración avanzada de notificaciones:
    * Inmediata: no hay restricciones en la velocidad de envío.
    * Rápida: velocidad de envío limitada a 100.000 notificaciones por minuto.
    * Normal: velocidad de envío limitada a 10.000 notificaciones por minuto.
    * Lenta: velocidad de envío limitada a 1.000 notificaciones por minuto.

* **Permitir envíos broadcast**: Los envíos broadcast permiten realizar un envío masivo a todos los dispositivos de tu aplicación con una sola notificación. Este parámetro permite restringir esta función según tus necesidades:
    * Desde API y consola web: se permite crear y enviar notificaciones broadcast tanto desde la API como desde la consola web.
    * Solo desde API: se permite crear y enviar notificaciones broadcast únicamente desde la API.
    * Solo desde consola web: se permite crear y enviar notificaciones broadcast únicamente desde la consola web.
    * No permitir: no se permite crear ni enviar notificaciones de este tipo.



### Claves de API

En **Ajustes → Datos de integración** encontrarás el subdominio y el identificador de la aplicación (App ID). El panel **Claves de API** muestra las claves activas o pendientes de esa aplicación. Usa **Claves de aplicación** para el SDK móvil, por ejemplo, para registrar dispositivos. Usa **Claves de servidor** en tus integraciones para enviar notificaciones, consultar dispositivos o leer informes. Las antiguas *API Key* y *API Key Creator* conservan su valor y sus permisos tras la migración.

[![](https://i.imgur.com/yMawrcrl.png)](https://i.imgur.com/yMawrcr.png)

Puedes consultar los detalles de una clave pulsando sobre ella, tanto desde el panel de Ajustes de la aplicación como desde la pantalla de gestión de claves de API.

[![](https://i.imgur.com/HXJCcM2l.png)](https://i.imgur.com/HXJCcM2.png)

El propietario de la aplicación y los usuarios con el rol Administrador pueden gestionar claves. Si usas un rol personalizado, el permiso **Claves de autenticación** permite consultar los detalles y **Gestionar claves de API** permite gestionarlas. Solo puedes conceder permisos que tengas en esa aplicación.

Para acceder a la gestión de claves de API, pulsa **Editar** en el panel **Claves de API** de los ajustes de la aplicación.

[![](https://i.imgur.com/Zzxgiq6l.png)](https://i.imgur.com/Zzxgiq6.png)

**IMPORTANTE:** Los cambios en los permisos, las restricciones por IP, la caducidad o la revocación de las claves de API pueden afectar de forma directa e inmediata al funcionamiento de los servidores de aplicaciones y otros sistemas que realizan peticiones a TwinPush, pudiendo provocar interrupciones del servicio. Antes de realizar cualquier cambio, comprueba las integraciones que utilizan dichas claves y planifica cuidadosamente su modificación, especialmente en entornos de producción.

1. En **Claves de API**, pulsa **Editar** y luego **Crear clave** en el panel del tipo de clave que necesitas.
2. Dale un nombre que identifique la integración, selecciona los permisos y, si procede, introduce las direcciones IP o redes CIDR permitidas, una por línea. Un campo de IP vacío deja la clave sin restricciones propias.
3. Elige la fecha de caducidad y pulsa **Guardar**. Si dejas la fecha vacía al crearla, se aplica la duración predeterminada de ese tipo de clave. La clave es válida hasta el final de la fecha indicada en UTC.
4. Abre la fila de la clave pendiente, pulsa **Mostrar clave** y confirma. Esto la activa. Copia el valor completo y guárdalo de forma segura antes de cerrar el detalle. Solo se muestra una vez. Después podrás identificarla por su prefijo.

**Nota:** Al pulsar **Mostrar clave**, TwinPush muestra una advertencia indicando que el valor completo de la clave solo podrá visualizarse una vez. Asegúrate de disponer de un medio seguro para almacenarlo antes de confirmar esta operación.

Para fijar la **Caducidad predeterminada**, pulsa el icono del lápiz del panel de claves de aplicación o de servidor. Introduce la duración en días o déjala vacía para emitir claves sin caducidad por defecto. Necesitas también el permiso de ajustes de aplicación. El cambio se aplica a las claves nuevas de ese tipo.

   > **Avisos de caducidad:** TwinPush envía avisos por correo electrónico cuando una clave de API se acerca a su fecha de caducidad. Estos avisos ayudan a planificar la renovación o sustitución de la clave antes de que deje de funcionar. Si una clave se utiliza en servidores o integraciones en producción, cualquier cambio en su configuración, rotación, revocación o caducidad puede afectar de forma inmediata al servicio que realiza peticiones a TwinPush. Por ello, conviene planificar estos cambios con antelación y validar la integración tras cada modificación.

Para sustituir una clave activa, abre su detalle y pulsa **Rotar**. Se crea una clave pendiente con los mismos permisos y redes. Muestra y copia la nueva clave, actualiza la integración y comprueba que funciona antes de **Revocar** la anterior. La revocación corta el acceso de inmediato. También puedes revocar una clave caducada para ocultarla del listado y consultarla después con **Mostrar claves revocadas**.



### Filtros por IP

TwinPush tiene listas independientes para el acceso a la consola y para las peticiones de API. Utiliza la IP pública de salida que ve TwinPush. Por ejemplo, la consola puede recibir la IP de la VPN de la oficina y la API, la del servidor que envía notificaciones.

| Qué quieres restringir | Dónde se configura | A quién afecta |
| --- | --- | --- |
| La consola del equipo | Menú de usuario → **Ajustes de autenticación** → **Filtro por IP del equipo** | A los accesos a la consola en todos los subdominios de ese equipo, incluido el inicio de sesión. La API y las rutas públicas, como las notificaciones enriquecidas, quedan fuera. |
| La consola de una aplicación | **Ajustes** de la aplicación → **Filtro por IP de la aplicación** | A los accesos a esa aplicación desde la consola. Si el equipo también tiene filtro, la dirección debe estar permitida por ambos. |
| Las claves de servidor del equipo | Menú de usuario → **Ajustes de autenticación** → **Filtro por IP para claves de servidor** | A las claves de servidor de todas las aplicaciones del equipo, incluidas las migradas. Las claves del SDK y las peticiones de dispositivo sin clave quedan fuera de este filtro. |
| Una clave de API | **Ajustes** de la aplicación → **Claves de API** → **Editar** → selecciona la clave → **Editar** | Solo a las peticiones con esa clave. Si es de servidor, también se aplica el filtro de claves de servidor del equipo. |

El propietario del equipo configura los dos filtros de **Ajustes de autenticación**. Para cambiar el filtro de consola de una aplicación, necesitas el permiso de ajustes de esa aplicación.

Desde los ajustes de la aplicación puedes consultar el estado de su filtro por IP y acceder a su configuración:

[![](https://i.imgur.com/Uj5DLNdl.png)](https://i.imgur.com/Uj5DLNd.png)

1. Abre el panel del filtro de consola o del filtro de claves de servidor del equipo y pulsa **Editar**.

2. Introduce una dirección IPv4, IPv6 o red CIDR por línea. Para activar el filtro de consola, incluye tu IP actual o un rango que la contenga. Para las claves de servidor, introduce las IP de salida de tus servidores.

    [![](https://i.imgur.com/Er0baj1l.png)](https://i.imgur.com/Er0baj1.png)

3. Pulsa **Revisar cambios**. Comprueba las entradas que se añaden y las que se eliminan. Elige **Volver a editar** para corregirlas o **Confirmar y guardar** para aplicarlas. Para desactivar ese filtro, guarda la lista vacía. Los demás filtros siguen aplicándose. Si añades una red al filtro de consola de la aplicación que el equipo solo permite en parte, la revisión indica qué direcciones tendrán acceso.

En los ajustes de la aplicación puedes ver si el equipo tiene activo el filtro para claves de servidor. Solo el propietario puede consultar la lista del equipo desde **Ajustes de autenticación**. Si configuras en una clave una red que está total o parcialmente fuera de esa lista, podrás guardarla y verás un aviso. Solo las direcciones permitidas por ambos filtros podrán usar la clave.



### Gestión de Equipo:

Para dar acceso a una aplicación, abre **Ajustes → Equipo → Añadir nuevo usuario**, introduce el correo, selecciona el rol y pulsa **Invitar**. TwinPush enviará la invitación por correo. En el mismo panel puedes cambiar el rol o retirar el acceso a esa aplicación. Para revisar todas las aplicaciones de una persona o cambiar cómo inicia sesión, consulta [Usuarios del equipo](#usuarios-del-equipo).

[![](https://i.imgur.com/9JLxmO3l.png)](https://i.imgur.com/9JLxmO3.png)


#### Roles de usuario
Los roles predefinidos de aplicación son Invitado, Redactor, Usuario y Administrador.


**Invitado**: los usuarios invitados tienen acceso a:

* Al Dashboard de inicio.
* Listado de dispositivos registrados.
* Listado de las notificaciones push.

**Redactor**: los usuario redactores, además tienen acceso a:

* Gestión de segmentos, pueden crear y editar los segmentos existentes.
* Creación de notificaciones push, pueden crear o editar notificaciones y pueden crear o editar campañas, no obstante no podrán ni enviar las notificaciones ni activar campañas.

**Usuario**:  los usuarios con el rol de usuario, además pueden:

* Envío de notificaciones push, pueden enviar notificaciones y activar campañas.

**Administrador**:  los usuarios administradores tienen el control total de la aplicación y pueden además acceder a:

* Visualizar contenido protegido
* Ajustes de aplicación y configuración de FCM, HMS o APNS.
* Gestión de claves de API de la aplicación y del servidor.
* Gestión del equipo, pueden invitar nuevos usuarios, editar roles de usuarios existentes y revocar accesos de otros usuarios.

[![](https://i.imgur.com/OlK5Z19l.png)](https://i.imgur.com/OlK5Z19.png)


### Servicios de Notificaciones:

Esta sección de configuración de servicios Push permite gestionar los tokens de acceso y certificados necesarios para enviar notificaciones a través de los servicios de Apple, Google y Huawei. Es crucial completar y mantener actualizada esta configuración, ya que de no hacerlo, el envío de notificaciones puede fallar, afectando la comunicación con los usuarios finales.

#### Estado

El estado ayuda a visualizar rápidamente los servicios que ya han sido configurados o si alguno de los servicios requiere atención.

[![](https://i.imgur.com/kfOyD8hl.png)](https://i.imgur.com/kfOyD8h.png)


* **Configurado**: Indica que se ha completado la configuración del servicio. Es importante destacar que TwinPush no realiza ninguna validación de los datos introducidos, por lo tanto, el estado "Configurado" no garantiza que los datos sean correctos.

* **Advertencia**: Indica que la configuración ingresada requiere atención. Esto puede deberse a que el certificado .p12 del Servicio APNS de Apple está dentro de los 30 días de su fecha de expiración o a que actualmente se está utilizando la API FCM Heredada (legacy) de Google la cual ya ha sido declarado obsoleta.

* **No configurado**: Indica que no se han introducido datos para la configuración del servicio.

**Nota 1**: Solo los usuarios con el rol de Administrador podrán editar la configuración de los servicios.


**Nota 2**: Ahora, los iconos de Apple, Android y Huawei mostrados en cada App en la vista de **Aplicaciones** indican que esos son servicios de Notificaciones han sido configurados para dicha App.


[![](https://i.imgur.com/zHiiKn8l.png)](https://i.imgur.com/zHiiKn8.png)



#### Configuración FCM, HMS y APNS

Para poder enviar notificaciones Push a través de TwinPush, es necesario configurar los Certificados o Claves de acceso necesarios de los servicios [APNs de Apple](https://developer.apple.com/library/archive/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/APNSOverview.html), [FCM de Google](https://firebase.google.com/docs/cloud-messaging/) y [HMS Servicios Móviles de Huawei](https://developer.huawei.com/consumer/en/hms/). Estos Certificados o Claves deberán ser proporcionados por el equipo de desarrollo de la Aplicación. más información en la [documentación de integración del SDK](https://developers.twinpush.com/developers). 

#### Apple Push Notification Service (APNs)

TwinPush ofrece dos manera de autenticación contra los servicios de Apple: autenticación basada en token (.p8) o por certificado .p12. Selecciona el método de autenticación en el menú desplegable. [Ver la documentación de APNs](https://developer.apple.com/documentation/usernotifications/registering-your-app-with-apns)

[![](https://i.imgur.com/m8DD9c5l.png)](https://i.imgur.com/m8DD9c5.png)



* **Autenticación por certificado .p12**: Sube el fichero del certificado e introduce la contraseña correspondiente y el ID de Paquete de la aplicación. Por último, debemos tener en cuenta de marcar la casilla "aplicación tiene certificado de distribución" sólo si hemos compilando una version de "Producción" dirigida al Store.

[![](https://i.imgur.com/V0sYXzxl.png)](https://i.imgur.com/V0sYXzx.png)


**Nota**: Ten en cuenta que el certificado .p12 debe renovarse anualmente. TwinPush mantiene un control sobre la fecha de caducidad de tu certificado APNS, mostrando una alerta cuando reste poco tiempo para su caducidad, evitando errores de certificado no válido, que provocaría errores de envío a dispositivos iOS. Ten en cuenta que TwinPush no te enviará ningún correo electrónico cuando tu certificado esté a punto de caducar.



* **Autenticación basada en token**: Sube el fichero de la clave de autenticación Token (fichero .p8), e introduce el ID de la clave de autenticación, el ID de equipo y el ID del paquete. Finalmente, marca la casilla "aplicación tiene certificado de distribución" sólo si estamos compilando una version de "Producción" dirigida al Store.

[![](https://i.imgur.com/iTPEEUbl.png)](https://i.imgur.com/iTPEEUb.png)


**Nota**: la clave de autenticación por Token .p8, no tiene caducidad.


#### Firebase Cloud Messaging (FCM)

TwinPush gestiona dos métodos para acceder a los servicios de mensajería de Google Firebase Cloud Messaging (FCM) el primero, por API Key llamado "Heredada" (Legacy) o el segundo por fichero JSON llamado "HTTP v1". Selecciona el método en el menú desplegable.

[![](https://i.imgur.com/YKTflurl.png)](https://i.imgur.com/YKTflur.png)


* **API Key "Heredada"**: sólo hay que pegar el API Key y el nombre del Paquete en las casillas correspondientes y darle al botón "Actualizar". 

[![](https://i.imgur.com/UQtso1Tl.png)](https://i.imgur.com/UQtso1T.png)


**Importante**: Los usuarios de API Key heredada deberán migrar al método "HTTP v1" antes del 20 de Junio de 2024.


* **HTTP v1**: Sólo sube el fichero JSON con la clave privada de la cuenta de servicio de la [consola de Firebase](https://console.firebase.google.com/) y pulsa el botón "Actualizar".

[![](https://i.imgur.com/T2YgqgVl.png)](https://i.imgur.com/T2YgqgV.png)


**Importante**: Comprobar que la API de Firebase Cloud Messaging (V1) esté habilitada en el Proyecto.

[![](https://i.imgur.com/cvkZqcsl.png)](https://i.imgur.com/cvkZqcs.png)



#### Huawei Mobile Services (HMS)


Para enviar notificaciones Push usando los servicios móviles de Huawei (HMS), será necesario obtener en la [consola AppGallery Connect](https://developer.huawei.com/consumer/en/console#/serviceCards/) de Huawei, en la sección Credenciales, el **Identificador cliente Huawei** así como la **Clave cliente Huawei** del proyecto y pegarlos en las casillas correspondientes y pulsar el botón "Actualizar".

[![](https://i.imgur.com/ufchj7El.png)](https://i.imgur.com/ufchj7E.png)


## Ajustes de Autenticación

Desde los ajustes de autenticación, el propietario de la cuenta TwinPush con dominio propio, puede configurar los filtros de acceso por IP, exigir la autenticación en dos factores y configurar la autenticación mediante SAML (SSO).


[![](https://i.imgur.com/w0ZBJefl.png)](https://i.imgur.com/w0ZBJef.png)


Al entrar en los ajustes de autenticación se presentan las distintas configuraciones


[![](https://i.imgur.com/qRo1lACl.png)](https://i.imgur.com/qRo1lAC.png)

### Ámbito de los filtros por IP

TwinPush permite restringir por dirección IP tanto el acceso a la consola como el uso de las claves de API de servidor.

Los filtros por IP de acceso a la consola pueden configurarse a nivel de aplicación y a nivel de equipo, tal y como se describe en la sección [Filtros por IP](#filtros-por-ip).

El siguiente esquema muestra el ámbito de aplicación de los distintos filtros por IP

[![](https://i.imgur.com/dJY21kLl.png)](https://i.imgur.com/dJY21kL.png)

### Filtro por IP del equipo

Permite restringir por dirección IP el acceso de los usuarios del equipo a todas las secciones de la consola en todos los subdominios del equipo. Este filtro tiene prioridad sobre los filtros por IP de las aplicaciones y no afecta al acceso a la API ni a las rutas públicas.

Para configurar el filtro, pulsa sobre **Editar** e introduce las direcciones IP o rangos de red permitidos, uno por línea. Se admiten direcciones IPv4, IPv6 y redes en formato CIDR.


[![](https://i.imgur.com/NDWb3hvl.png)](https://i.imgur.com/NDWb3hv.png)

Es necesario incluir tu dirección IP actual o un rango que la contenga. Pulsa sobre **Revisar cambios** para continuar con la configuración.

Para desactivar el filtro, deja vacía la lista de redes permitidas.

Al configurar un filtro por IP en una aplicación, TwinPush muestra un aviso si alguna de las direcciones o redes introducidas no está permitida por el filtro del equipo.


### Filtro por IP para claves de servidor

Permite restringir por dirección IP el uso de las claves de API de servidor de todas las aplicaciones del equipo, incluidas las claves migradas.

Cada clave de servidor puede disponer de su propio filtro por IP. Si ambos filtros están configurados, la dirección IP de origen debe estar permitida por ambos.

Para configurar el filtro, pulsa sobre **Editar** e introduce las direcciones IP o redes de salida de tus servidores, una por línea. Se admiten direcciones IPv4, IPv6 y redes en formato CIDR.

[![](https://i.imgur.com/Hs27jbKl.png)](https://i.imgur.com/Hs27jbK.png)

Pulsa sobre **Revisar cambios** para continuar con la configuración.

Para desactivar el filtro a nivel de equipo, deja vacía la lista de redes permitidas.


### Autenticación en dos factores obligatoria

El propietario del equipo puede exigir el uso de la autenticación en dos factores (2FA) a todos los usuarios que accedan mediante contraseña a los subdominios del equipo, incluido el propio propietario.

Para activar esta opción, marca la casilla **Exigir autenticación en dos factores** y pulsa sobre **Guardar cambios**.

[![](https://i.imgur.com/q1es3PRl.png)](https://i.imgur.com/q1es3PR.png)

Los usuarios que todavía no tengan activada la autenticación en dos factores deberán configurarla desde **Mi cuenta** antes de poder acceder al resto de la consola.

Este requisito no se aplica a las sesiones iniciadas mediante SAML (SSO).




## Autenticación con SAML/SSO

TwinPush cuenta con integración con SAML para la autenticación mediante SSO (Single Sign-On) a través de Proveedores de Identidad (IdP) como Microsoft Entra ID, Google Workspace, entre otros.

Desde tu Proveedor de Identidad podrás gestionar por ejemplo: la autenticación de tus usuarios, las políticas de contraseñas, los factores de autenticación y el control de acceso. 

> Importante: TwinPush no gestiona ni sincroniza automáticamente los usuarios creados en el IdP. Solo pueden iniciar sesión aquellos usuarios que hayan sido invitados desde la gestión de equipo de TwinPush.
 
Aunque la autenticación se realiza a través del IdP, la gestión de permisos y roles de usuario dentro de TwinPush sigue siendo administrada desde la gestión de Equipo de TwinPush.


> **Solo el propietario de tu cuenta TwinPush puede acceder a la configuración de autenticación mediante SAML/SSO.**  
> [Contáctanos](mailto:support@twincoders.com) si necesitas que habilitemos dicha funcionalidad en tu cuenta.


Para acceder a la configuración, haz clic en tu nombre de usuario en la parte superior derecha de la consola y selecciona la opción **Ajustes de autenticación** en el menú desplegable.


[![](https://i.imgur.com/w0ZBJefl.png)](https://i.imgur.com/w0ZBJef.png)

Si nunca antes has configurado los parámetros de SAML/SSO, se mostrará la siguiente interfaz inicial: 

[![](https://i.imgur.com/MlGyu2Yl.png)](https://i.imgur.com/MlGyu2Y.png)


Haz clic en el botón **Editar configuración** para comenzar con la configuración del Proveedor de Identidad (IdP).



### SAML en el lado IdP

En tu Proveedor de Identidad, deberás crear una Aplicación, por ejemplo "TwinPush SSO", y añadir a los usuarios que quieras que tengan acceso a dicha Aplicación. 
 
Los parámetros básicos que deberás copiar en la aplicación de tu Proveedor de Identidad (por ejemplo, Azure Entra ID o Google Workspace) para la integración con TwinPush son los siguientes:


- **Identificador de identidad (Entity ID):**  
  `https://tudominio.twinpush.com/saml/metadata/<token-unico>.xml`\*

- **Dirección URL de respuesta (ACS URL):**  
  `https://tudominio.twinpush.com/saml/acs`

- **Dirección URL de cierre de sesión (SLO URL):**  
  `https://tudominio.twinpush.com/saml/slo`

**Atributos:**

- **Identificador de usuario único (`nameid`):** `user.mail`


> \* El valor `<token-unico>` corresponde a una cadena alfanumérica generada por TwinPush de forma única para cada cuenta. 

Puedes copiar los parámetros de configuración de SAML para tu Proveedor de Identidad en esta misma página, más abajo en **Configuración del proveedor de servicio (SP)**.


[![](https://i.imgur.com/YZueCeHl.png)](https://i.imgur.com/YZueCeH.png)



### SAML en el lado TwinPush

TwinPush ofrece tres formas de configurar tu Proveedor de Identidad (IdP) para el protocolo SAML:

- **Manual**
- **Desde una URL de metadata**
- **Desde un archivo de metadata XML**

[![](https://i.imgur.com/QQLSchtl.png)](https://i.imgur.com/QQLScht.png)


Independientemente de la forma que utilices para configurar la autenticación, encontrarás los siguientes elementos comunes: el **Nombre de Proveedor** y el **Modo de Autenticación**.


> Estos elementos estarán disponibles en todas las pestañas de configuración SAML y modifican cómo se presenta la página de inicio de sesión de TwinPush



#### Nombre del proveedor

   Se trata de un nombre descriptivo que identifique a tu proveedor de identidad. Este nombre se mostrará como una opción visible en la pantalla de inicio de sesión de TwinPush.  
  Ejemplo: `Microsoft Entra ID`

[![](https://i.imgur.com/7wa39f0l.png)](https://i.imgur.com/7wa39f0.png)



#### Modo de autenticación

   Que define cómo tus usuarios podrán acceder a TwinPush desde la página de inicio de sesión:


  - **Solo usuario y contraseña:** Solo se permite el acceso mediante el formulario tradicional de inicio de sesión.

  - **Usuario y contraseña o SAML:** El equipo admite ambos métodos. El propietario puede exigir SAML a personas concretas desde [Usuarios del equipo](#usuarios-del-equipo).

  - **Solo SAML:** Obliga a todos los usuarios a autenticarse exclusivamente a través de SAML/SSO.


> **Nota importante:** la primera vez que configures el acceso mediante SAML/SSO, selecciona el modo de autenticación **Usuario y contraseña o SAML**. Realiza las pruebas necesarias y asegúrate de que puedes acceder correctamente a tu cuenta y a los **Ajustes de autenticación** usando SSO. Solo entonces, si lo deseas, podrás cambiar este ajuste a **Solo SAML**.


[![](https://i.imgur.com/nD3LXs5l.png)](https://i.imgur.com/nD3LXs5.png)


En la siguiente imagen se ve la página de inicio de sesión de TwinPush, donde aparece el **Nombre del proveedor** que hemos configurado y el **modo de autenticación "Usuario y contraseña o SAML"** que hemos seleccionado.


[![](https://i.imgur.com/7bRImLQl.png)](https://i.imgur.com/7bRImLQ.png)


A continuación, selecciona la pestaña del método de configuración: manual, por URL de metadata o por archivo de metadata que prefieras utilizar. 


#### Configuración manual

La pestaña predeterminada es **Manual** donde podrás configurar tu Proveedor de Identidad introduciendo los datos manualmente.

[![](https://i.imgur.com/IPmUt0jl.png)](https://i.imgur.com/IPmUt0j.png)



Deberás completar los siguientes campos:

- **ID de proveedor de identidad (obligatorio):** Identificador único del proveedor de identidad (Entity ID).  
  Ejemplo: `https://sts.windows.net/7efceb08-44b4-e056-b8f8-6e625cd6600d/`

- **URL de login de IDP (obligatorio):** Dirección a la que se redirigirá a los usuarios para autenticarse.  
  Ejemplo: `https://login.microsoftonline.com/7efceb08-44b4-e056-b8f8-6e625cd6600d/saml2`

- **URL de logout de IDP (opcional):** Dirección para el cierre de sesión único (Single Logout), si tu proveedor la ofrece.  
  Ejemplo: `https://login.microsoftonline.com/7efceb08-44b4-e056-b8f8-6e625cd6600d/saml2`

- **Certificado de IDP (obligatorio):** Certificado X.509 proporcionado por tu proveedor de identidad. Se utiliza para validar las respuestas SAML firmadas.

Una vez completados los campos haz clic en el botón **Crear ajustes de SAML**


#### Configuración desde URL de metadata

Este método permite importar automáticamente los datos de configuración del proveedor de identidad mediante una URL de metadatos SAML.

- **URL de metadata (obligatorio):** Introduce la URL proporcionada por tu proveedor de identidad. TwinPush recuperará desde esa URL los parámetros necesarios para establecer la conexión (Entity ID, URL de login, certificado, etc.).


[![](https://i.imgur.com/v1mXjuel.png)](https://i.imgur.com/v1mXjue.png)


#### Configuración desde archivo de metadata

Esta opción permite subir un archivo `.xml` de metadatos SAML exportado desde tu Proveedor de Identidad.

- **Archivo de metadata (obligatorio):** Selecciona el archivo XML proporcionado por el IdP. TwinPush extraerá del archivo todos los datos necesarios para completar la configuración de SAML automáticamente.

> Este método es especialmente útil cuando el proveedor de identidad no expone una URL pública de metadatos, pero permite su descarga manual.


[![](https://i.imgur.com/ADNe6oml.png)](https://i.imgur.com/ADNe6om.png)


### Guardar y editar

Una vez completados los campos y guardada la configuración, se mostrará un resumen de los datos registrados. Desde esta vista podrás revisar los valores ingresados y, si lo necesitas, hacer clic en el botón **Editar configuración** para realizar modificaciones en cualquier momento.


[![](https://i.imgur.com/y7fNt1tl.png)](https://i.imgur.com/y7fNt1t.png)



### Prueba de acceso

Una vez configurado tu proveedor de identidad y guardados los cambios, es recomendable realizar una prueba de acceso mediante SAML para verificar que todo funciona correctamente.

> **Importante:**  
> Durante la primera configuración, selecciona siempre el modo de autenticación **Usuario y contraseña o SAML**.  
> Esto te permitirá seguir accediendo a TwinPush con tus credenciales tradicionales en caso de que la integración con SAML falle.  
> Si seleccionas directamente **Solo SAML** y ocurre un error en la configuración, podrías perder el acceso a tu cuenta.  
>  
> Se recomienda cambiar al ajuste **Solo SAML** únicamente después de haber realizado las pruebas y confirmado que puedes acceder correctamente a tu cuenta y a los **Ajustes de autenticación** mediante SSO.

Para realizar la prueba, cierra la sesión actual e intenta iniciar sesión desde la pantalla principal de acceso a TwinPush, seleccionando la opción correspondiente a SSO con el nombre del proveedor configurado.


[![](https://i.imgur.com/ApG1CnVl.png)](https://i.imgur.com/ApG1CnV.png)



## Usuarios del equipo

El propietario de una cuenta TwinPush con subdominio propio puede consultar y gestionar de forma centralizada los usuarios de su equipo.

Para acceder a esta sección, abre el menú de usuario de la esquina superior derecha y selecciona **Usuarios del equipo**.

[![](https://i.imgur.com/WiaQnPEl.png)](https://i.imgur.com/WiaQnPE.png)

El listado muestra el nombre y correo electrónico de cada usuario, el estado de la autenticación en dos factores (2FA), los métodos de acceso permitidos y el número de aplicaciones del equipo a las que tiene acceso.

Puedes buscar a un usuario por su nombre o dirección de correo electrónico.

[![](https://i.imgur.com/9wL56wWl.png)](https://i.imgur.com/9wL56wW.png)

Pulsa sobre el nombre del usuario para acceder a su ficha, donde podrás consultar la siguiente información:

* **Detalles de accesos**: fecha y hora del último inicio de sesión, dirección IP del último inicio de sesión, IP actual y número total de accesos.
* **Métodos de acceso permitidos**: métodos de autenticación habilitados para el usuario y estado de la autenticación en dos factores.
* **Aplicaciones del equipo**: aplicaciones a las que tiene acceso el usuario y el rol asignado en cada una.

[![](https://i.imgur.com/QX4fTwUl.png)](https://i.imgur.com/QX4fTwU.png)

### Exigir SAML a una persona

1. En **Ajustes de autenticación**, comprueba que el modo del equipo es **Usuario y contraseña o SAML** y que esa persona puede iniciar sesión con el proveedor de identidad.
2. En su ficha de **Usuarios del equipo**, pulsa **Editar métodos de acceso**. Deja marcado el proveedor **SAML**, desmarca **Usuario y contraseña** y pulsa **Guardar cambios**.
3. Pídele que abra una ventana de navegación privada e inicie sesión en un subdominio del equipo con el proveedor SAML. Para volver a permitirle el acceso mediante contraseña, marca de nuevo **Usuario y contraseña** y guarda los cambios.

La selección se aplica a esa persona en todos los subdominios del equipo. En modo mixto, el formulario de contraseña sigue visible para el equipo, pero rechaza el acceso de quienes solo tienen habilitado SAML. Solo puedes habilitar para una persona los métodos de acceso que permite el equipo. Si desmarcas todos, la persona no podrá iniciar sesión en ese equipo, aunque conserve sus roles en las aplicaciones.

### Retirar el acceso al equipo

Para dar de baja a alguien en todo el equipo, en su ficha pulsa **Retirar acceso al equipo**, revisa las aplicaciones afectadas y confirma con **Retirar acceso**.

Se retiran sus accesos a todos los subdominios y aplicaciones del equipo, incluidas las invitaciones pendientes. El usuario conserva los accesos que pueda tener a otros equipos de TwinPush.

Si la persona es propietaria de una aplicación del equipo, primero debes transferir la propiedad de dicha aplicación. Si nunca ha iniciado sesión y este era su último acceso, también podría eliminarse la cuenta sin uso.
