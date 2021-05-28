

![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/logo.png?raw=true)



#                                                        ¡¡Bienvenidos!!

##                                       Esta es la wiki de nuestro Buscador de Hoteles.

El objetivo de nuestro trabajo es crear un programa que permite al usuario registrarse y reservar una habitación en cualquiera de nuestros hoteles
dependiendo de el día de llegada, el precio, el país y la ciudad, así como el número de días de la estancia.

Además de hacer reservas, este programa también permite al usuario registrarse para consultar reservas previas, cancelarlas, e incluso leer y escribir cometarios de otros usuarios para consultar y compartir opiniones.

## Funciones del programa

* Registrar un nuevo usuario.

* Iniciar sesión.

Una vez hecho lo anterior, el usuario accede a un segundo menú que le permite:

* Hacer reserva.

* Buscar hoteles.

* Escribir o leer comentarios.

* Borrar reserva.

* Consultar reserva.

## Diagrama de flujo

![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/images/diagramadeflujo.png)

## Modo de uso

1. Al empezar, el programa mostrará una pancarta con el mensaje: Bienvenido al buscador de hoteles. A continuación aparecerá el primer menú, que ofrece las posibilidades de registrarse, iniciar sesión o salir del programa.
 
![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/images/menuPrincipal.png)

2. Si seleccionamos 'Registrarse', el programa nos pedirá un nombre de usuario, que contrastará con los ya existentes en el fichero Registro.txt, y si ese nombre ya existe nos pondrá un mensaje y nos pedirá volver a introducir un nombre. Esta acción se repetirá hasta que el usuario escriba un nombre que no haya sido escogido por otro usuario anteriormente. Una vez se escribe un nombre de usuario válido, el programa confirma que el nombre se ha registrado y pide una clave. Una vez insertada esta, el programa te da la bienvenida y te redirige al segundo menú.

![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/images/registro.png)

3. Si seleccionamos 'Iniciar sesión', el programa nos pedirá un nombre de usuario, que, como en el caso anterior, contrastará con los ya existentes en el fichero Registro.txt, y si ese nombre no existe nos pondrá un mensaje y nos pedirá volver a introducir un nombre. Al igual que antes, el programa seguirá pidiendo un nombre hasta que el usuario escriba uno que se encuentre registrado en ese fichero. Una vez ocurre eso, el programa pide una contraseña, que contrastará con la que corresponde al nombre en el fichero, y si coincide el programa te da la bienvenida al programa y te lleva al menú secundario, en caso contrario se volverá a pedir la contraseña hasta que sea correcta.

![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/images/inicio%20de%20sesi%C3%B3n.png)

4. La opción 'salir del programa', que se repetirá numerosas veces a lo largo del programa, permite al usuario salir del programa y que se guarden los datos de la memoria en el fichero correspondiente.

5. El segundo menú ofrece las opciones de hacer reserva, buscar hoteles, borrar reserva, consultar reserva, acceder a la sección de comentarios o salir del programa.

6. Al pulsar la tecla 'a' en el segundo menú, accedemos a la sección de comentarios, donde, de forma anónima, el usuario puede leer las reseñas de otras personas (pulsando 1), o incluso escribir una para que otros la puedan leer (pulsando 2). Una vez escrito el mensaje, este pasa de la memoria al fichero Comentarios.txt, de forma que cuando se vuelva a abrir el programa, ese comentario pueda ser leído.

![](https://github.com/aigora/twIQ_2021-buscadordehoteles/blob/master/images/secciondecomentarios.png)

7. Como se puede ver en la imagen anterior, el menú secundario vuelve a aparecer al completar una acción, y seguirá haciéndolo hasta que se pulse la tecla 's' para salir del programa. Esto sucede con todas las opciones del menú secundario.
