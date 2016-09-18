# Bienvenue!

> 👍 [Le store](store) de plugins est ouvert!

**Jarvis** est un assistant vocal ultra-léger et multilingue.

> Une question? un problème? [cliquez ici](support)

Imaginé pour la domotique, il peut tourner sur des [systèmes peu gourmands](prerequisites) en énergie (ex: Raspberry Pi)

Très facile à utiliser, il vous laisse le choix du moteur de [reconnaissance](stt) et de [synthèse vocale](tts) et les installe pour vous.

**Vidéo de démonstration** (cliquer pour ouvrir):

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/27E_BK1rUKI/0.jpg)](https://www.youtube.com/watch?v=27E_BK1rUKI)

Lancer Jarvis
			
```bash
$> ./jarvis.sh
```

![capture d ecran 2016-06-26 a 20 49 39](https://cloud.githubusercontent.com/assets/11017174/16364096/9108a5e0-3bdf-11e6-93e3-8a9bc20b2484.png)

Voici un exemple commenté de ce qui s'affiche avec une utilisation normale:  
(Ce qui est dicté par vous et prononcé par Jarvis sont retranscris dans la console)

```bash
JARVIS: Bonjour Alex # phrase de bienvenue (configurable)
JARVIS: Waiting to hear 'JARVIS' # écoute permanente, le mot magique est JARVIS (configurable)
Alex: @--@@--BlahBlah-- # bruits de fond et discussions ignorés
Alex: Hé Jarvis? # le mot magique a été entendu
JARVIS: Oui? # réponse configurable, on entre en mode conversation
Alex: Allume la lumière s il te plait # voici un ordre
# Ordre "*ALLUME*LUMIERE*" reconnu, execute la commande correspondante: echo pl a1 on | nc localhost 1099; say "Ok"
JARVIS: Ok
# toujours en mode conversation (timeout de 10sec, ou dire "Annuler", aussi configurable)
Alex: Merci! # voici un ordre
# Ordre "*MERCI*" reconnu, execute la commande correspondante: say "Avec plaisir"
JARVIS: Avec plaisir 
Alex: # 10 secs s'écoulent sans nouvel ordre
# fin du mode conversation (timeout)
JARVIS: Waiting to hear 'JARVIS' # le mot magique doit être à nouveau entendu
```

>Vous pouvez désormais définir des commandes rapides reconnaissables hors ligne et sans avoir à prononcer le mot clé "Jarvis" (ou autre). [En savoir plus](https://github.com/alexylem/jarvis/wiki/snowboy#commandes-rapides).

Jarvis est **extrêmement personnalisable**: son nom, [ce qu'il comprend et exécute](commands) mais aussi [ce sur quoi il vous notifie spontanément](events), ex:

```bash
07:00 - "Il est l'heure de se réveiller"
07:05 - "Alex, vous avez 2 emails non lus"
07:30 - "Prévisions météo pour aujourd'hui: ensoleillé avec une température de 25 degrés"
08:00 - "Il est 8 heures"
09:00 - "Démarrage de la pompe de la piscine"
```

> Alors, prêt à essayer Jarvis? c'est parti! 😄 

Première étape: [Pré-requis](prerequisites)

💬  Ajouter un commentaire, poser une question: le **fil de discussion** est maintenant ici:
http://alexylem.github.io/jarvis/disqus.html