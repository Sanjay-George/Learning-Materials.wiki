## Installing Ansible on Windows
Ansible can't be directly installed on Windows, since a lot of Ansible features need UNIX. So, the alternative is to enable WSL on windows, and install a linux distro in it. [Read more here](http://blog.rolpdog.com/2020/03/why-no-ansible-controller-for-windows.html)

https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html

## Steps to install ansible on Windows

### Install a Linux distro on WSL
1. Enable WSL: https://docs.microsoft.com/en-us/windows/wsl/install
2. Run `wsl -l -o` to get list of valid distributions that can be installed
3. `wsl --install -d <distribution-name>`

### Install Ansible inside the linux distro
1. `sudo apt-get update` to update all packages in sources list [read](https://linux.die.net/man/8/apt-get)
2. `apt list --installed | grep python` to check if python is installed
3. `python3 -m pip install ansible` to install ansible. 🤞
4. `ansible --version` to verify installation. (Might have to restart the terminal for it to reflect)