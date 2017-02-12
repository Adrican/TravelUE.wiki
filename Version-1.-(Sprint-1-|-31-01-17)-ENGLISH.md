# Beet



## Introducción

Beet es un proyecto integrador basado en la aplicación de compartir coche (BlaBlaCar) propuesto a los alumnos de 2º de DAM de la Universidad Europea de Madrid. Nuestra propuesta es esta aplicación, la cual diferencia entre conductores y pasajeros, para realizar un trayecto desde su ubicación hasta la Universidad Europea.

Beet is a proposed project by our university (Universidad Europea de Madrid) which idea is based on the app for sharing car BlaBlaCar. Our proposal is this app, that differences between drivers and passengers. We have used, Java as programming language and Android Studio as IDE.


## Technical requirements

* Operative System: Android
* Minimum SDK: API 16, Android 4.0.x (Jelly Bean)
* JDK Compilation 1.7
* Devices: Smartphones and Tablet

## Permissions

//Waiting for adriancito to tell me the permissions

## Tests and Virtualization

Para llevar a cabo las pruebas y poder testear la aplicación vamos a usar varios dispositivos
To bring about the tests, we are going to use different devices.

### Physical devices

* Smartphones: BQ M5(5") Version 6.0.1, LG NEXUS 4 (4.7") Version 5.1, Xiaomi Mi Note Pro (5,7") Version 7.0
* Tablets: Google Nexus 10

### Virtual devices

* Smartphones: Google Nexus 5x (5,2") Version 7.0

## Design

### Font
We have used the free font [Mistletoe de Barland](http://www.dafont.com/es/search.php?q=mistletoe) de [Dafont]
(http://www.dafont.com/es/)

### Color palette
* Se ha usado la siguiente paleta de colores. Cabe destacar que de dichos colores se usan diferentes tonalidades para representar sombreados. 
We have used the following color palette. It is noted, that we use different tones to represent shades.
![](http://i.imgur.com/hsqVJuY.png)

### Mock Ups
You can see the different windows created at the beggining of the app in the following link for Mock Up
(https://app.moqups.com/Adrican/IENc3mGDKQ/view/page/a99716fc7)

En un principio tuvimos una idea de logo y estética de la aplicación, tuvimos varias opciones de logo, las cuales tuvimos que descartar hasta quedarnos con el siguiente logo:
At the beggining we had an idea for the logo and the esthetic of the app, we had some different options for the logo that we discard until we selected the following logo.

![](http://i.imgur.com/sqwyUsg.png)

* Register window

![](http://i.imgur.com/u1JVe0M.png)

* Second Register Window

![](http://i.imgur.com/mK6Cuna.png)

* Our routes

![](http://i.imgur.com/XXfpyka.png)


### IconSets

[Material.io](https://material.io/icons/)

![](http://i.imgur.com/kukX94f.png)

![](http://i.imgur.com/0nZKWx3.png)


## App Characteristics

*  Nuestra app, comienza con un splash screen con el logo de nuestra app, y después 3 botones, uno para loguearse, uno para registrarse, y otro para registrarse utilizando la cuenta de Google ya que casi todo el mundo posee una cuenta de Google.
Our App, begin with an splash screen with the app logo, after this, we can see three button, one for the login, another one for signing up, and the last one for registering using a Google account.

*  En el registro habrá que poner nuestro nombre y apellidos, un email y una contraseña (no habrá nickname ya que nos loguearemos con el correo). Podremos poner una foto, la cual no será obligatoria, aunque sí muy recomendable ya que a la gente le interesa ver cómo eres ya que vais a ir juntos en un coche. Por último la opción “donde vives” para que aparezcan nada más entrar a la aplicación las rutas que hay desde tu ubicación o las más cercanas además de tu nacionalidad e idiomas que hablas ya que en la Universidad Europea hay muchos extranjeros y quizá la gente por ejemplo Italiana que no sabe mucho español, acabe seleccionando gente con su nacionalidad o que hablan italiano por ejemplo.
In the signing in, we will need to write our full name, an email and a passsword (we will not need a nickname because the login in it is going to be with the email account. We will be able to upload a profile picture which is not going to be necessary but is very recommendable because maybe some people will want to know how are you phisically because you are going to share a car with that person. For the last thing, the option "Where do you live?" that is going to be usefull for once you are inside the App, the routes that are going to appear first, will be the ones that are more near your location. Also this, the languages you speak and your nacionality is important, because in our university we have lot of people from different countries, and maybe the language or the nacionality, is a good thing to value for choosing a person.

*  Nada más entrar a la app aparecerán todas las rutas creadas más cercanas a la posición donde hayas indicado que vives para que puedas seleccionar directamente. En esta pestaña encontrarás un float button para buscar.
The first thing that is going to appear in the App, are the nearest routes to your location. In this window, you will find a floating button to search a route.

*  En la siguiente pestaña, tendremos las rutas que tu hayas creado, y un float button para añadir una ruta más.
In the next tab, you will see the routes you have created and a floating button, to add a route.

*  Para crear ruta, seleccionaremos dando click al mapa, el origen y el destino de la ruta que crearás y mostrará en el mapa la ruta, después, seleccionaremos los días que estará disponible tu ruta, ya que a lo mejor hay algún día que no puedes llevar a nadie por el motivo que sea, está bien tener que elegir los días. Por último, una foto de tu coche y la marca ya que los pasajeros cuando esperen tu coche llegar para recogerles, sepan que coche están esperando (la foto no será obligatoria). Y para finalizar, el seguro ya que esto es muy importante pues hay seguros que no cubren al acompañante, además unos botones para seleccionar las prohibiciones en el coche como prohibido fumar etc... y el precio por cada pasajero además del número de estos.
To create a route, we will select in the map the origin and the destination of the route you want to create and this will show in the map the route as Google maps does. After this, we will select the days we are offering the ride, and the time.
And for the last thing, you can add a picture of your car, and your type of car insurance (the picture is not obligatory). Finishing, you can select, the things you permit in your car, like smoking or eating in the car, and the number of passengers you allow.

*  La última pestaña será la de un historial de los viajes realizados.
The last tab, is an history of the trips you have done.

*  Y lo último es que habrá será un side menú para ir a las opciones importantes además de las valoraciones que te hayan hecho tanto como conductor, como pasajero y también implementaremos un chat para que los usuarios se pongan en contacto por ahí.
The last thing, is a side menu, to go to all the important options and also your reviews as a passenger or a driver. We also want to implement a chat.

*  Nos falta poner en el mockup la pestaña de chat y de perfil además de la de historial ya que hemos superado el límite de elementos permitidos y no hemos podido implementarlos en la app de Moqups.
In the Mockup (moqups.com) we dont have more free space to add the chat and the profile tab.