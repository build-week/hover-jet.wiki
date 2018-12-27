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
* Log out completely and log back in
2. **Pull docker image**
* Create a dockerhub account at hub.docker.com
* On your local machine, run `docker login` and enter your dockerhub credentials
* Run `docker pull hoverjet/jet`
3. **Pull git Repository**
* Generate a local SSH key for your computer: https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/
* Add the public key to your Github account: https://github.com/settings/keys
* `git clone git@github.com:build-week/hover-jet.git` 
* `./hover-jet/infrastructure/scripts/environment_bootstrap.sh`
* `source ~/.bashrc`
4. Start a container
* `jet run`
5. **Build**
6. **Run**