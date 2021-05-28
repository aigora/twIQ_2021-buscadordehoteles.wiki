

![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/logo.png?raw=true)



#                                                        ¡¡Bienvenidos!!

##                                       Esta es la wiki de nuestro Buscador de Hoteles.

El objetivo de nuestro trabajo es crear un programa que permite al usuario registrarse y reservar una habitación en cualquiera de nuestros hoteles
dependiendo de el día de llegada, el precio, el país y la ciudad, así como el número de días de su estancia.

Además de hacer reservas, este programa también permite al usuario registrarse para consultar reservas previas, buscar los hoteles que ofrece la aplicación, e incluso leer y escribir cometarios de otros usuarios para consultar y compartir opiniones.

## Funciones del programa

* Registrar un nuevo usuario.

* Iniciar sesión.

Una vez hecho lo anterior, el usuario accede a un segundo menú que le permite:

* Hacer reserva.

* Buscar hoteles.

* Escribir o leer comentarios.

* Consultar reserva.

## Diagrama de flujo

![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/images/diagramadeflujo.png)

## Modo de uso

1. Al empezar, el programa mostrará una pancarta con el mensaje: Bienvenido al buscador de hoteles. A continuación aparecerá el primer menú, que ofrece las posibilidades de registrarse, iniciar sesión o salir del programa.
 
![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/images/menuPrincipal.png)

2. Si seleccionamos 'Registrarse', el programa nos pedirá un nombre de usuario, que contrastará con los ya existentes en el fichero Registro.txt, y si ese nombre ya existe nos pondrá un mensaje y nos pedirá volver a introducir un nombre. Esta acción se repetirá hasta que el usuario escriba un nombre que no haya sido escogido por otro usuario anteriormente. Una vez se escribe un nombre de usuario válido, el programa confirma que el nombre se ha registrado y pide una clave. Una vez insertada esta, el programa te da la bienvenida y te redirige al segundo menú.

![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/images/Registro.png)

3. Si seleccionamos 'Iniciar sesión', el programa nos pedirá un nombre de usuario, que, como en el caso anterior, contrastará con los ya existentes en el fichero Registro.txt, y si ese nombre no existe nos pondrá un mensaje y nos pedirá volver a introducir un nombre. Al igual que antes, el programa seguirá pidiendo un nombre hasta que el usuario escriba uno que se encuentre registrado en ese fichero. Una vez ocurre eso, el programa pide una contraseña, que contrastará con la que corresponde al nombre en el fichero, y si coincide el programa te da la bienvenida al programa y te lleva al menú secundario, en caso contrario se volverá a pedir la contraseña hasta que sea correcta.

![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/images/inicioDeSesion.png)

4. La opción 'salir del programa', que se repetirá numerosas veces a lo largo del programa, permite al usuario salir del programa y que se guarden los datos de la memoria en el fichero correspondiente.

![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/images/salir-menu1.png)

5. El segundo menú ofrece las opciones de hacer reserva, buscar hoteles, borrar reserva, consultar reserva, acceder a la sección de comentarios o salir del programa.

6. Al pulsar la tecla 'a' en el segundo menú, accedemos a la sección de comentarios, donde, de forma anónima, el usuario puede leer las reseñas de otras personas (pulsando 1), o incluso escribir una para que otros la puedan leer (pulsando 2). Una vez escrito el mensaje, este pasa de la memoria al fichero Comentarios.txt, de forma que cuando se vuelva a abrir el programa, ese comentario pueda ser leído.

![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/images/SeccionDeComentarios.png)

7. Como se puede ver en la imagen anterior, el menú secundario vuelve a aparecer al completar una acción, y seguirá haciéndolo hasta que se pulse la tecla 's' para salir del programa. Esto sucede con todas las opciones del menú secundario.

8. Si seleccionamos la letra r, accedemos a 'hacer una reserva', donde, el programa te pedirá un nombre (que no haya sido usado todavía) para hacer la reserva. Tras insertar un nombre correcto se le pedirá al usuario que inserte la fecha de llegada y de salida de su viaje. Cuando finalmente, el usuario pulse la tecla 's', la memoria de la reserva se guardará en el fichero Reserva.txt. De esta manera, cuando vuelva a iniciar el sistema podrá consultar la reserva hecha.

![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/images/HacerUnaReserva.png)

9. En la opción 'Consultar reserva', a la que se accede pulsando 'c', el programa pide al usuario el nombre con el que hizo la reserva, si no se encuentra el nombre, este te lo pedirá de nuevo. Cuando ya se introduce un nombre correcto el programa imprime la reserva hecha.

![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/images/ConsultarReserva.png)

10. La opción buscar hoteles, tecla 'h', permite al usuario navegar por el catálogo de hoteles que ofrece la aplicación. Primero se les presenta un menú de países, una vez seleccionado uno, aparecerá un menú de las ciudades del país seleccionado. Una vez elegida una ciudad, el programa imprime por pantalla una lista de hoteles con sus precios y números de referencia. A continuación se mostrará algunos ejemplos de ciudades de cada país.

![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/images/Espannya-madrid.png)

![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/images/Francia-paris.png)

![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/images/Italia-Roma.png)

![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/images/Inglaterra-londres.png)

![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/images/Alemania-Berlin.png)

![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/images/Portugal-lisboa.png)

11. Finalmente, ,la opción 'salir del programa', a la que se accede con la tecla 's', como se ha dicho antes, esta opción está siempre disponible para el usuario durante todo el programa. Una vez pulsamos la tecla, el programa nos imprime por pantalla el mensaje 'Gracias por utilizar este programa' y procede a guardar todos los datos de la memoria en el fichero .txt correspondiente.

![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/images/Salir-menu2.png)