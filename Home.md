Welcome to the hover-jet wiki!

### Setup Instructions

1. **Install + Set up Docker**
* `sudo apt-get update`
* `sudo apt-get install apt-transport-https ca-certificates curl software-properties-common`
* `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
* `sudo apt-key fingerprint 0EBFCD88`
* `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`
* `sudo apt-get update`
* `sudo apt-get install docker-ce`
* `sudo usermod -aG docker your-user`
* Log out completely and log back in
2. **Pull docker image**
* Create a dockerhub account at hub.docker.com
* On your local machine, run `docker login` and enter your dockerhub credentials
* Run `docker pull hoverjet/jet`
3. **Pull git Repository**
* Generate a local SSH key for your computer: https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/
* Add the public key to your Github account: https://github.com/settings/keys
* `git clone git@github.com:build-week/hover-jet.git` 
4. Start a container
* On your host OS, run: `xhost +`
* Run `docker run -ti -v /path/to/your/hover-jet/repo:/jet -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY hoverjet/jet bash`
5. **Build**
6. **Run**