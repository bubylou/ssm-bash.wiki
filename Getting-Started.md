## Install Dependencies

Install all the dependencies for both SteamCMD and SSM. Debian Wheezy does not
have jq in its repository but it is available in wheezy-backports.

#### Debian / Ubuntu 32 bit

`aptitude install jq screen`

#### Debian / Ubuntu 64 bit

`aptitude install lib32gcc1 jq screen`

RedHat and CentOS do not have "jq" in there repositories by default. You will
have to get it from another repository or manually install it.

#### CentOS / RedHat 32 bit

`yum install glibc libstdc++ jq screen`

#### CentOS / RedHat 64 bit

`yum install glibc.i686 libstdc++.i686 jq screen`

## Setup Account

It is recommended to create a seperate user account for SSM.

#### Debian / Ubuntu

`adduser ssm`

#### RedHat / CentOS

`adduser ssm`

`passwd ssm`

Log in to the new user account.

`su - ssm`

## Install SSM

Download and Extract SSM.

`wget https://github.com/bubylou/ssm/archive/master.tar.gz`

`tar xf master.tar.gz`

Change to the new directory and make SSM executable.

`cd ssm-master`

`chmod +x ssm.sh`

## Install Game

First install SteamCMD.

`./ssm.sh setup`

Install a game of your choice.

`./ssm.sh install <app>`

## Start Server

Now you can start the server.

`./ssm.sh start <server>`
