### Descripción
A continuación, podrá encontrar una recopilación de los retos enfrentados durante la elaboración de este proyecto y algunas recomendaciones que se considera podrían ayudar a abordar mejor o implementar mejores soluciones a dichos retos.

***

### Protocolo para ejecutar la acción determinada para cada carta

Mientras que el diseño e implementación del protocolo de ejecución general para cartas de categoría _Minions_ fue bastante rápido y sencillo, para el caso de las cartas de categoría _Spells_ fue un poco más complicado, aun así se logró implementar una solución relativamente simple. Pero en el caso de las cartas de categoría _Secrets_, pese a que se lograron implementar todas la cartas de manera funcional, el código del protocolo elaborado se observa muy poco armónico en comparación al de los otros tipos de cartas. La solución implementada consistió en utilizar condiciones justo antes de la ejecución de cada evento de activación para las cartas _Secrets_, pero se considera que se podría captar cada evento desde mucho antes y de una forma más general para todas las cartas de esta categoría. Es por esta razón que se recomendaría realizar el protocolo para cartas de tipo _Secrets_, antes del resto de las cartas para tener una división de protocolos más marcada.

***

### Activación de Botones 

Uno de los principales retos de la parte de la selección de cartas fue el proceso de adicción de una nueva carta a la mano, ya que esto involucraba primeramente la adición de la carta a la lista circular doblemente enlazada, el detalle radica en cual posición tanto de la lista como en que botón la carta se debía insertar, esto debido a para mantener un orden a la hora de insertar una nueva carta, esta sera insertada en el primer espacio disponible, este se puede encontrar rodeado a ambos lados de logares ocupados. El problema o el reto anterior-mente descrito se logro solucionar mediante la implementación de una lista de tipo booleano, la cual es la que nos ira indicando en lugar o posición se debería insertar la siguiente carta proveniente del deck, esta es una solución simple, mas su implementación es un poco abstracta, ya que hay que tener claro y ordenado cada uno de los valores que en esta lista radican.

***








