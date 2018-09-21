1. Algoritmo de creación de líneas:

a) Primero, se le asignó un espacio de píxeles específico a cada punto dibujado en la interfaz gráfica. Por ejemplo, el punto que se encuentra en la esquina superior izquierda del todo (el cual se nombró como A0), abarca desde el píxel 100 hasta el píxel 120 en el eje de coordenadas X, y de igual manera en el eje de coordenadas Y.

b) A continuación, se verifica que el usuario pulsa con el mouse en este intervalo de coordenadas. Al hacerlo, por medio de condicionales de tipo if, se habilitan los 3 puntos adyacentes al punto previamente presionado. Por medio de otra iteración de condicionales de tipo if, se verifica que el segundo punto presionado por el usuario sea uno de los habilitados como adyacentes. En caso de cumplirse esta condición, y si la línea no se ha dibujado antes, se crea la línea.

c) Estas líneas se almacenan en una lista en el servidor, para luego verificar si se forman figuras geométricas o si las líneas son incompatibles.

2. Algoritmo de reconocimiento de figuras:

a) A la hora de que el usuario crea una línea, la información sobre la línea que el mismo quiere dibujar es enviado al servidor.

b) En el servidor se verifica que la línea no haya sido creada previamente o que no sea incompatible con otra que ya se ha creado.

c) Si ninguna de estas condiciones se cumple, quiere decir que la creación de la