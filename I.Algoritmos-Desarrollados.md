### Descripción

A continuación se detalla la implementación de algunos de los algoritmos implementados para resolver algunos de los problemas enfrentados en el presente proyecto.

***

### Introdución 

Antes que nada, cabe aclarar que las jugadas realizadas tanto por el jugador como el oponente, siempre pasan por determinados métodos de la clase _Player_, donde se maneja la lógica de cada carta. Además, cada turno se ejecutan los siguientes 2 métodos para el jugador y el oponente respectivamente, para primero determinar el tipo de carta invocado y llevar a cabo un protocolo en específico.

`public static void playMyTurn(Card card){

        String cardType = card.type;

        if (!maxPower) {
            mana -= card.manaCost;
            regulateMana();
        }

        if(cardType.equals("Minion")) {

            if (secret.equals("Devastation")) {
                playSound("33");
                secret = "";
            }
            else if (secret.equals("Claw Grinding")){
                mana += 100;
                secret = "";
            }

        }
        else if (cardType.equals("Spell")){

            if (secret.equals("Discover Magic")){
                playSound("37");
            }
            playSpell(card);
        }
        else if(cardType.equals("skip turn")){

            if (secret.equals("Magic Circle")){
                playSound("35");
            }
        }

        else if (cardType.equals("Secret")){

            secret = card.cardName;
        }
    }`
***

`public static boolean opponentPlay(Card card){

        String cardType = card.type;

        if (cardType.equals("Minion")){

            card = counterSecret(card);
            life -= card.damage;
            if(secret.equals("Death")){
                playSound("36");
            }
            return false;
        }

        else if (cardType.equals("Spell")){
            if (secret.equals("Golem of Mana")){
                mana += card.manaCost;
                regulateMana();
                secret = "";
            }
            return opponentSpell(card);
        }

        else if(cardType.equals("skip turn")){

            if (secret.equals("Storm")){
                playSound("34");
            }
            return false;
        }

        else if(cardType.equals("Secret")){
            if (secret.equals("Storm")){
                playSound("34");
            }
        }

        return false;


    }`

***

### Cartas de Esbirros 

Para las cartas de esbirros, el algoritmo es muy sencillo. En la lógica por parte del jugador que invocó la carta, el método _playMyTurn_ indentificará que la carta invocada es de tipo Esbirro, por lo que solo reducirá el mana del jugador, si el efecto de la carta Poder Supremo no se encuentra activa.

Para el oponente, la carta recibida será identificada por el método _opponentPlay_ y se reducirá la vida del oponente según la cifra indicada en el atributo _damage_ de la carta como se observa en el método mostrado anteriormente. Parte del código mostrado será explicado más a detalle en las cartas de secretos.

***

### Cartas de Hechizos

En el caso del jugador que invoca la carta, esta primero será identificada por el método _playMyTurn_ mostrado anteriormente, donde se cobrará el mana correspondiente y se pasará al método _playSpell_ donde se llevan a cabo ciertos eventos determinados si estos afectan al jugador que invoca la carta, si la carta no afecta al invocador, no ocurrirá nada en este método. A continuación se muestra el método mecionado.

`private static void playSpell(Card card){

        String cardName = card.cardName;
        if (cardName.equals("Freeze")){

            ;
        }

        else if (cardName.equals("Health")){

            life += card.healing;
            enhanceSecret(card);
            regulateLife();
        }

        else if (cardName.equals("Max Power")){

            maxPower = true;
            counterMP = 0;
        }

        else if (cardName.equals("Steal")){

            ;
        }

        else if (cardName.equals("Max Health")){

            life += life * 0.50;
            card.healing = (int) (life * 0.50);
            enhanceSecret(card);
            regulateLife();
        }
        else if (cardName.equals("Increased Damage")){
            if (secret.equals("Devastation")){
                playSound("33");
                secret = "";
            }
        }
    }`

En el caso del oponente, primero se ejecuta el método _oppponentPlay_ ya mostrado para determinar la categoría de la carta y luego pasa al método _opponentSpell_ donde de forma muy similar al método anterior se lleva a cabo un evento según la carta.

***

### Cartas de Secretos

Para estas cartas se determinó una atributo String en la clase Player, este contiene el nombre de carta de tipo secreto que está esperando a que suceda un evento determinado. En el caso de que ninguna carta de tipo Secreto esté activada, el atributo contendrá un String vacío (""). 
Para la activación del efecto de estas cartas, se tiene diferentes condiciones justo antes de que se ejecute un código donde ocurra un efecto que pueda activar una carta de tipo secreto. A continuación se muestra un ejemplo de estas condiciones, donde justo antes de invocar una carta de tipo Hechizo se verifica si la carta de tipo Secreto _Discover Magic_, está activa, en cuyo caso se llevará a cabo un determinado evento antes de invocar el hechizo.

` public static void playMyTurn(Card card){

        String cardType = card.type;

        if (!maxPower) {
            mana -= card.manaCost;
            regulateMana();
        }

        if (cardType.equals("Spell")){

            if (secret.equals("Discover Magic")){
                playSound("37");
            }
            playSpell(card);`