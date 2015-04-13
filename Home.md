**OC-Big** is an open source software extension for the electronic data capture system OpenClinica (https://www.openclinica.com/) and has been developed at the Department of Medical Informatics, Uniklinik RWTH Aachen, Germany. OC-Big aims at enriching OpenClinica by a new module for convenient and context-related data integration of large volume files into electronic case report forms (eCRFs). OC-Big is developed using JavaScript (JQuery) and PHP, and is based on other open source projects, namely jQuery File Upload ([http://blueimp.github.io/jQuery-File-Upload/](http://blueimp.github.io/jQuery-File-Upload/)) and zip.js ([http://gildas-lormeau.github.io/zip.js/](http://gildas-lormeau.github.io/zip.js/)).

![Screen 1](https://community.openclinica.com/sites/fileuploads/akaza/cms-community/contribprojects/screenshot/20641/oc_db_1.png)

![Screen 2](https://community.openclinica.com/sites/fileuploads/akaza/cms-community/contribprojects/screenshot/20641/oc-db_1.png)


# Features
 * Upload of large volume date (only limited by server’s storage space)
 * Chunking of data files into multiple parts to exceed browser’s upload limit of 4 GB
 * Support of multiple selection of files and queue processing
 * User-friendly drag & drop support
 * Data storage with unique filenames including study, event and subject context
 * Automatic compression and decompression for transfer (optional)
 * Not affected by !OpenClinica’s session timeout
 * Easy to integrate in and configure through eCRFs

# Installation Guide

## System Requirements
The following system requirements represent the system configuration of our server. In general, it should also work with similar components.

 * Web server (e.g. Debian GNU/Linux 6.0)
 * OpenClinica 3.1.2 with requirements, e.g. PostreSQL, Tomcat (probably newer OpenClinica versions also working, but not tested yet)
 * Apache 2
 * PHP 5 (with PECL Zip 1.10.2)
 * Apache Tomcat Connector (mod_jk)
 * Web browser, tested with Firefox >19 and Google Chrome >26 (Last tested: Firefox 34.0.5, Chrome 39.0.2171.95m)

## Installation
### 1. Install !OpenClinica

If not already done, install OpenClinica with all requirements. Installation guides for Linux/Windows can be found [here](https://docs.openclinica.com/installation). The following manual is based on a Linux (Debian) installation of !OpenClinica.

### 2. Install Apache

Pointing the web browser to [http://localhost/](http://localhost/) takes us to the default apache page confirming that apache has been installed. If not, the command 

`aptitude install apache2`

will catch apache2 from the debian packages and install it. 

### 3. Install Apache Tomcat Connector

Apache has to communicate with Tomcat. For this, the Apache Tomcat Connector has to be installed and its _jk.conf_ file edited. A manual can be found [here](http://tomcat.apache.org/connectors-doc/).

### 4. Install PHP

PHP5 is required for OC-Big to process transferred files on server side. This can be installed along with the php apache module by

`aptitude install php5 libapache2-mod-php5`

After this, a server restart must be done

`/etc/init.d/apache2 restart`

### 5. Install PHP Zip Extension

Zip functionality is not usually enabled with standard php installations. To check if the zip functionality is enabled, the _phpinfo()_ function can be used. PHP's zip functionality has to be enabled by 

 # compiling php with the _--enable-zip_ option OR 
 # install it via PECL, e.g. install PECL, modify the _php.ini_ file and uncomment zip.so. 

### 6. Extract oc-big-111.zip to a temporary folder

The zip file contains the directories
 * bin: PHP modules
 * css: Cascading Style Sheets (CSS) files for design
 * images: Images used in user interface
 * js: Used Javascript libraries
 * lib: Original source code of used projects and libraries
 * openclinica: !OpenClinica files including _OC-Big.xls_ as demo eCRF
 * server: Server side PHP code to process transferred files
 * templates: HTML templates for client side


### 7. Copy contents on server

Copy the complete content of oc-big-111.zip into a folder in your Apache's default document root directory (e.g /var/www/oc-big-111/).

### 8. Configure mod_jk

Add your oc-big-111 folder to the _jk.conf_ file of mod_jk with the following statement:

`JkUnMount /oc-big-111/* ajp13_worker`

After this, restart apache again:

`/etc/init.d/apache2 restart` 

### 8. Set folder permissions

In the directories /server/php/ and /mnt/data/openclinica/ the transferred files are stored, so these directories need write permissions (777).

### 9. Copy Pop-Up call script into your OpenClinica Tomcat folder

The script /openclinica/showImageUpload.js has to be copied into your OpenClinica Tomcat folder. After a backup, create a folder (e.g. /javascripts/) inside the OpenClinica webapp folder and copy the script file here. This script has to be available inside Tomcat, because it is called from OpenClinica itself.

### 10. Customize eCRF

Open the /openclinica/OC-Big.xls sample eCRF and modify it. Here a sample integration for image upload into the eCRF is already available. An overview of the parameters, which can be generally set in the eCRF is given below.

### 11. Install eCRF

Install the eCRF as usual in OpenClinica.

### 12. Ready!

## Settings
OC-Big can be configured directly in the eCRF by modification of the upload button tag. In the sample eCRF it is as follows:

`<span class="uploadButton" widthQ="240px" fileType="png" fileCount="1" imgWidth="240px" imgFloat="right" imgDefault="/openclinica/crfImages/default.png" apacheBD="oc-big-111" savePath="//mnt/data/openclinica/"  token="test1234!"/>`

You can modify the following parameters to adapt OC-Big to your needs:

 * **fileType:** Allowed file types for upload. Multiple types can be seperated by comma (e.g. jpg, png). *Note:* On changing this you currently also have to adapt the _content-type_ in the _download.php_ file to get downloads working as well.
 * **fileCount:** Maximum number of allows files.  
 * **imgDefault:** Location of default image showed in the eCRF beside of the OC-Big button.
 * **apacheBD:** Name of the OC-Big instance, which is used. If your OC-Big code is in a folder named "oc-big-111" (as described in the manual), "oc-big-111" has to be set here.
 * **savePath:** Path where transferred files are finally stored. *Note:* On changing this you currently also have to adapt the _savePath_ in _settings.php_ and (perhaps) the extraction of the filenames in _download.php_.
 * **token:** Token to avoid calls of OC-Big from outside the eCRF. The token value in the eCRF and in _settings.php_ have to be the same. The longer this value, the lower the risk of unwanted OC-Big calls from outside. *Note:* Please change the token value before integration. 

