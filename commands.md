Jarvis vous permet de créer **vos propres commandes**.

Pour ce faire, sélectionner `Commands` dans le menu principal pour ouvrir le fichier des commandes.
Voici à quoi il ressemble:
```bash
*JARVIS*==bypass=true; say "Oui?" # commande système pour détecter le mot clé et passer en mode conversation
ANNULE*|TERMINE*==bypass=false; say "Ok"
*MERCI*==say "De rien"
*AIDE*==cat jarvis-commands
*BONJOUR*|*SALUT*==say "Bonjour $username" # utiliser | pour avec plusieurs alternatives
*AU REVOIR*|*BYE*==say "Au revoir $username"; exit # pour quitter Jarvis
*REPETE (*) ET (*)==say "(1) (2)" # utiliser (*) pour capturer du texte et le réutiliser avec (1)
*QUELLE HEURE*==say "il est `date +%H:%M`"
*QUEL JOUR*==say "nous sommes le `date +"%A %d %h %Y"`"
*SENS*VIE*==say "42"
*METEO*==say "je regarde" && say "`wget -q -O- \"www.accuweather.com/fr/fr/grasse/136438/weather-forecast/136438\" | awk -F\\' '/acm_RecentLocationsCarousel\.push/{print \$14\" avec une température de \"\$10\" degrés\" }'| head -1`" # pour Grasse, adapter au besoin
*TURN ON*KITCHEN*==echo "pl a1 on" | nc localhost 1099 && say "Done" # example avec mochad
*==say "Je ne comprends pas: $order" # commande système lorsqu'aucune commande n'est reconnue
...
```
> Initiez-vous à la domotique avec X10 & mochad sur Raspberry Pi [ici](http://www.domotiquefacile.fr/tous-les-tutoriaux/installation-x10-sur-un-raspberry-pi)

Avant le `==` se trouve une expression de l'ordre à reconnaitre:
- Utiliser `*` pour représenter n'importe quel mot
- Utiliser `|` pour créer des alternatives
- Utiliser `(*)` pour capturer du texte et le réutiliser avec `(1)` dans la partie commande
  - Vous pouvez capturer plusieurs groupes et y faire référence avec `(1)`, `(2)`, `(3)`...

Après le `==` se trouve la commande `shell` à exécuter, vous pouvez aussi utiliser les variables et fonctions suivantes:
- `say` "Je vais dire ceci à voix haute"
- `$trigger`: le nom de `JARVIS` tel que défini dans Settings > General > Magic Word
- `$username`: votre nom tel que défini dans Settings > General > Username
- `$order`: l'ordre qui a été reconnu (ex: pour l'envoyer à un moteur de commandes externe)

### Donner plusieurs ordres en une fois

Vous pouvez aussi donner plusieurs ordres en une fois comme par exemple éteindre la lumière et demander l'heure.  
Il suffit de configurer votre séparateur de commandes dans:  
Settings > General > Multi-command separator  
Par défaut il est vide (désactivé), renseignez le par exemple avec `puis` ou `ensuite`.  
Vous pourrez alors:
```
Alex: allume la lumière puis quelle heure est-il
Jarvis: C'est fait
Jarvis: Il est 21:54
```
Voir aussi: [Évènements déclencheurs](events)