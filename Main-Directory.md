Here, you'll see how your Azrael main directory should look like. You'll know in case anything is missing.

#### Directories
- scripts
- temp
- log
- message_log
- files
- mysql

#### Files
- Azrael.jar
- config.ini

### scripts
Contains two files named **restart.sh** and **restart.bat**. Both files contain one command to restart the Azrael Bot, if tge reboot command has been used. Which of the files will be called depends on the operating system. Linux will automatically use restart.sh and Windows will use restart.bat

### temp
The temp directory will contain temporary files that will be detached after specific commands have been used or after having met certain requisites such as when the word filter gets triggered. The path for the temp folder ca be chosen freely from inside the config.ini file. If the folder doesn't exist, it will be created automatically by Azrael on start up.

### log
On each Bot start up, a log file will be created named log with the current program start time. In there, actions such as mute and bot errors will be logged. The path to the log file is fixed and can't be changed.

### message_log
If enabled in the config.ini file, it will log every written message that the bot can see from a textchannel into a file named exactly the same as the textchannel. Every message log will receive a timestamp and the name of who wrote the message into the textchannel. Edits are excluded from logs!

### files
This folder contains various ressources for the Bot such as images for specific commands or actions. For example pictures to display pugs or cats, various pictures needed for the ranking system and much more that is still needed to develop further before it can be used.

### mysql
Contains three sql files needed for setting up the MySQL databases. The databases are named the same as the files. Check the MySQL wiki page on how to set up your MySQL Server on Windows as easy as possible. 

### Azrael.jar
Main file to launch the Bot. By newer Bot versions, only replace this file. 

### config.ini
Enable or disable commands, set thumbnails for various actions, insert your MySQL credentials and much more. Check the [Config.ini](https://github.com/xHelixStorm/Azrael/wiki/Config.ini) wiki page for more information.