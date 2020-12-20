## Requirement
- Raspberry Pi OS / Raspbian OS
- SSH Connection Enabled


## Upgradate (Update + Upgrade)
Just make sure you have latest version of the installed software

```
sudo apt-get update && sudo apt-get upgrade
```


## Install Docker via Docker Script
Download the installation script
```
curl -fsSL https://get.docker.com -o get-docker.sh
```

execute the installation script 
```
sudo sh get-docker.sh
```

## Add RPi User (non-root user) to the Docker group
execute the following command. Make sure you add the right user (`pi` or another your pre-defined user)
```
sudo usermod -aG docker $(whoami)
```

## Reboot & Check
Restart to take effect
```
sudo reboot
```

after the RPi4 up again, make sure the docker is run by using the following command
```
docker version
```

Your output will similar like this
```
Client: Docker Engine - Community
 Version:           20.10.1
 API version:       1.41
 Go version:        go1.13.15
 Git commit:        831ebea
 Built:             Tue Dec 15 04:35:27 2020
 OS/Arch:           linux/arm
 Context:           default
 Experimental:      true

Server: Docker Engine - Community
 Engine:
  Version:          20.10.1
  API version:      1.41 (minimum version 1.12)
  Go version:       go1.13.15
  Git commit:       f001486
  Built:            Tue Dec 15 04:33:02 2020
  OS/Arch:          linux/arm
  Experimental:     false
 containerd:
  Version:          1.4.3
  GitCommit:        269548fa27e0089a8b8278fc4fc781d7f65a939b
 runc:
  Version:          1.0.0-rc92
  GitCommit:        ff819c7e9184c13b7c2607fe6c30ae19403a7aff
 docker-init:
  Version:          0.19.0
  GitCommit:        de40ad0
```