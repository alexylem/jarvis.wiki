# Soumettre une commande sur le Store

1. [Cliquer ici](https://github.com/alexylem/jarvis/new/master/store) pour créer une nouvelle commande (nécessite un compte GitHub)
2. Nommer le fichier avec le nom **anglais** de la commande préfixée par la langue dans laquelle elle doit être dictée:  
![image](https://cloud.githubusercontent.com/assets/11017174/18286165/f161ecce-7471-11e6-9aaa-75ac0e288df4.png)
3. Le contenu du fichier doit être structuré ainsi:
    ```bash
Donne l heure qu il est # courte description

you: S il te plaît quelle heure est-il? # exemple d'utilisation
jarvis: Il est 9h00

*QUELLE HEURE*==say "il est `date +%H:%M`" # commandes
    ```
    >⚠️ Toutes les lignes contenant `==` seront traitées comme des commandes lors de l'installation

4. Cliquer sur **Propose new file**  
![image](https://cloud.githubusercontent.com/assets/11017174/18286592/cfda5206-7473-11e6-8b78-4a9fdc8daabf.png)
5. Cliquer sur **Create pull request**  
![image](https://cloud.githubusercontent.com/assets/11017174/18286877/05cb4dba-7475-11e6-9b74-01277f83b9de.png)
6. Puis encore sur **Create pull request**  
![image](https://cloud.githubusercontent.com/assets/11017174/18286951/5f2d2072-7475-11e6-9ee9-2259f98e3174.png)
7. Et voilà! Votre commande sera revue et testée par les contributeurs de Jarvis avant d'être publiée sur le Store!