Jarvis.sh is a dead simple configurable multi-lang jarvis-like bot

Meant for home automation running on slow computer (ex: Raspberry Pi)

It has few dependencies and uses online speech recognition & synthesis

<iframe width="560" height="315" src="https://www.youtube.com/embed/27E_BK1rUKI" frameborder="0" allowfullscreen></iframe>
			
Example of usage (spoken) and console output:
```bash
$> ./jarvis.sh
+----------------------------------------------+
| >_ JARVIS - http://alexylem.github.io/jarvis |
| by Alexandre Mély - alexandre.mely@gmail.com |
+----------------------------------------------+
JARVIS: Good morning Alex # parametric welcome phrase
JARVIS: Waiting to hear 'JARVIS' # always listening mode, magic word is JARVIS
Alex: @--@@--BlahBlah-- # ignored background noise and discussion
Alex: Hey Jarvis? # magic word has been heard
JARVIS: Yes? # parametric magic word response, entering conversation mode
Alex: Switch on the lights please # here is the order
JARVIS: Okay # order "*ON*LIGHT*" recognized, executing coresponding command: echo pl a1 on | nc localhost 1099
Alex: Thank you! # still in conversation mode (timeout is 10sec, or say "cancel", parametric too)
JARVIS: At your disposal # order "*THANK*" recognized, executing corresponding command: say "At your disposal"
Alex: # 10 secs elapsed with no order
JARVIS: Waiting to hear 'JARVIS' # end of conversation mode, magic word to be said again
```

> You can customize Jarvis a lot: his name, how he reacts and what he can do.

Etape suivante: [Pré-requis](prerequisites)