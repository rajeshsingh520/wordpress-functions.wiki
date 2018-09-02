### To make localhost work on LAN or Wifi network:
Edit .htaccess file in www folder and comment out
#Order Deny, Allow
#Deny from all
#Allow from 127.0.0.1

This will enable the localhost on the Lan, now we can access localhost on mobile through IP (LAN IP of pc)

### To make Wordpress work on Lan:
add 
define('WP_SITEURL','http://192.168.0.3/folder-name');
define('WP_HOME','http://192.168.0.3/folder-name');
at very top of the wp-config.php

Apart from this install "Relative URL" a WordPress plugin only for the development

### To make localhost online:
install ngrok from https://ngrok.com/