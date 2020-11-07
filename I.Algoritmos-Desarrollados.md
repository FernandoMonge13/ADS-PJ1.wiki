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



### Cartas de Esbirros 

Para las cartas de esbirros, el algoritmo es muy sencillo. En la lógica por parte del jugador que invocó la carta, el método _playMyTurn_ indentificará que la carta invocada es de tipo Esbirro, por lo que solo reducirá el mana del jugador, si el efecto de la carta Poder Supremo no se encuentra activa.

Para el oponente, la carta recibida será identificada por el método _opponentPlay_ y se reducirá la vida del oponente según la cifra indicada en el atributo _damage_ de la carta como se observa en el método mostrado anteriormente. Parte del código mostrado será explicado más a detalle en las cartas de secretos.


### Cartas Hechizos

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

