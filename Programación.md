Idea para el manejo de números grandes: string + double. Una vez llegue a X número el double cambiará a string +1 + double. Probablemente sería mejor que fuera un enum, si algo así existe en JS, pero viene dando igual, sería trivial el paso del string a otro a través de un entero o algo corto como un byte.
Ya implementado. Básicamente funciona descrito como arriba, pero mediante un case y un objeto para asignarle a cada string un valor (emulando un enum)  JS podría hacerlo a lo bruto, porque parece soportar números hiper grandes pero pierde precisión a partir de 15 caracteres . 


 
Dibujo en el canvas. Necesitamos colocar la imagen en el canvas para poder hacer el fondo tileable por atrás y las pequeñas animaciones del número de puntos que ganas por click saliendo de la ardilla.



Menús desplegables, jquery puede ser útil en esto, pero al comienzo me da que los pondremos sin más. (Los upgrades y cualquier cosa que debería estar en un menú)

Hay que actualizar un poco el código para que se adapte a la idea de usar dos recursos extra aparte del UP. Eso sería profesores y alumnos, y de momento van vinculados a las unidades disponibles de Alumnos de primero, Profesores suplentes y profesores plasta.


Implementar el resto de las casitas y comenzar a meter los upgrades.

-El flujo del juego básico está conseguido a 29/11/2015
