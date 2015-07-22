* * *

_Note:_  
The installation of the OF-Patch GUI is not required.  

##Install OF-Patch GUI  

    cd /tmp  
    git clone https://github.com/okinawaopenlabs/of-patch-gui.git  
    sudo cp -rp  /tmp/of-patch-gui/ofc/ /var/www/html  

####Modify config file

`sudo vi /var/www/html/ofc/ryu/ctrl/ofp/common/Definition.js`  

Edit as follows:  

    var OFPM_URL = "http://<of-patch_manager_address>:18080/ofpm";  

Note:  
*\<of-patch_manager_address\>* depends on the environment.

####Operation check

In your web browser, go to "*http://\<of-patch_manager_address\>*".  

_Note:_  
*\<of-patch_manager_address\>* depends on the environment.  

Open the console log screen[*(How to open the console log window)*](https://developer.chrome.com/devtools/docs/console),   
and check the following message is output:  

    OF-PATCH :DEBUG  : OF-Patch GUI VERSION = x.x.x  

_Note:_  
* **x.x.x** is current OF-Patch GUI version.  