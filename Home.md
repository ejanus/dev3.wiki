Welcome to the Dev3 Wiki. Dev3 is an Ubuntu VM pre-configured for immediate Drupal development. It comes with some helpful [aliases](https://github.com/ejanus/dev3/wiki/Helpful-Aliases) for daily use and [provisioning new / existing sites](https://github.com/ejanus/dev3/wiki/Drupal-Site-Management). Each site then gets it's own helpful set of aliases. 

Follow the instructions below to get your Dev3 machine prepped and ready to go. 

# Download & Import Machine 

1. Make sure you have [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
2. Download the [Dev3 VM](https://drive.google.com/open?id=0By5M2IDLCaE7b2ItTnRVN2lNclU), **dev3.ova**
3. Verify your download against the most recent MD5 hash [in the project repo](https://github.com/ejanus/dev3/blob/master/dev3-md5.txt)
4. Open VirtualBox
5. Select **File** > **Import Appliance**
6. Follow the VirtualBox steps (clicking OK through all of it should work).

done!

# Initial Setup

After you import your VM:

1. Open VirtualBox
2. Select your Dev3 VM from the list of installed VMs
3. Click on the Start button on the top of the screen and wait for the machine to load.
4. Login to your Dev3 Instance  
**User:** `dev`  
**Pass:** `dev3admin`
5. Change your password to something stronger only you remember:  
`passwd dev`
6. Update your box for security fixes  
`sudo apt-get update`  
`sudo apt-get upgrade`

# Access Dev3 from SSH

It helps to add an entry into your host file on your Host Machine (the one running the VM).   
`127.0.0.1 dev3.com`

SSH runs on port 30080 so, accessing your VM should including -p option such as:  
`ssh dev@127.0.0.1 -p 30080`  
Or, if you have a host file entry from above:  
`ssh dev@dev3.com -p 30080`
# Setup SSH Keys

Avoid entering your password and improve security with an SSH Key. 

1. Add your host machine's SSH Key to your Dev3 VM  
`cd ~`  
`vim ~/.ssh/authorized_keys`

2. Paste in you host machine's id_rsa.pub key contents located on your host at ~/.ssh/id_rsa.pub. If you do not have a public key, [follow this quick tutorial](https://git-scm.com/book/en/v2/Git-on-the-Server-Generating-Your-SSH-Public-Key).

3. log out and then SSH back into your VM. You will not need to enter a password unless you added a passphrase to your public key when you generated it.

### Further Secure SSH

* [Harden your server](http://askubuntu.com/questions/2271/how-to-harden-an-ssh-server)

### Manage SSH Connections

* [SSH Config File Setup](http://nerderati.com/2011/03/17/simplify-your-life-with-an-ssh-config-file/)

# Drupal

See the [Drupal Site Management](https://github.com/ejanus/dev3/wiki/Drupal-Site-Management) page

***

## Dev3 Links

* [Dev3 VM](https://drive.google.com/folderview?id=0By5M2IDLCaE7b2ItTnRVN2lNclU&usp=sharing)
* [Site management scripts](https://github.com/ejanus/dev3-scripts)
* [Default vhost files](https://github.com/ejanus/dev3-vhost-defaults)