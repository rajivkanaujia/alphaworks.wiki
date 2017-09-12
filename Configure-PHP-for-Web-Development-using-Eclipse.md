# Getting Eclipse Ready for Ruby Development #
Ruby is shipped with MacOS. 

# Prerequisite #
You have configured Apache and validated PHP via instructions at [Configure Apache for Web Development](https://github.com/rajivkanaujia/alphaworks/wiki/Configure-Apache-for-Web-Development) 

# Enable debugging in PHP via Xdebug #
The debugger will be used for debugging PHP code when used in conjunction with Eclipse IDE

## Test PHP ##

```
    $ php -v
    PHP 5.5.36 (cli) (built: May 29 2016 01:07:06) 
    Copyright (c) 1997-2015 The PHP Group
    Zend Engine v2.5.0, Copyright (c) 1998-2015 Zend Technologies
```

## Find the location of php.ini file in use ##

```
    $ php -i | grep "php.ini"
    Configuration File (php.ini) Path => /etc
```

## Enable Debugging ##

Check if Xdebug already exists in the php extension directory / folder
       
```
    $ ls /usr/lib/php/extensions/
    no-debug-non-zts-20121212

```

If `/usr/lib/php/extensions/no-debug-non-zts-20121212/` folder is present it means you don’t have to worry about anything just open your php.ini and make some changes.

## Make changes to php.ini ##

Earlier step showed you how to find the location of php.ini by using command `$ php -i | grep "php.ini"`
    
```
    $ ls -lh /etc/php*
    -rw-r--r--  1 root  wheel    22K May 29 04:08 /etc/php-fpm.conf.default
    -r--r--r--  1 root  wheel    68K May 29 04:09 /etc/php.ini.default
    -r--r--r--  1 root  wheel    68K Sep 28 17:06 /etc/php.ini.default-5.2-previous
```

		
**Copy php.ini.default to php.ini**
    
```
    $ cd /etc
    $ sudo cp php.ini.default php.ini
```

**Edit php.ini**


```
    $ sudo nano php.ini
```

**At the end of the “Dynamic Extensions” section of the php.ini file, add following** 


```
    zend_extension=/usr/lib/php/extensions/no-debug-non-zts-20121212/xdebug.so
```

**At the end of php.ini**, add following
	

```
    [xdebug]
    xdebug.remote_enable=1
    xdebug.remote_handler=dbgp
    xdebug.remote_host=localhost
    xdebug.remote_port=9000
```

	
**Save the file**. Check to ensure the values are there

```
    $ cat php.ini | grep xdebug
    zend_extension=/usr/lib/php/extensions/no-debug-non-zts-20121212/xdebug.so
    [xdebug]
    xdebug.remote_enable=1
    xdebug.remote_handler=dbgp
    xdebug.remote_host=localhost
    xdebug.remote_port=9000
```

**Test if the debugger is configured**. Check for Xdebug

```
    $ php -v
    PHP 5.5.36 (cli) (built: May 29 2016 01:07:06) 
    Copyright (c) 1997-2015 The PHP Group
    Zend Engine v2.5.0, Copyright (c) 1998-2015 Zend Technologies
        with Xdebug v2.2.3, Copyright (c) 2002-2013, by Derick Rethans <-- See this
```

**Restart Apache**

```
    $ sudo apachectl restart 
```

**TEST** using inprivate mode or inprivate browsing -->  Visit http://localhost/~rajiv/phpinfo.php and check for following values. 

If the values are same as mentioned below, you have configured the debugger accurately. 

Don't forget to replace the localhost url with your actual URL (http://localhost/~<whoami>/phpinfo.php)


```
    xdebug.remote_enable     On         On
    xdebug.remote_handler    dbgp       dbgp
    xdebug.remote_host       localhost	localhost
    xdebug.remote_port       9000       9000
```

# Add PHP Development Tools (PDT) to Eclipse #

Go to Help --> Marketplace and search for PHP Development
## Install PDT ##

![php_001.png](https://bitbucket.org/repo/Lorr5e5/images/154876671-php_001.png)
		
## Configuring PHP installation in Eclipse ##

It is assumed that you have successfully configured Apache  to enable PHP development and installed PDT in Eclipse. 
Create a folder/directory `~/Sites/AlphaWorksPHP/` This is the location where all sample PHP code will be written/deployed. 

Open Eclipse Preference. 

Configure PHP Server  

Preference --> PHP --> Servers
	
![php_002.png](https://bitbucket.org/repo/Lorr5e5/images/2392130413-php_002.png)

Select the top one and click Edit. Update the "Document Root"
			
![php_003.png](https://bitbucket.org/repo/Lorr5e5/images/1665542653-php_003.png)

		
## Configure Debugger ##

Go to Debugger Tab. Select Xdebug and confirm the port. Click "Finish" button once done.

![php_004.png](https://bitbucket.org/repo/Lorr5e5/images/2463385736-php_004.png)
			
## Configure Path Mapping ##

Go to Path Mapping tab and select the location where sample PHP code will be written or deployed.
Click the Add button
Add right "Path in File System" and associated "Path on Server"
Click the OK button

![php_005.png](https://bitbucket.org/repo/Lorr5e5/images/902886497-php_005.png)

Click Finish button

![php_006.png](https://bitbucket.org/repo/Lorr5e5/images/2114010004-php_006.png)


## Check  Debug Configuration ##

Preference --> PHP --> Debug
Check Server Settings. Ensure right PHP Server is selected

![php_007.png](https://bitbucket.org/repo/Lorr5e5/images/3991234864-php_007.png)	
			
## Configure PHP Executable ##

Using Terminal, execute following command to find the location of PHP executable and php.ini
    
```
    $ which php
    /usr/bin/php

    $ php -i | grep "php.ini"
    Configuration File (php.ini) Path => /etc
    Loaded Configuration File => /etc/php.ini

```

Go to Eclipse Preference --> PHP --> PHP Executables 
Click Add button to add PHP executable 

![php_008.png](https://bitbucket.org/repo/Lorr5e5/images/1032468314-php_008.png)


Click Next button to review Debugger to be used

![php_009.png](https://bitbucket.org/repo/Lorr5e5/images/1222820053-php_009.png)

You can also use the Search button to find default PHP executable

![php_010.png](https://bitbucket.org/repo/Lorr5e5/images/2201430449-php_010.png)

Configure eclipse to use external browser
Go to Preference --> General --> Web Browser
Select Use external web browser and select the browser
Click OK to finish

![php_011.png](https://bitbucket.org/repo/Lorr5e5/images/1183781252-php_011.png)


# Next Steps #
In subsequent wikis, I will show how to use Eclipse to build and debug your first Hello World example in PHP

---
**Note**: If you like the instructions here, please refer it on your posts/documentation. Contact me if there are corrections needed.