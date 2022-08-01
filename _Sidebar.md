## Installation

This is an installation example on Debian GNU/Linux 11 (bullseye)

Add a mediabot user :
$ sudo useradd -m -s /bin/bash mediabot

Now, give sudo rights to mediabot user and keep it mind that you MUST remove this file after the installation !
If you don't you let an irc bot running with root privileges (trust me you don't want that).
$ sudo echo 'mediabot ALL=(ALL) NOPASSWD:ALL' >/etc/sudoers.d/mediabot

Install needed packages :
$ sudo apt install build-essential mariadb-server git curl

Now get the bot as mediabot user and run configure script :
$ sudo -iu mediabot
(mediabot)$ git clone https://github.com/teuk/mediabot_v3
(mediabot)$ cd mediabot_v3
(mediabot)$ ./configure

If everything's ok then test in foreground using your config file e.g :

(mediabot)$ ./mediabot.pl --conf=mediabot.conf

To run the bot in daemon mode :

(mediabot)$ ./mediabot.pl --conf=mediabot.conf --daemon

Always have a look at what is going on :
(mediabot)$ tail -40f mediabot.log
