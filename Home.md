# Craig - Installation (Ubuntu)

This doc will take you through the necessary steps to run:
Craig - The multi-track voice channel recording bot for Discord

# Pre-Requisites

A few things are required to be installed via the package manager before we continue with the installation process.

First, lets make sure we get the repository for PHP7.3 and then make sure everything is up-to-date so we get the latest packages:

    sudo add-apt-repository ppa:ondrej/php

___
    sudo apt update && sudo apt upgrade
Then install the required package(s) via the package manager:

    sudo apt install ffmpeg flac fdkaac zip unzip vorbis-tools opus-tools node-gyp make inkscape php7.3 php7.3-cli php7.3-mysql php7.3-gd php7.3-imagick php7.3-recode php7.3-tidy php7.3-xmlrpc php7.3-common php7.3-curl php7.3-mbstring php7.3-xml php7.3-bcmath php7.3-bz2 php7.3-intl php7.3-json php7.3-readline php7.3-zip libapache2-mod-php7.3
Now lets install NVM:

    curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash
or

    wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash
You might need to restart your terminal instance or run `. ~/.nvm/nvm.sh`. Restarting your terminal/opening a new tab/window, or running the source command will load the command and the new configuration.

We can then install a version of Node that is known to work with Craig via NVM which will also install NPM:

    nvm install 10

## Clone & Install

We can clone the required repository to wherever we would like via:

    git clone https://github.com/Yahweasel/craig.git
CD into this directory:

    cd craig/
Now lets install the required dependencies:

    npm install
You will also need to install one dependency manually via:

    npm install @discordjs/uws@^10.149.0

Various components of the audio processing scripts require compilation or translation... first lets cd into the right directory:

    cd cook/

Then run the following:

    for i in *.c; do gcc -O3 -o ${i%.c} $i; done && for i in *.svg; do inkscape -e ${i%.svg}.png $i; done
We can then go back to our cloned repository:

    cd ../
You should now be back in the `craig/` directory.
## Creating our config.json & rec/ folder
Lets create our folder that the recordings will go into:

    mkdir rec/
Then create our `config.json` file:

    sudo nano config.json
Just to get us started, lets do the two main variables, keep in mind **you don't necessarily need a domain**, you can use an IP instead, just make sure to put http:// or https:// to make the links clickable in Discord:

    { 
	    "token": "DISCORD BOT TOKEN", 
	    "nick": "BOTS NICKNAME",
	    "url": "https://your_url",
	    "longUrl": "https://your_url/home",
	    "dlUrl": "https://your_url"
	    }
**Replace all of the defaults with your URL/domain.**

---

You can check variables in the `default-config.json` file located in `craig/craig/` via:

    cat craig/default-config.json

## Setting up the website

**I would follow these instructions on how to set up an Apache web server & then secure it with Letsencrypt:**
[Digital Ocean Apache2 installation on Ubuntu 18.04](https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-ubuntu-18-04)
[Digital Ocean securing Apache2 with Letsencrypt on Ubuntu 18.04](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-18-04)
You can either set the `craig/web/` directory as the root directory that Apache2 will use or if you followed that tutorial to the T, with Virtual Hosts and all, then just run:

    mv web/* /var/www/your_site
Edit the index.php file:

    sudo nano /var/www/your_site/index.php
Replace the directory pointing to /home/yahweasel/etc. to whatever directory your bot is in. Example:

    ^\ - Ctrl + \ (Will begin the search to replace feature in nano)
    /home/yahweasel - String to search for & replace
    /home/yourusername - String to replace with

## Finally, running the bot

While hopefully still in the same cloned directory, all you simple need to do is run:

    node craig.js
I'd recommend installing screen and running it like that:

    sudo apt install screen
Then:

    screen -S craig
Finally:

    node.js
Detach window with `CTRL A+D`
