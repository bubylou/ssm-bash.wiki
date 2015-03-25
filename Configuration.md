
## General Script Settings

At the top of `ssm.sh` there are a number of settings you can change.
```
username="anonymous"
password=""
```
First is the `username` and `password` settings. Some application require that
you log in to steam to show that you own there game. By default SSM uses the
anonymous account which requires no password.
```
rootdir="$( cd "$( dirname ${BASH_SOURCE[0]} )" && pwd )"
backupdir="$rootdir/backup"
config="$rootdir/config.json"
gamedir="$rootdir/games"
steamcmd="$rootdir"
```
Next are the file and directory settings. The `rootdir` is only used as a
reference point for the rest of the settings. By default all files and
directories are placed in same directory as SSM. The `backupdir` is where
all the backups are placed and the `gamedir` is where all the application
files are stored. `config` is SSM configuration file. `steamcmd` is where
SteamCMD will be installed.
```
maxbackups=5
maxwait=10
verbose=false
```
These last settings change how SSM works. The `maxbackups` sets how many backups
are kept for each individual application. Once you hit this cap and try to
backup again SSM will delete the oldest backup. The `maxwait` is the amount of
time in seconds that SSM will wait for a server to start or stop before
failing. The `verbose` option just sets whether or not SSM should have verbose
ouput by default.

## Game / Server Settings

Inside `config.json` is SSM's application and server settings.
```
"comment" : "Garrysmod",

"name" : "gmod",
"appid" : "4020",
"exec" : "srcds_run",
```
The `comment` sections is for the applications full name and has no real effect
on how SSM runs. The `name` is the applictions shortened name which is used as
an argument when using SSM. If you change this value then make sure to also
change its game directory and backup directory names to match, if they exist.
Also no two applications can share the same `name`. Each application has its own
unique `appid` assigned to it by Steam and should not change. This can also be
used as an argument for SSM. The `exec` settings refers to the file that is
exectued in order to start the server. Some applications also have a `dir`
setting which is used to determine where `exec` is in relation to the
applications root directory. This is only needed if it is not at the root of
that application directory.
```
"servers" : {
    "gmod" : [
        "-game garrysmod",
        "+maxplayers 16",
        "+gamemode sandbox",
        "+map gm_construct",
        "+host_workshop_collection",
        "-authkey",
        "+hostname \"Example\"",
        "-ip 0.0.0.0",
        "+clientport 27005",
        "+hostport 27015",
        "+tv_port 27020",
        "+sv_lan 0",
        "-tickrate 64",
        "-strictportbind",
        "-norestart"
    ]
}
```
Next we have the server settings. Each server has a name followed by an array
of arguments that are used when starting the server. Servers cannot share a
name with any other servers in config file. They can have the same name as an
application, which is the default. If you need to use quotes then make sure 
you escape them with a backslash as show in the `+hostname` example.
```
"servers" : {
    "gmod1" : [
        "-game garrysmod",
        "+maxplayers 16",
        "+gamemode sandbox",
        "+map gm_construct",
        "+host_workshop_collection",
        "-authkey",
        "+hostname \"Gmod1\"",
        "-ip 0.0.0.0",
        "+clientport 27005",
        "+hostport 27015",
        "+tv_port 27020",
        "+sv_lan 0",
        "-tickrate 64",
        "-strictportbind",
        "-norestart"
    ],

    "gmod2" : [
        "-game garrysmod",
        "+maxplayers 16",
        "+gamemode prophunt",
        "+map cs_office",
        "+host_workshop_collection",
        "-authkey",
        "+hostname \"Gmod 2\"",
        "-ip 0.0.0.0",
        "+clientport 27006",
        "+hostport 27016",
        "+tv_port 27021",
        "+sv_lan 0",
        "-tickrate 64",
        "-strictportbind",
        "-norestart"
    ]
}
```
SSM supports having multiple server configurations. This is useful for running
more than one server using the same application. You can also use it to store
commonly used configurations, such as different gamemodes. Just make sure you
add a comma after previous server config. If these servers are going to be
runnning at the same time then make sure to change the ports to make sure they
dont overlap.

## Additional Arguments
- [Source](https://developer.valvesoftware.com/wiki/Command_Line_Options#Source_Dedicated_Server) (srcds_run)
- [Half Life](https://developer.valvesoftware.com/wiki/Command_Line_Options#Half-Life_Dedicated_Server) (hlds_run)
