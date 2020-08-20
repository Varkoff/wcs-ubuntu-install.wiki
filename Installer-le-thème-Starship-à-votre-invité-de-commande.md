# Installation du thème "starship" sur Ubuntu
![](https://raw.githubusercontent.com/starship/starship/master/media/demo.gif)

1. Téléchargez les polices du terminal avec la commande
`sudo apt-get install fonts-powerline`
1. Téléchargez le thème avec la commande 
`curl -fsSL https://starship.rs/install.sh | bash`
1. Ouvrez le fichier de config de bash `~./.bashrc` avec la commande
`sudo gedit ~/.bashrc`
1. Ajoutez cette ligne à la fin du fichier
`eval "$(starship init bash)"`
1. Sauvegardez
1. Relancez le terminal

# Installation sur Windows
Créer un profile Windows Powershell
Installer Chocolatey (package manager)
chocolatey install starship