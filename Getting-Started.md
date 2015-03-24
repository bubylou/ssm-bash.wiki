## Install Dependencies

- Install all the dependencies for SteamCMD and SSM.

#### Debian / Ubuntu 32 bit

`aptitude install jq screen unzip`

#### Debian / Ubuntu 64 bit

`aptitude install lib32gcc1 jq screen unzip`

- RedHat and CentOS do not have "jq" in there repositories by default.
- You will have to get it from another repository or manually install it.

#### RedHat / CentOS 32 bit

`yum install glibc libstdc++ jq screen unzip`

#### RedHat / CentOS 64 bit

`yum install glibc.i686 libstdc++.i686 jq screen unzip`

## Setup Account

- Create a unpriveleged user account to use for SSM.

#### Debian / Ubuntu

`adduser ssm`

#### RedHat / CentOS

`adduser ssm`

`passwd ssm`

## Install SSM

- Log in to the new account.

`su - ssm`

- Download and unzip SSM.

`wget https://github.com/bubylou/ssm/archive/master.zip`

`unzip master.zip`

- Change to the new directory and make the script executable.

`cd ssm-master`

`chmod +x ssm.sh`

## Install Game

- First install SteamCMD

`./ssm.sh setup`

- Install a game

`./ssm.sh install <app>`

## Start Server

- Now you can start the server.

`./ssm.sh start <server>`