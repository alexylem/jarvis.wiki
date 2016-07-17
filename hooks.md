Un `hook` permet à l'utilisateur de définir une commande shell qui sera exécutée à un moment précis du programme.  
Ils sont accessibles via le menu Settings.

![image](https://cloud.githubusercontent.com/assets/11017174/16900594/b1de121a-4c28-11e6-8018-8a214fa55a20.png)

Voici quels sont les `hooks` qui seront disponible avec cette première version:

![image](https://cloud.githubusercontent.com/assets/11017174/16900596/bd2f5714-4c28-11e6-8e26-8e0ae4e95bf1.png)

* **Program startup** sera exécuté au lancement de jarvis
  * Valeur par défaut: `say "Hello $username"`
* **Program exit** sera exécuté lorsque Jarvis est quitté ou si une erreur est rencontrée
  * Valeur par défaut: *(vide)*
  * ⚠️  Pour quitter jarvis depuis une commande en déclenchant ce hook, remplacer `exit` par `program_exit`, ex:
  * `*AU REVOIR*|*BYE*==say "Au revoir $username"; program_exit`
  * Le code de retour est passé en paramètre, vous pouvez donc l'utiliser pour savoir si une erreur est survenue:
  * `(( $1 )) && say "J'ai rencontré une erreur, relancez-moi!"`
* **Entering command mode** sera exécuté lorsque le mot magique sera entendu et que Jarvis entrera en mode écoute d'une commande
  * Valeur par défaut: `say "Yes?"`
* **Exiting command mode** sera exécuté à la fin d'une conversation lorsque Jarvis attendra à nouveau que le mot magique soit prononcé
  * Valeur par défaut: *(vide)*
* **Command failed** sera exécuté si une commande utilisateur échoue
  * Valeur par défaut: `say "This command has returned an error"`
* **Unknown order** sera exécuté si un ordre n'est pas reconnu
  * Valeur par défaut: `say "I do not understand: $order"`

### Utilisation

Vous pouvez par exemple utiliser une diode pour indiquer l'état de Jarvis:
* Diode éteinte: Jarvis n'est pas lancé (ou a planté)
* Diode clignotante: Jarvis attend que le mot clé soit prononcé
* Diode allumée: Jarvis est en écoute d'une commande

Disons que vous avez un script `my_led.sh` qui vous permet de contrôler une diode en lui passant `off` `on` ou `blink` en paramètre.

Il suffirait de configurer les `hooks` suivants:
* program startup: `say "Hello $username"; my_led.sh blink`
* entering command mode: `say "Yes?"; my_led.sh on`
* exiting command mode: `say "Yes?"; my_led.sh blink`
* program exit: `my_led.sh off`