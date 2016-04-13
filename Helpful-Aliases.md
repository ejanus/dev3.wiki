Below are helpful aliases that come out of the box with your Dev3 VM. You can run these from anywhere on your Dev2 VM.

# General

* goto your sites folder (/var/www/html) and list it's contents  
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
* Get the size of a folder  
`fsize thefolder` 

# Site Management

* Quickly jump to site folder  
`go-projectname`  
* Dump the site database to a backup file with a timestamp  
`dbdump-projectname`  
* Fix site permissions to Drupal defaults  
`fixp-projectname`  
* Drush  
`drush help`

# Drupal 

* Make a new site  
`make-site --help`**
* Get an existing site setup on Dev3
`prep-site --help`**

_See Legend for notes on using the make-site and prep-site commands_

***


#### Legend

**make-site and prep-site both add helpful aliases for your site. However, after runing them, you need to re-initialize your environment by running the following:  
`src-aliases && src-bashrc`