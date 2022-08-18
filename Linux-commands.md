## Basics
### File / Folders
* `/path` - starts from root 
* `path` - starts from current directory
* `cd $HOME` - to navigate to home directory, if stored in env variable `$HOME`
* `cat <filename` - to read a file

### Creating new file and writing to it
* `touch /path/to/file` for an empty file
* `somecommand > /path/to/file` for a file containing the output of some command. Example: `echo "This is some text" > randomtext.txt`
* `nano /path/to/file` for opening a file. If file doesn't exist, nano will create the file while saving.

### Echo
* `echo <something>` - to print out something

**For multiple commands use semicolon to separate them**
* `curl ifconfig.me; echo;` to print public ip, followed by empty newline


## Advanced Package Tool
A collection of tools used to install, update, remove, and otherwise manage software packages on Debian and its derivative operating systems, including Ubuntu and Linux Mint.

* `sudo apt-get update` to update all packages in sources [read more](https://linux.die.net/man/8/apt-get)
* `apt list --installed` to get list of installed applications
* `apt list --installed | grep python` to check if python is installed 
* `sudo apt install <package>` 

## IP related
* `sudo apt install net-tools` - contains ifconfig
* `ifconfig` - to view configuration of network interfaces
* `curl ifconfig.me` - to get public ip

## SSH 
* `ssh-keygen` to generate key
* `chmod 600 ~/.ssh/id_rsa` to make the key read/write by only current user. [link](https://stackoverflow.com/questions/9270734/ssh-permissions-are-too-open)
* `ssh -i <private-key-path> <username>@<ipaddress>` to SSH into the machine with specified username and private key
* * eg: `ssh -i ~/.ssh/ansible-vockey admin@54.197.70.96`

### SSH config 
Create `./ssh/config` file and add configuration such as below example
```
Host 10.*.*.*
  ProxyCommand ssh -W %h:%p bastion  # connect to private host through public host
  User admin
  IdentityFile ~/.ssh/vockey

Host bastion
  Hostname 34.207.160.76  #public ip
  User admin
  IdentityFile ~/.ssh/vockey
  ControlMaster auto
  ControlPath ~/.ssh/ansible-%r@%h:%p
  ControlPersist 5m
```

[[link 1 - Stack Overflow](https://stackoverflow.com/questions/56287059/how-to-set-up-an-ssh-config-file-for-beginners)] [[link 2 - linuxize](https://linuxize.com/post/using-the-ssh-config-file/)]
