Below are helpful aliases that come out of the box with your Dev3 VM. You can run these from anywhere on your Dev3 VM.

# General

* goto your sites folder (/var/www) and list it's contents  
`sites`
* goto sites available folder (/etc/apache2/sites-available) and list it's contents  
`sites-av`
* goto sites enabled folder (/etc/apache2/sites-enabled)  
`sites-en`
* goto apache logs (/var/log/apache2) and list it's contents  
`sites-log`
* goto apache configuration folder and list it's contents  
`sites-config`
* mysql log (/var/log/mysql) and list it's contents  
`mysql-log`
* Fix Drush if you get any weird permissions issues with it  
`fix-drush`
* Search for files containing a search string  
`lookfor yoursearchstring`
* Search for files containing a search string and show matching first 3 lines
`lookfor-show yoursearchstring`
* Get the size of a folder  
`fsize thefolder`
* Show all SSH aliases
`ssh-aliases`
* Sync the system time if you have been in suspended state for a while
`time-sync`
* Generate a MySQL Database password for use
`mysql-pass`

# Site Management

* Quickly jump to site folder  
`go-projectname`  
* Dump the site database to a backup file with a timestamp  
`dbdump-projectname`  
* Fix site permissions to Drupal defaults  
`fixp-projectname`  
* Drush  
`drush help`
* List all enabled modules
`drush-enabled`
* List all disabled modules
`drush-disabled`
* Generate a new pass using your Drupal installation salt
`drupal-pass`

# Drupal 

* `make-site --help`** - Make a new site  
* `prep-site --help`** - Get an existing site setup on Dev3
* `rm-site --help` - Remove all traces of an existing site (vhost, logs, alias, backups, etc)

_See Legend for notes on using the make-site and prep-site commands_

***


#### Legend

**make-site and prep-site both add helpful aliases for your site. However, after runing them, you need to re-initialize your environment by running the following:  
`src-aliases && src-bashrc`