# Questions fréquentes

* Fonctionne-t-il sur Raspberry Pi 3?
> [Oui](prerequisites)

* Quel micro ou enceintes dois-je utilise?
> [Voir ici](prerequisites)

* Google Chromium Speech API now closed?
> Jarvis still works with existing Chromium Speech API keys if you have already one  
> Google Cloud Speech API is in preview phase, once live will be used by Jarvis

* Est-il possible de faire une request `http GET` avec Jarvis?
> Oui `*DO*THAT*==wget -qO /dev/null "http://you_http_request" && say "Done"`

* Que veulent dire les caractères `-` `?` `.` et `#` qui s'affichent quand je parle?
> `-` le son détecté était trop court (si en attente d'entendre "JARVIS")  
`#` le son détecté est trop long pour un mot clé ou une commande  
`.` pas de son entendu lors de l'écoute d'une commande (timeout)  
`?` le son enregistré n'a pas pu être transcrit en texte valide (clé Google manquante?)

* `rec FAIL formats: can't open input hw:1,0: snd_pcm_hw_params error: Input/output error`
> https://github.com/alexylem/jarvis/issues/12

* `FATAL_ERROR: "continuous.c", line 153: Failed to calibrate voice activity detection`
> You might be using the wrong `pocketsphinx` version installed with `apt-get`. You must compile the latest version:  
> `sudo apt-get remove pocketshpinx; jarvis.sh -i` and accept to install `pocketsphinx`