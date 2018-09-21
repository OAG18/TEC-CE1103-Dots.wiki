1. Algoritmo para la creación de interfaz gráfica:

a) Primero es importante comprender que en Java, la interfaz gráfica funciona como un marco o frame principal, sobre el cual se colocan capas o láminas, donde se puede agregar contenido gráfico.

b) El algoritmo desarrollado consiste en crear una lámina bajo la clase MatrizPuntos, y colocarla sobre la ventana principal creada bajo la clase Matriz.

c) En esta lámina, se implementó un ciclo for para dibujar los puntos con una distancia de 100 píxeles en el eje X y en el eje Y. Todo esto con la finalidad de que quedaran separados por la misma cantidad de espacio, y el algoritmo de creación de líneas fuera más sencillo de implementar, ya que las distancias eran iguales entre punto y punto.

2. Algoritmo de creación de líneas:

a) Primero, se le asignó un espacio de píxeles específico a cada punto dibujado en la interfaz gráfica. Por ejemplo, el punto que se encuentra en la esquina superior izquierda del todo (el cual se nombró como A0), abarca desde el píxel 100 hasta el píxel 120 en el eje de coordenadas X, y de igual manera en el eje de coordenadas Y.

b) A continuación, se verifica que el usuario pulsa con el mouse en este intervalo de coordenadas. Al hacerlo, por medio de condicionales de tipo if, se habilitan los 3 puntos adyacentes al punto previamente presionado. Por medio de otra iteración de condicionales de tipo if, se verifica que el segundo punto presionado por el usuario sea uno de los habilitados como adyacentes. En caso de cumplirse esta condición, y si la línea no se ha dibujado antes, se crea la línea.

c) Estas líneas se almacenan en una lista en el servidor, para luego verificar si se forman figuras geométricas o si las líneas son incompatibles.

3. Algoritmo de reconocimiento de figuras:

a) A la hora de que el usuario crea una línea, la información sobre la línea que el mismo quiere dibujar es enviado al servidor.

b) En el servidor se verifica que la línea no haya sido creada previamente o que no sea incompatible con otra que ya se ha creado. 

c) Si ninguna de estas condiciones se cumple, quiere decir que la creación de la línea es posible. De ser así, la línea se almacena en la lista.

d) Sin embargo, antes de almacenarla, se verifica por medio de recorrer toda la lista, que la línea que se quiere almacenar no completa una figura en base a las líneas que ya hay almacenadas en la lista. Por ejemplo, siguiendo la lógica del ejemplo anterior, la línea A0A1, puede completar un triángulo si anteriormente se han dibujado las líneas A0B0 y A1B0. Todo es verificado por medio de condicionales que evalúan todas las líneas cuando quieren ser almacenadas en la lista con las previamente almacenadas.

e) En caso de formarse una figura, las líneas que la conforman se agregan a una lista que indica que las mismas ya están "bloqueadas", por lo que no pueden ser utilizadas para formar una línea nueva. Además, se le suma al usuario que colocó la  última línea 10 puntos por la creación de triángulos, y 20 por la creación de cuadrados.

4. Algoritmo de conexión por sockets con uso de JSON:

a) La clase cliente importa una librería que le permite crear conexiones y enviar mensajes a otra computadora por medio de su IP y la utilización de un puerto que no esté siendo utilizado. Este utiliza código JSON mediante clases creadas para la serialización y deserialización de código en este formato.

b) El servidor abre el puerto especificado en el cliente, y mediante éste, recibe el código previamente serializado a formato JSON. Por medio de clases que se encargan de la deserialización de JSON, es interpretado y evaluado para la realización de las distintas tareas (como comparar líneas incompatibles o verificar la formación de figuras).

c) Una vez que se realizan todas las operaciones lógicas, la información se hace "pull" al cliente, para que este la muestre como datos gráficos para el usuario. Por ejemplo, una vez que se verifica que la línea puede ser creada, el servidor manda la información para que esta sea dibujada en las pantallas de los jugadores.