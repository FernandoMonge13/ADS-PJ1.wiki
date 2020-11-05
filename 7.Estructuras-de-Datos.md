## Descripción
En relación con las estructuras de datos utilizadas se implementaron las siguientes:
***
### Lista Circular Doblemente Enlazada
En este tipo de listas cada nodo cuenta con dos enlaces, esto similar a los implementados por las listas dobles, con la salvedad de que el enlace previo al primer nodo no apunta a un valor nulo, sino que por el contrario este enlace apunta a el ultimo nodo, y por consecuente el enlace siguiente al ultimo nodo no apunta a nulo, sino que por el contrario este apunta al primer nodo, en nuestro caso una lista de este tipo fue implementada para el manejo de las distintas cartas que se pueden alojar en la mano de ambos jugadores.
El método que será mostrado a continuación es el encargado de generar un nuevo nodo al final del la lista, a su vez si no se encuentra ningún nodo creado, el mismo establece el primer nodo de la lista: 

`Public void insert(String data){

        NodeCircular newNode  =  new NodeCircular(data);

        if(verification()){
            first = newNode;
            last = newNode;

            first.nextNode = last;
            last.nextNode = first;
            first.prevNode = last;
            last.prevNode = first;

            size ++;

        }else{
            NodeCircular aux = last;
            aux.nextNode = newNode;
            newNode.prevNode = aux;

            last = newNode;

            size ++;
        }
    }`
El método que será mostrado a continuación es el encargado de modificar un determinado, donde lo que se modificara será su contenido:

` Public void modify (int pos, String data){

        if (verification()){
            System.out.println("Circular list empty");
        }else{
            if(pos == 0){
                first.data = data;
            }else{
                if (pos > 0 && pos < size){
                    NodeCircular aux = first;
                    for (int i = 0; i < size-1; i++){
                        if(i == pos -1){
                            NodeCircular mod = aux.nextNode;
                            mod.data = data;

                            aux.nextNode = mod;

                        }else{
                            aux = aux.nextNode;
                        }
                    }
                }else{
                    System.out.println("Poa out of range");
                }

            }
        }

    }`

***
### Lista doblemente enlazada
En este tipo de lista cada nodo cuanta con dos enlaces, donde uno de estos apunta al nodo anterior y el otro al nodo siguiente, en este caso a diferencia de la lista circula doblemente enlazada, el valor previo del primero nodo apunta a nulo, y en el caso del ultimo nodo de esta lista en su posición siguiente siempre apuntara a nulo. En este caso esta lista fue implementada para el procedo de creación del historial de la partida, donde esta lista puede contar con una cantidad indeterminada de nodos.
El método que será mostrado a continuación es el encargado de generar un nuevo nodo al final del la lista, a su vez si no se encuentra ningún nodo creado, el mismo establece el primer nodo de la lista:

`Public void insert(String data){

        if(!verification()){
            last = new NodeDouble(data, null, last);
            last.prev.next = last;

        }else{
            first = last = new NodeDouble(data);

        }
    }`

***

### Stack
Una pila o mejor conocida como Stack es una lista donde el método de acceso a sus datos es de la manera LOFI, o en otras palabras significa el ultimo en entrar, el primero en salir. En este caso la pila fue implementada en el Deck de cartas con el que cada jugador cuenta, donde la ultima carta aleatoria generada para esta lista sera la primera que cada jugador podrá seleccionar.
El método que se muestra a continuación es el encargado de insertar un nuevo nodo a la pila sin importar si esta se encuentra vacía o no:

`Public void insertNode(int node){
     
        NodeStack newNode = new NodeStack(node);
        newNode.next = last;
        last = newNode;
        size++;
    }`

El método que se muestra a continuación es el encargado de la eliminación y retorno del nodo saliente, o entras palabras el retorno y eliminación del ultimo nodo añadido:

`Public int delete(){

        int aux  = last.num;
        last = last.next;
        size --;
        return aux;
    }`

***














