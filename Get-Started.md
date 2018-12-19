Get Started
---
### localhost
1. Edit the config.php inside folder "reSlim-ui-boilerplate/src/app"<br>
    $config['title'] = 'reSlim UI';<br>
    $config['keyword'] = 'Backend, Rest, API, UI';<br>
    $config['description'] = 'Make your project reSlim with use restful api. reSlim is based on Slim3';<br>
    $config['email'] = 'your default email address';<br>
    $config['basepath'] = 'url location of base path of this app'; //it should be http://localhost:1337/reSlim-ui-boilerplate/src/app<br>
    $config['homepath'] = 'url location of home path of this app'; //it should be http://localhost:1337/reSlim-ui-boilerplate/src/app<br>
    $config['assetspath'] = 'url location of assets path of this app'; //it should be http://localhost:1337/reSlim-ui-boilerplate/src/assets<br>
    $config['homepath'] = 'url location of front path';<br>
    $config['api'] = 'url location of base path of reslim rest api';<br>
    $config['apikey'] = 'your api key, you can leave this blank and fill this later';<br><br>
    That is enough, you can set it later from admin panel
3. Visit yourserver/reSlim-ui-boilerplate/src/app<br>
    For my case is http://localhost:1337/reSlim-ui-boilerplate/src/app
4. You can login with default superuser account:<br>
    Username : reslim<br>
    Password : reslim
5. All is done

### Upload to online server
1. Go to **reSlim-ui-boilerplate/src**
2. Upload the **app** and **assets** folder to your server online
3. The **assets** folder is very big, if you don't want to upload the **assets** then you can use the DNS version >> **https://cdn.jsdelivr.net/gh/aalfiann/reSlim-ui-boilerplate@master/src/assets**  
Just edit the config.php and find $config['assetspath'].  
Example:  
$config['assetspath'] = "https://cdn.jsdelivr.net/gh/aalfiann/reSlim-ui-boilerplate@master/src/assets";
4. You can login with default superuser account:  
    Username : reslim  
    Password : reslim
5. All is done