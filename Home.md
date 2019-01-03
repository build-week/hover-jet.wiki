Welcome to the hover-jet wiki!

### Setup Instructions

1. **Install + Set up Docker**
```shell

sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates curl software-properties-common -y
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo apt-key fingerprint 0EBFCD88

# replace amd64 with armhf for odroid on this next line
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

sudo apt-get update
sudo apt-get install docker-ce -y
sudo usermod -aG docker $USER
```
2. **Log out completely and log back in, to get the `usermod` changes to take effect**
3. **Pull docker image**
* Create a dockerhub account at hub.docker.com
* On your local machine, run `docker login` and enter your dockerhub credentials
* Run `docker pull hoverjet/jet`
4. **Pull git Repository**
* Generate a local SSH key for your computer: https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/
* Add the public key to your Github account: https://github.com/settings/keys
* `git clone git@github.com:build-week/hover-jet.git` 
* `./hover-jet/infrastructure/scripts/environment_bootstrap.sh`
* `source ~/.bashrc`
5. **Build**
* `jet build`
6. **Run**
* `jet run`

### Creating and playing back logs
[Log Usage Instructions](https://github.com/build-week/hover-jet/wiki/Logs)