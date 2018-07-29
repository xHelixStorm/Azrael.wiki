This is an easy tutorial on how to set up the MySQL Server on windows while explaining the use and purpose of every table from each database. 

### Install MySQL Server on windows with Xampp
Download Xampp from [www.apachefriends.org](https://www.apachefriends.org/de/index.html). While installing, the required features of Xampp are apache and mysql. The rest can be unchecked and are not needed for the Bot. After the installation, start the Xampp application and start the apache and mysql process. Thereafter open any browser you prefer and type **localhost/phpmyadmin** into the upper url field. This is the direct access to your MySQL database over phpmyadmin. 

### Create the required databases
Now it's time to create our databases. Click on create new database to create the database called **Azrael**. Then repeat this step two more tikes for the databases **DiscordRoles** and **RankingSystem**. After that import the sql files from inside the mysql folder into the newly created databases with the button called **Import** after having clicked on a database. 

### Table explanations
At this point, the purpose of each imported table will be explained. 

#### Azrael
- **action_log**: This table starts empty. If the ActionLog in the config.ini file is true, it will log all actions such as users who got muted, kicked, banned, joined the server, renamed itself or when the user received a nickname. This log will be mainly used by the administrators to keep track of users by checking the database directly or through an integrated bot command. 
- **bancollect**: This table starts empty. It will contain all users who will get muted with the timestamp of action and with another timestamp of when the user affected gets unmuted. Mostly useful for cases when the Bot has to reboot while someone is muted. In these cases, the bot checks for users who currently have the mute role and compares it to the database to restart the unmute timer and then unmute.