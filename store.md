# Soumettre un plugin sur le store

1. [Aller sur le repo](https://github.com/alexylem/jarvis) et cliquer sur le bouton **Fork**  
![image](https://cloud.githubusercontent.com/assets/11017174/18419944/47372fbc-7867-11e6-85ff-e77f5c31b228.png)
2. Clonez **votre repository** en local  
![image](https://cloud.githubusercontent.com/assets/11017174/18419970/84e179a8-7867-11e6-9da3-f326a1136964.png)
3. Créer un nouveau module à partir d'une **copie du modèle** de module `fr_template`
    ```bash
cd jarvis/store/all/
cp -R fr_template fr_time
cd fr_time/
    ```

4. Modifier `info.md`:
    ```markdown
# Description
Description de la commande

# Usage
Vous: Quelle heure est-il?
Jarvis: Il est 12:34

# Author & Contributors
Votre pseudo, nom complet, email... (à vous de voir)
    ```

5. Ajouter vos **commandes** dans le fichier `command` (comme dans `jarvis-commands`), ex:
    ```
*HELLO WORLD*==say "Hello World"
    ```

6. Si vous avez besoin de **variables** de configuration, ajoutez-les dans le fichier `config.sh`
    >⚠️ Prefixez vos variables avec le nom court de votre plugin, afin d'éviter les conflits avec les variables de jarvis, ex:

    ```bash
weather_city="Grasse" # some details on the variable
    ```
et utilisez-les ainsi dans vos commandes:
    ```bash
*METEO*==say "Il fait toujours beau à $weather_city"
    ```
    >Lors de l'installation du plugin, l'utilisateur sera invité à renseigner ces variables

7. Testez, testez, testez...
8. Pour publier votre plugin sur le store, **committez** d'abord vos changements  
![image](https://cloud.githubusercontent.com/assets/11017174/18420107/562368e8-786b-11e6-8477-504424ec634f.png)
9. Puis cliquer sur **Pull Request**  
![image](https://cloud.githubusercontent.com/assets/11017174/18420114/7a34bc32-786b-11e6-9a9b-1cedada5ce1e.png)  
10. Et enfin sur **Send Pull Request**  
![image](https://cloud.githubusercontent.com/assets/11017174/18420185/d825b94e-786c-11e6-891c-b84c50357538.png)
11. Et voilà! Votre plugin sera revu et testé par les contributeurs de Jarvis avant d'être publié sur le Store!
