# Beet



## Introducción

Beet es un proyecto integrador basado en la aplicación de compartir coche (BlaBlaCar) propuesto a los alumnos de 2º de DAM de la Universidad Europea de Madrid. Nuestra propuesta es esta aplicación, la cual diferencia entre usuarios, conductores y pasajeros, para realizar un trayecto desde su ubicación hasta la Universidad Europea.


## Requisitos

* Sistema Operativo: Android
* SDK Minima: API 16, Android 4.0.x (Jelly Bean)
* Compilación con JDK 1.7
* Dispositivos: Smartphones y Tablet

## Permisos

//Esperando a que el adriancito me diga los permisos

## Virtualización y Pruebas

Para llevar a cabo las pruebas y poder testear la aplicación vamos a usar varios dispositivos

### Físicos

* Moviles: BQ M5(5") Version 6.0.1, LG NEXUS 4 (4.7") Version 5.1, Xiaomi Mi Note Pro (5,7") Version 7.0
* Tablets: Google Nexus 10

### Virtuales

* Moviles: Google Nexus 5x (5,2") Version 7.0

## Diseño

### Fuente
Se ha usado la fuente gratuita [Mistletoe de Barland](http://www.dafont.com/es/search.php?q=mistletoe) de [Dafont](http://www.dafont.com/es/)

### Paleta
* Se ha usado la siguiente paleta de colores. Cabe destacar que de dichos colores se usan diferentes tonalidades para representar sombreados. 
![](http://i.imgur.com/hsqVJuY.png)

### Mock Ups
Puede ver todas las ventanas creadas en un principio de la aplicacion en el siguiente enlace al [Mock Up](https://app.moqups.com/Adrican/IENc3mGDKQ/view/page/a99716fc7)

En un principio tuvimos una idea de logo y estética de la aplicación, tuvimos varias opciones de logo, las cuales tuvimos que descartar hasta quedarnos con el siguiente logo:

![](http://i.imgur.com/sqwyUsg.png)

* Pantalla Registro

![](http://i.imgur.com/u1JVe0M.png)

* Pagina Registro 2

![](http://i.imgur.com/mK6Cuna.png)

* Mis Rutas

![](http://i.imgur.com/XXfpyka.png)


### IconSets

[Material.io](https://material.io/icons/)

![](http://i.imgur.com/kukX94f.png)

![](http://i.imgur.com/0nZKWx3.png)


## Caracteristicas de la App

*  Nuestra app, comienza con un splash screen con el logo de nuestra app, y después 3 botones, uno para loguearse, uno para registrarse, y otro para registrarse utilizando la cuenta de Google ya que casi todo el mundo posee una cuenta de Google.

*  En el registro habrá que poner nuestro nombre y apellidos, un email y una contraseña (no habrá nickname ya que nos loguearemos con el correo). Podremos poner una foto, la cual no será obligatoria, aunque sí muy recomendable ya que a la gente le interesa ver cómo eres ya que vais a ir juntos en un coche. Por último la opción “donde vives” para que aparezcan nada más entrar a la aplicación las rutas que hay desde tu ubicación o las más cercanas además de tu nacionalidad e idiomas que hablas ya que en la Universidad Europea hay muchos extranjeros y quizá la gente por ejemplo Italiana que no sabe mucho español, acabe seleccionando gente con su nacionalidad o que hablan italiano por ejemplo.

*  Nada más entrar a la app aparecerán todas las rutas creadas más cercanas a la posición donde hayas indicado que vives para que puedas seleccionar directamente. En esta pestaña encontrarás un float button para buscar.

*  En la siguiente pestaña, tendremos las rutas que tu hayas creado, y un float button para añadir una ruta más.

*  Para crear ruta, seleccionaremos dando click al mapa, el origen y el destino de la ruta que crearás y mostrará en el mapa la ruta, después, seleccionaremos los días que estará disponible tu ruta, ya que a lo mejor hay algún día que no puedes llevar a nadie por el motivo que sea, está bien tener que elegir los días. Por último, una foto de tu coche y la marca ya que los pasajeros cuando esperen tu coche llegar para recogerles, sepan que coche están esperando (la foto no será obligatoria). Y para finalizar, el seguro ya que esto es muy importante pues hay seguros que no cubren al acompañante, además unos botones para seleccionar las prohibiciones en el coche como prohibido fumar etc... y el precio por cada pasajero además del número de estos.

*  La última pestaña será la de un historial de los viajes realizados.

*  Y lo último es que habrá será un side menú para ir a las opciones importantes además de las valoraciones que te hayan hecho tanto como conductor, como pasajero y también implementaremos un chat para que los usuarios se pongan en contacto por ahí.

*  Nos falta poner en el mockup la pestaña de chat y de perfil además de la de historial ya que hemos superado el límite de elementos permitidos y no hemos podido implementarlos en la app de Moqups.