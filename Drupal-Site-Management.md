# Create a Drupal Site

Creating a new site with Dev3 is simple:

## Drupal 7 - Minimum Installation

1. From anywhere you are, run the command:  
`make-site --project_name=yourprojectname --site_name="your site name"`
1. If you are not currently running as the super user you will be asked for your password
1. Drupal will be downloaded and helpful aliases created. Note the Drupal user name and password from the output. 
1. On your Host Machine (the one running your Dev3 VM), edit your hosts file and add an entry for your site:  
`127.0.0.1 yourprojectname.dev3.com`
1. From your Host Machine, visit your site (the 8181 port assumes you have not modified your VM Settings):  
`yourprojectname.dev3.com:8181`  
1. make-site and prep-site both add helpful aliases for your site. However, in order to use them, you need to re-initialize your environment by running the following:  
`src-aliases && src-bashrc`

**The DB user/pass are available from settings.php  

Done!

## Drupal 7 - Loaded Installation

This installation can be configured in the ~/scripts/make-site.sh script. It is a configuration that adds lots of useful and common modules and plugins I personally use for many Drupal projects.

* Superfish & JS Plugins
* Pathauto
* Bean Block
* Libraries
* Devel
* Block Class
* Views / Views UI
* Features
* metatag
* jQuery Update
* Fences

Disables typically unused modules such as:

* Color
* Comment
* Dashboard
* Overlay

1. From anywhere you are, run the command:  
`make-site --project_name=yourprojectname --site_name="your site name" --quick_install=n`
2. Follow the same instructions from 2 onward in the basic installation steps above.

Done! 

# Setup an Existing Site

If you are brining down a site to work on or you setup a site manually:

1. Add the site to /var/www/html/
2. run `prep-site --project_name=sitefoldername` to add hosts, vhosts, aliases and other for your site.
3. Follow steps 5 onward from _Drupal 7 - Minimum Installation_ section above.

# Remove your site from the system

If you would like to clean up space or remove all everything for a site simply run:

`rm-site --project_name=sitefoldername`

# Access Your Sites:
As a reminder, the default VM settings for Dev3 include port forwarding HTTP requests to your Dev3 VM if port 8181 is specified so you will need to access your project as such:  
`mysite.dev3.com:8181`  
You can change this with your machine Network Settings on VirtualBox if you'd like.

### Prep/Make Site Help
For further information on either prep-site or make-site commands use the --help option.  
`prep-site --help`  
`make-site --help`