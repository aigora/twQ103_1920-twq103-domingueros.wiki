# DOMINGUEROS
En esta aplicación podrás ser un perfecto dominguero conociendo las mejores actividades que realizar en la Comunidad de Madrid. Tras registrarse podrás buscar la información de una manera sencilla con filtros de zona o precio.

***

## FUNCIONALIDAD DE LA APLICACIÓN

En el inicio de la aplicación podemos ver todas la opciones que nos da la aplicación pero no te permite usarlas hasta que te registras o inicias sesión.

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/Men%C3%BA_inicial.PNG)

Si se selecciona un apartado que necesita registrarse saltará un aviso diciendo que antes de obtener la información deseada se debe de iniciar sesión o registrarse. De esta manera aparecerá de nuevo el menú principal para poder registrarse.


***

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/Sin_regis.PNG)

En la opción de registrarse se deben rellenar unos datos simples, que se guardarán para poder acceder en otro momento. Justo después ya se podrá acceder a todas las opciones.

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/Registrarse.PNG)

En caso de que algún dato se introduzca mal, como unos mínimos de caracteres en la contraseña se pedirá de nuevo. Tampoco se pueden dejar datos en blanco ya que no te dejará registrarte.

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/Contrase%C3%B1acorta.PNG)

Si se elige la opción de iniciar sesión se pedirán los datos del email y contraseña, si alguno está mal se pedirán de nuevo.

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/Falloiniciarsesion.PNG)

Tras registrarse o iniciar sesión aparecerá una adaptación del menú.

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/Segundomenu.PNG)

En la opción 3 te mostrará en la pantalla una actividad aleatoria de un fichero especial de actividades que irá cambiando cada vez que se entre. 

 ![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/Nuevoseventos.PNG)

Si se quiere ver más cosas se debe seguir las indicaciones, se podrá ver hasta 2 eventos.

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/Nuevoseventos2.PNG)

En la opción 4 al seleccionarla se podrán leer todas las actividades y su zona, de manera que si se quiere ver todas las posibilidades se podrá acceder en esta opción.

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/todas%20las%20actividades.PNG)

En el apartado 5 te llevará a un tercer menú donde se podrá seleccionar la opción de filtro.

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/opcionfiltro.PNG)

Si se elige el filtro de zona entonces deberás seleccionar la zona con las indicaciones que se da.

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/filtrozona.jpg)

Si se elige el filtro de precio entonces deberás introducir por el teclado el dinero que se quiere gastar y a continuación saldrán las actividades.

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/filtroprecio.jpg)

El último punto es el de reseñas se verá información guardada de comentarios de lugares que ya se han visitado y si están recomendados con una puntuación de estrellas.

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/Rese%C3%B1as1.PNG)

Se darán dos opciones, si se quiere salir se seleccionara 0, pero si se quiere añadir alguna recomendación se introducirá por teclado el número 1. Se pedirán algunos datos y tu recomendación, y de esta manera se quedará guardada.

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/rese%C3%B1as2.PNG)

Si se desea salir de la aplicación, en el menú se seleccionará el número 7 y este te sacará de la aplicación.

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/Salir.PNG)

***

## DIAGRAMA DE FLUJO DE LA APLICACIÓN
![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/Diagrama%20de%20flujo%20Domingueros_page-0001.jpg)

***

## CURIOSIDADES DE LA APLICACIÓN
Hemos incluido  la librería `<stdbool.h>` con el fin de facilitar la escritura y razonamientos  mediante variables booleanas, un tipo de variable con dos valores posibles: verdadero (`< bool variable = true>`) o falso (`< bool variable = false>`). De esta manera, es más fácil detectar: si el usuario introduce correctamente un correo electrónico o incluso para indicar fácilmente si el correo introducido en “Iniciar sesión”  es igual a algún otro correo de una cuenta ya creada.

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/MicrosoftTeams-image.png)

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/MicrosoftTeams-image%20(1).png)

Hemos incluido la librería `<stdlib.h>` para utilizar la función rand(),  que nos permite obtener números aleatorios cada vez que la llamamos. 
Para completar el código es necesario añadir:  `<srand(time(NULL))>`

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/srand2.png)

Empleamos la función `<rand()>`, que calcula los número aleatorios partiendo de un número inicial, y  que haciendo cuentas saca el numero aleatorio. Para el segundo número aleatorio echa las mismas cuentas , por lo que si volvemos a ejecutar el programa salen los mismos números. Para evitar este problema usamos `<srand()>`, a la que le pasa de parámetro un número que se utilizará como número inicial para las cuentas. Como no podemos ponerle un número fijo, usamos la función `<time()>`, de manera  que el número aleatorio que se obtenga va a depender del instante de tiempo en que se ejecute el programa.
En este caso , se escoge uno aleatoriamente entre 1 y 16, que representan cada línea del fichero. Con el objetivo de mostrar al usuario como máximo 2 eventos aleatorios del fichero.

Hemos usado una palabra clave de C como es `<typedef >` para poder dar un nombre a los tipos de datos ya definidos.

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/srand1.png)

***

## FICHEROS UTILIZADOS
1. Actividadesprecio.txt

En este fichero están registradas todas las actividades con sus precios y la zona en la que se encuentran. Lo utilizamos en la opción de todas las actividades (donde imprimimos en pantalla las actividades y la zona, pero no el precio), además de en las funciones de filtrado de zona y precio.

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/ficheros1.png)

2.USUARIOS.txt

En este fichero se guardan los distintos datos requeridos para registrarse, que después se consultan al iniciar sesión.

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/ficheros2.png)

3.RESEÑAS.txt

Este fichero contiene las reseñas que se muestran en pantalla al acceder a esta opción. Además, en él se guardan las nuevas reseñas introducidas por el usuario.

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/ficheros3.png)

4.NOVEDADES_DELA_SEMANA.txt

Este fichero se utiliza para imprimir en pantalla de manera aleatoria una actividad.

![](https://github.com/aigora/twQ103_1920-twq103-domingueros/blob/master/images/ficheros4.png)

***

## CONCLUSIÓN
Nuestra idea inicial para el trabajo era hacer una aplicación que recomendase actividades y eventos basándose en distintos filtros de zona, precio y edad. Además de distinta información sobre las actividades. Al final decidimos no incluir el filtro de edad y no pusimos la información de las actividades, pues ese fichero era mucho más complicado de manipular y no hubiésemos obtenido este resultado. Al haber prescindido esto, decidimos incluir un apartado de reseñas donde estas se pueden tanto leer como escribir, así como un apartado de novedades que muestra eventos distintos en cada momento.