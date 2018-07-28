Here, you'll see how your Azrael main directory should look like. You'll know in case anything is missing.

#### Directories
- scripts
- temp
- log
- message_log
- files

#### Files
- Azrael.jar
- config.ini

### scripts
Contains two files named **restart.sh** and **restart.bat**. Both files contain one command to restart the Azrael Bot, if tge reboot command has been used. Which of the files will be called depends on the operating system. Linux will automatically use restart.sh and Windows will use restart.bat

### temp
The temp directory will contain temporary filee that will be detached from used commands or from certain actions such as when the word filter gets triggered. The path for the temp folder ca be chosen freely from inside the config.ini file. If the folder doesn't exist, it will be created automatically by Azrael on start up.