# Store

Le Store vous permet et trouver et d'installer des commandes créées par d'autres utilisateurs de Jarvis.
Tous les plugins disponibles sur le store sont libres et gratuits!

1. [Parcourir les plugins](#parcourir-les-plugins)
2. [Installer un plugin](#installer-un-plugin)
3. [Soumettre un plugin](#soumettre-un-plugin)

# Parcourir les plugins

Le store est accessible depuis le menu principal  
![image](https://cloud.githubusercontent.com/assets/11017174/18614627/3f8d0f72-7d92-11e6-85e5-f0a72296a5ad.png)

Vous pouvez aussi [parcourir les plugins disponibles](https://github.com/alexylem/jarvis/tree/master/store/all) directement depuis le repository.

# Installer un plugin

L'installation d'un plugin se fait directement depuis Jarvis.
Parcourez le store et sélectionnez un plugin pour afficher les détails.

![image](https://cloud.githubusercontent.com/assets/11017174/18809334/1d13adc0-8279-11e6-9f96-5130e9a2ad05.png)

Puis sélectionnez l'option **Install**.

![image](https://cloud.githubusercontent.com/assets/11017174/18809335/2a418c1a-8279-11e6-9dca-8a4737e36bb8.png)

# Soumettre un plugin

1. [Aller sur le repo](https://github.com/alexylem/jarvis) et cliquer sur le bouton **Fork**  
![image](https://cloud.githubusercontent.com/assets/11017174/18419944/47372fbc-7867-11e6-85ff-e77f5c31b228.png)
2. Clonez **votre repository** en local  
![image](https://cloud.githubusercontent.com/assets/11017174/18419970/84e179a8-7867-11e6-9da3-f326a1136964.png)
3. Créer un nouveau module à partir d'une **copie du modèle** de module `fr_template`
    ```bash
cd jarvis/store/
cp -R fr_template all/fr_YOURPLUGIN
cd all/fr_YOURPLUGIN/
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

7. Testez (Lancez Jarvis, installez votre plugin depuis le store...)
8. Pour publier votre plugin sur le store, **committez** d'abord vos changements  
![image](https://cloud.githubusercontent.com/assets/11017174/18420107/562368e8-786b-11e6-8477-504424ec634f.png)
9. Puis cliquer sur **Pull Request**  
![image](https://cloud.githubusercontent.com/assets/11017174/18420114/7a34bc32-786b-11e6-9a9b-1cedada5ce1e.png)  
10. Et enfin sur **Send Pull Request**  
![image](https://cloud.githubusercontent.com/assets/11017174/18420185/d825b94e-786c-11e6-891c-b84c50357538.png)
11. Et voilà! Votre plugin sera revu et testé par les contributeurs de Jarvis avant d'être publié sur le Store!
