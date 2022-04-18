# Installer les outils sur son PC Windows

## Emulation de port série

### Installation de com0com

Une des premières étapes est d'installer le logiciel [Null-modem emulator](https://sourceforge.net/projects/com0com/) (com0com)

L'émulateur Null-modem vous permet de créer un nombre illimité de paires de ports COM virtuels et d'utiliser n'importe quelle paire pour connecter une application basée sur un port COM à une autre. Chaque paire de ports COM fournit deux ports COM. La sortie d'un port est l'entrée de l'autre port et vice versa.

Cela permet la mise au point de programme qui communiqueront avec un port série.

### Configuration de vos ports séries virtuelles

Une fois com0com installé, ouvrir le [Gestionnaire de périphériques][lien-device-manager]

---

## Installer VS Code et un compilateur C

* [C/C++ Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-extension-pack)
* [C/C++ Runner](https://marketplace.visualstudio.com/items?itemName=franneck94.c-cpp-runner)

![Execute Tasks](images/execute-tasks.gif)

---

[lien-device-manager]: https://www.commentcamarche.net/informatique/windows/243-utiliser-le-gestionnaire-de-peripheriques-de-windows/
