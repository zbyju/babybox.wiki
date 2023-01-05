# Instalace programu - Ubuntu 22.04

1. Otevrit terminal (zkontrolovat ze radek zacina `babybox@babybox: $`)
2. `git config --global credential.helper store`
3. `git clone https://github.com/zbyju/babybox.git`
4. Username for 'https://github.com': `babybox.montel@gmail.com`
5. Password for 'https://babybox.montel@gmail.com@github.com': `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`
6. `cd ~/babybox/source/apps/startup/scripts/ubuntu`
7. `./install.sh`
8. `sudo apt-get install -y fonts-open-sans`

## Nastaveni spusteni po startu PC

1. Zmacknout 9 tecek vlevo dole
2. Napsat do vyhledavani: `Startup Applications` a otevrit (modra ikona)
3. Add
  - Name: Babybox
  - Browse -> babybox -> source -> apps -> startup -> scripts -> ubuntu -> startup.sh 
  - Comment: Starting Babybox Panel
