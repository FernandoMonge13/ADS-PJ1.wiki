### Descripción

A continuación se detalla la implementación de algunos de los algoritmos implementados para resolver algunos de los problemas enfrentados en el presente proyecto.

***

### Cartas de Esbirros 

Antes que nada, cabe aclarar que las jugadas realizadas tanto por el jugador como el oponente, siempre pasan por determinados métodos de la clase _Player_, donde se maneja la lógica de cada carta.
Para las cartas de esbirros, el algoritmo es muy sencillo. En la lógica por parte del jugador que invocó la carta, el método _playMyTurn_ indentificará que la carta invocada es de tipo Esbirro, por lo que solo reducirá el mana del jugador.

En el caso 