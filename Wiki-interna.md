#Template-tp-grupal

##Correr Servidor

Para correr el servidor realice los siguientes pasos:

1.  Hay que posicionarse en el repositorio, e ir a la siguiente ubicación: builds/classes/main
2.  Ejecutar el comando `java ar.fiuba.tdd.tp.server.Server`
3.  Para cargar los juegos ejecute el siguiente comando: `load game [juego]`
4.  Entre los juegos posibles se ecuentran: pickstick, towerofhanoi, opendoor, opendoor2, cursedobject, wolfsheepcol, trasurehunt


Tdd game es una clase que representa un juego, no hay mucho diseño metido ni complejidad del juego.

SERVER: hay que llamar desde la carpeta de  builds/classes/main correr: java ar.fiuba.tdd.tp.Server 4444 por ejemplo. Crea un servidor que escucha en ese puerto. Tiene adentro el Tdd Game que lo empieza a usar cuando alguien se conecta (Cliente). (Obviamente habría que nosotros hacer el motor de juegos etc etc). No va a funcionar hasta que no este el Cliente desarrollado. (en realidad se va a quedar la consola esperando que el cliente se conecte al puerto del servidor ).

CLIENTE: se llama de la misma manera,desde otra consola, por ahora con 2 parametros (cambiar de acuerdo a los requerimientos del tp): localhost portnumber. Ej: java ar.fiuba.tdd.tp.CLient localhost 4444

pd: primero ejecutar el server dps el cliente

