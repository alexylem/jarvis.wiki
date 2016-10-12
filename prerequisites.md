# Pré-requis

Jarvis nécessite les éléments suivant pour être installé et fonctionner correctement:

## Plateformes supportées

- ✅  Raspberry Pi (1/2/3) sur [Raspbian](https://www.raspberrypi.org/downloads/raspbian/) (Jessie Full de préférence)
- ✅  Mac sur OSX
- 🚫  Windows n'est pas supporté.
  - Vous pouvez toujours simuler une [Debian](https://www.debian.org) avec [Virtual Box](https://www.virtualbox.org/wiki/Downloads) ou vous tournez vers une autre solution ex: [S.A.R.A.H.](http://blog.encausse.net/sarah/)

## Matériel

### Enceintes

Sur Raspberry Pi vous pouvez brancher des enceintes auto-alimentées sur les ports Jack, USB ou HDMI.

> Vous pouvez quand même utiliser Jarvis sans enceintes (en mode Muet)

### Microphone

Sur Raspberry Pi vous devez utiliser un Microphone USB ou un Webcam USB avec micro intégré. La plupart des Micro USB fonctionnent sans problème. Il n'est pas possible pour le moment d'utiliser un micro bluetooth.

| Modèle                                          | Prix        | Statut | Commentaire                        |
|-------------------------------------------------|-------------|--------|------------------------------------|
| [PS Eye](http://www.amazon.fr/dp/B000W3YQ1Y)    | ~10 euros   | ✅ | réduction de bruit mais besoin de parler fort|
| [Trixes](http://www.amazon.fr/dp/B007RMPV62)    | ~10 euros   | ✅ |                                        |
| [DAC Generic](http://www.electrodepot.fr/carte-son-connectland-usb-pour-preecoute.html) | ~10 euros  | ✅ | [#177](https://github.com/alexylem/jarvis/issues/177)|
| Webcam logitech C270                            | ~30 euros   | ✅ |                                        |
| [CM-1000USB](https://amzn.com/B008BS3CF8)       | ~70 dollars | ✅ | réduction de bruit et d'écho           |
| [Blue Yeti](http://www.amazon.fr/dp/B002VA464S) | ~150 euros  | ⚠️ | nécessite HUB USB alimenté             |
| Microsoft Kinect                                |             | 🚫 | non recommandé - voir [#89](https://github.com/alexylem/jarvis/issues/89)         |

> Vous pouvez quand même utiliser Jarvis sans micro (en mode Clavier)

### Bouton (optionnel)

Si vous le souhaitez vous pouvez amorcer la reconnaissance vocale depuis un bouton physique.  
Il suffit de lancer Jarvis avec l'option `-l` lors de l'appui du bouton. En savoir plus sur [les options de démarrage](usage) de Jarvis.

### Diode (optionnel)

Si vous le souhaitez vous pouvez faire allumer une diode lorsque le mode écoute de commande est actif.  
[Indiquer l'état de Jarvis via une diode](hooks)

Etape suivante: [Installation](install)