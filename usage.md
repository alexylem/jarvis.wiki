# Utilisation

Pour exécuter Jarvis:
```
$> ./jarvis.sh
```
> Note: **Ne jamais** lancer Jarvis avec `sudo` (les fichiers générés ne seraient plus accessibles à la prochaine utilisation)

![capture d ecran 2016-06-26 a 20 49 39](https://cloud.githubusercontent.com/assets/11017174/16364096/9108a5e0-3bdf-11e6-93e3-8a9bc20b2484.png)

Jarvis offre des options de démarrage supplémentaires, accessibles avec `-h`
```
$> ./jarvis.sh -h

    Usage: jarvis.sh [-bihlns:]

    Jarvis.sh is a lightweight configurable multi-lang jarvis-like bot
    Meant for home automation running on slow computer (ex: Raspberry Pi)
    It installs automatically speech recognition & synthesis engines of your choice
    
    Main options are now accessible through the application menu
    
    -b  run in background (no menu, continues after terminal is closed)
    -c  overrides conversation mode setting (true/false)
    -i  install (dependencies, pocketsphinx, setup)
    -h  display this help
    -l  directly listen for one command (ex: launch from physical button)
    -n  directly start jarvis without menu
    -p  install plugin, ex: jarvis.sh -p https://github.com/alexylem/time
    -s  just say something and exit, ex: jarvis.sh -s "hello world"
    -x  execute order, ex: jarvis.sh -x "switch on lights"
    
```

Etape suivante: [Commandes](commands)