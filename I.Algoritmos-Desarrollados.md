### Descripción

A continuación se detalla la implementación de algunos de los algoritmos implementados para resolver algunos de los problemas enfrentados en el presente proyecto.

***

### Cartas de Esbirros 

Antes que nada, cabe aclarar que las jugadas realizadas tanto por el jugador como el oponente, siempre pasan por determinados métodos de la clase _Player_, donde se maneja la lógica de cada carta.
Para las cartas de esbirros, el algoritmo es muy sencillo. En la lógica por parte del jugador que invocó la carta, el método _playMyTurn_ indentificará que la carta invocada es de tipo Esbirro, por lo que solo reducirá el mana del jugador.

Para el oponente, la carta recibida será identificada por el método _opponentPlay_ y se reducirá la vida del oponente según la cifra indicada en el atributo _damage_ de la carta como se observa en el fragmento de código a continuación. Parte del código mostrado será explicado más a detalle en las cartas de secretos.

`
public class Player {

public static boolean opponentPlay(Card card){

        String cardType = card.type;

        if (cardType.equals("Minion")){

            card = counterSecret(card);
            life -= card.damage;
            if(secret.equals("Death")){
                playSound("36");
            }
            return false;
        }
}`

### Cartas Hechizos

Para la mayoría de estas cartas se emplean 2 métodos de la clase _Player_, para llevar a cabo su respectivo efecto.
En el caso del jugador que invoca la carta, esta primero será identificada por el método _playMyTurn_, donde se cobrará el mana determinado y pasará a otro método. 

`
public class Player {

 public static void playMyTurn(Card card){
tring cardType = card.type;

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
        }}`
