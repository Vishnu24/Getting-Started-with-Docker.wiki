* [Docker Installation Guide](https://docs.docker.com/docker-for-windows/install/#download-docker-for-windows)

* If you not have a mac system and windows 10 pro then install virtual Box in your compluter.
 then install Ubuntu Os in it.
* After setup of virtual box follow [Docker Installation Guide](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-using-the-repository).

sudo rm /var/lib/apt/lists/lock
You may also need to delete the lock file in the cache directory

sudo rm /var/cache/apt/archives/lock
sudo rm /var/lib/dpkg/lock

sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu xenial stable"
sudo apt-get update

apt-cache search docker-ce
https://unix.stackexchange.com/questions/363048/unable-to-locate-package-docker-ce-on-a-64bit-ubuntu

Add User in Group
usermod -aG docker ${USER}
