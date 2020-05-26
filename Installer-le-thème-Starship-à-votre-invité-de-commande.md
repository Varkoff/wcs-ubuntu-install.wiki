# Installer le thème "starship"
![](https://raw.githubusercontent.com/starship/starship/master/media/demo.gif)
1. Installer le packet ZSH
* `sudo apt install zsh`
2. Entrez `zsh` pour lancer la configuration
3. Appuyez sur `2` pour définir les paramètres par défaut de ZSH
4. Entrez `chsh` pour choisir ZSH comme invité de commande par défaut
5. __Redémarrez Ubuntu__
6. Téléchargez les polices du terminal avec la commande
* `sudo apt-get install fonts-powerline`
7. Téléchargez le thème avec la commande 
* `curl -fsSL https://starship.rs/install.sh | bash`
8. Ouvrez le fichier de config de ZSH `~./.zshrc` avec la commande
* `sudo gedit ~/.zshrc`
9. Ajoutez cette ligne à la fin du fichier
* `eval "$(starship init bash)"`
10. Sauvegardez
11. Relancez le terminal