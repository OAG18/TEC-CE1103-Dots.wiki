Para el manejo de las líneas creadas, se desarrolló una lista que almacena las líneas que se han formado por los dos clientes. 
La finalidad de esta lista perteneciente al servidor se puede dividir en tres tares específicas:

1. Guardar las líneas que ya se han creado, para determinar si a la hora de que un jugador desea crear una línea nueva, la misma ya ha sido creada, para que se informe al usuario de su error.

2. Determinar incompatibilidades en la creación de líneas. Por ejemplo, si el jugador 1 dibuja una línea en diagonal, no tiene sentido que el jugador 2 dibuje otra línea en el diagonal contrario, ya que la "cruzaría", e imposibilitaría la formación de figuras en ese segmento.

3. Determinar cuando se completa una figura, ya que el algoritmo que se desarrolló sabe determinar cuando una serie de líneas implican la creación una figura. Por ejemplo, se sabe que 3 líneas específicas almacenadas en la lista conforman un triángulo, por lo que el jugador que introdujo la ultima línea en la lista fue el que completó la figura, por lo que le corresponden los puntos.