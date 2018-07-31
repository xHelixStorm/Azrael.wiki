This is an easy tutorial on how to set up the MySQL Server on windows while explaining the use and purpose of every table from each database. 

### Install MySQL Server on windows with Xampp
Download Xampp from [www.apachefriends.org](https://www.apachefriends.org/de/index.html). While installing, the required features of Xampp are apache and mysql. The rest can be unchecked and are not needed for the Bot. After the installation, start the Xampp application and start the apache and mysql process. Thereafter open any browser you prefer and type **localhost/phpmyadmin** into the upper url field. This is the direct access to your MySQL database over phpmyadmin. 

### Create the required databases
Now it's time to create our databases. Click on create new database to create the database called **Azrael**. Then repeat this step two more times for the databases **DiscordRoles** and **RankingSystem**. After that import the sql files from inside the mysql folder into the newly created databases with the button called **Import** after having clicked on a created database. 

### Table explanations
At this point, the purpose of each imported table will be explained. 

#### Azrael
![](https://i.imgur.com/kLwyVjP.jpg)

- **action_log**: This table starts empty. If the ActionLog in the config.ini file is true, it will log all actions such as users who got muted, kicked, banned, joined the server, renamed itself or when the user received a nickname. This log will be mainly used by the administrators to keep track of users by checking the database directly or through an integrated bot command. 
- **bancollect**: This table starts empty. It will contain all users who will get muted with the timestamp of action and with another timestamp of when the user affected gets unmuted. Mostly useful for cases when the Bot has to reboot while someone is muted. In these cases, the bot checks for users who currently have the mute role and compares it to the database to restart the unmute timer and then unmute.
- **bans**: This table contains two entries. Id number 1 for not banned and id number 2 for banned. It's useful to differentiate banned from not banned players in the bancollect table.
- **channels**: This table starts empty. It will contain all channel names with their id numbers. It can be either filled manually or through a command. Currently, there's no implementation yet that will fill thos table automatically.
- **channeltypes**: This table contains all possible channel configuration settings one channel can have. For example a channel can be set to specify an english channel or that it's a bot channel. This table is only for displaying all available types.
- **channel_conf**: This table starts empty. Once a channel has been assigned a role through a command, it will be displayed in this table. Here the administrator can see which is the bot channel, the log channel and much more.
- **channel_filter**: This table starts empty. After having used a specific command, every textchannel with an assigned filter language will be displayed here. To one channel multiple filters can be assigned.
- **commands**: This table starts empty. The administrator can define, if the pug and meow commands should be disabled, only be used in a bot channel or on all channels. 
- **commandexecution**: This table displays all options for the commands table.
- **filter**: This table starts empty. It will contain all possible words that will get filtered upon writing on a textchannel, if the language of the word fits with the configured textchannel language in the channel_conf table.
- **filter_languages**: Displays all available languages for the word filter that can be inserted into the filter table.
- **guild**: This table starts empty. It will fill with the guild name and guild id of every server where the bot is being used. Letting the bot leave the server won't remove the entry, since it could cause relational issues with other table. 
- **names**: This table starts empty. It will contain all names that a user will get assigned randomly after that a user triggered the name filter.
- **name-filter**: This table starts empty. It will contain all words that will be used to search in names to trigger the name filter after a user joins a server or tries to rename itself. This feature can be disabled or enabled in the config.ini file.
- **nickname**: This table starts empty. Every time a user receives a nickname, it can be seen on that table. Useful for users that got a nickname assigned due to the bad name filter. Removing the nickname on Discord, will result in removal of the entry also on this table.
- **users**: Contains all usernames and id numbers of users. It will be filled automatically when a new user joins the server or if the bot has been implemented in a later stage, it should be filled with a command. If users are missing on this table, then most of other tables won't work as expected.
- **warnings**: This table starts empty. It will display the total number of mutes with the time in milliseconds to when the mute will be lifted. If this table is empty, the bancollect table can't receive any entries and muted users will be unmuted instantly. The table can be filled either manually or by the recommended way, through a command. 