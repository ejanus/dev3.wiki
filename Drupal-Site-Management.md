# Create a Drupal Site

Creating a new site with Dev3 is simple:

## Drupal 7 - Minimum Installation

1. From anywhere you are, run the command:  
`make-site --project_name=yourprojectname --site_name="your site name"`
2. If you are not currently running as the super user you will be asked for your password
3. You will then be asked for the database password which, if you didn't change it will be "root"
4. Drupal will be downloaded and helpful aliases created. Note the Drupal password from the output.
5. On your Host Machine (the one running your Dev3 VM), edit your hosts file and add an entry for your site:  
`127.0.0.1 yourprojectname.dev3.com`
6. From your Host Machine, visit your site (the 8181 port assumes you have not modified your VM Settings):  
`yourprojectname.dev3.com:8181`  
7. make-site and prep-site both add helpful aliases for your site. However, in order to use them, you need to re-initialize your environment by running the following:  
`src-aliases && src-bashrc`

**The DB user/pass will be the project name and a random pass you can view from settings.php  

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

1. Add the site to /var/www/html/yoursitename
2. run `prep-site --project_name=sitefoldername`
3. Follow steps 5 onward from _Drupal 7 - Minimum Installation_ section above.

# Other

### Access Your Sites:
As a reminder, the default VM settings for Dev3 include port forwarding HTTP requests to your Dev3 VM if port 8181 is specified so you will need to access your project as such:  
`www.myproject.com:8181`  
You can change this with your machine Network Settings on VirtualBox if you'd like.

### Prep/Make Site Help
For further information on either prep-site or make-site commands use the --help option.  
`prep-site --help`  
`make-site --help`