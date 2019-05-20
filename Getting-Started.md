Ensure that you have installed [MySQLoo](https://github.com/FredyH/MySQLOO) when installing xAdmin. [MySQLoo](https://github.com/FredyH/MySQLOO) is currently required.

## Installing
Installing xAdmin is like installing any other addon. You simply drag and drop the folder into your ``addons`` folder. There is no extra library required. You will also need to install [MySQLoo](https://github.com/FredyH/MySQLOO). You can find install instructions on their GitHub repo.

## Setup
It is best to start with going to ``autorun/xadmin_init.lua`` and providing a unique name for your server. When the databases tables are created, it uses the provided unique names as that server's table prefix to prevent servers using each other's data. If you want 2 servers to share bans and usergroups then set both of these servers to the same prefix name.

Next, go to ``xadmin/core/sv_db.lua`` and set up your database credentials. If you're on a managed server host, they will most likely provide you with one. I suggest going to their FAQ or checking creation emails you have received from them and looking. Otherwise, you can find MySQL database hosts for quite cheap elsewhere (Or host your own). Input the provided IP address, username, password and database name into the ``mysqloo.connect`` function. It is suggested that you create a database specifically for xAdmin if you're running several servers. The ban archive table is used globally by all servers if they share a database, this makes things like ban walls easy to implement as all the ban archives are in the same table.

## Configuration
Now, go to ``xadmin/_config/sh_config.lua``. This is the basic configuration provided by xAdmin. Here you can create ranks, set the default rank, define power levels and even change the ban message.