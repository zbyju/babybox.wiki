# Teamviewer

1. Stahnout soubor pro instalaci
2. Pravym na soubor s priponou `.deb` -> `Open with Other Application` -> `Instalace software` -> Select -> Instalovat
3. Nastavit heslo, atd. 
4. Zmena z wayland na x11:
  - Otevrit terminal
  - `sudo nano /etc/gdm3/custom.conf`
  - Odkomentovat radek `WaylandEnable=false` [img](https://i.imgur.com/GUJmLQ9.png)
  - Ulozit pomoci `CTRL + X` -> `Y` -> `Enter`

# npm

1. `sudo apt install npm`
2. Je potreba opravit chybu prav pro npm ([tutorial](https://docs.npmjs.com/resolving-eacces-permissions-errors-when-installing-packages-globally))
  - `mkdir ~/.npm-global`
  - `npm config set prefix '~/.npm-global'`
  - `export PATH=~/.npm-global/bin:$PATH`
  - `source ~/.profile`
  - `echo "export PATH=$PATH:$(npm get prefix)/bin" >> ~/.bashrc`
  - `echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.profile`

# N

1. `npm install -g n`
2. `sudo mkdir -p /usr/local/n`
3. `sudo chown -R $(whoami) /usr/local/n`
4. `sudo mkdir -p /usr/local/bin /usr/local/lib /usr/local/include /usr/local/share`
5. `sudo chown -R $(whoami) /usr/local/bin /usr/local/lib /usr/local/include /usr/local/share`

# Node.js

`n lts`

# Firefox

1. [Auto Fullscreen](https://addons.mozilla.org/cs/firefox/addon/autofullscreen/)
2. Nastaveni -> Soukromi a zabezpeceni -> Opraveni -> Automaticke prehravani -> Povolit zvuk i video -> Ulozit zmeny

# Nastaveni Ubuntu

1. Otevrit terminal
2. `sudo apt-get remove update-manager` - odstraneni vyskakovaci tabulky informujici o aktualizacich



