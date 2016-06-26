This is the place to define your own **custom commands**:

```
*TEST*==say "It works!"
*HELLO*|*HI*==say "Hello $username"
*WHAT TIME*==say "It is `date +%H:%M`"
*TURN ON*KITCHEN*==echo "pl a1 on" | nc localhost 1099 && say "Done"
...
```
> Discover home automation with X10 & mochad on Raspberry Pi [here](http://www.domotiquefacile.fr/tous-les-tutoriaux/installation-x10-sur-un-raspberry-pi)

What is before `==` is the voice pattern to match, use `*` for any word and `|` for alternatives

What is after `==` is the bash command to execute, you can also use the following variables and functions:
  - say "I'm going to speak this out loud"
  - `$trigger`: JARVIS's nickname as defined in `jarvis-config.sh`  
  - `$username`: your username as defined in `jarvis-config.sh`