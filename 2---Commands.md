# Registering, logging and access

## Register the bot at first use

The bot connects to a random irc server attached to defined network in config file

Then it will join console channel (you should have added one during configure stage)

Note : 
If user mode +x is set on Undernet network, it will use a random nick and wait for X successfull login
Then the bot try to change to its defined nick

If freenode network type is defined and a password is defined it will authenticate to NickServ

At the begining the database USER table is empty and you have to register an Owner user with :

Once you had the bot running, the USER table his empty. You have to send it a message to be the Owner :

/msg mediabot register <username> <password>


You'll be known as "username" and will be Owner and command register cannot be user anymore (unless you flush USER table...)

***

## Login in the bot

Now you can login to the bot using

/msg mediabot login <username> <password>
