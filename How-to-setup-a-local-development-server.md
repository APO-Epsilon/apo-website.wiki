1. First you will need to install [XAMPP](https://www.apachefriends.org/index.html) on your computer.  This mimics a server on your computer. You put website files in the `Applications/XAMPP/htdocs/(whatever-you-name-a-folder)` folder (_on a mac_), and then you can view the website by opening your browser and typing `localhost/(whatever-you-name-a-folder)` in the address bar.  I named my folder "apo-website".

##Ignore everything below, because there is an easier way. I'll update later

2. You need to download the up to date [website files from github](https://github.com/APO-Epsilon/apo-website/archive/master.zip), unzip them, and place them in that folder.  ![Example folder structure](http://i.imgur.com/ewsI52y.png)  

3. Open XAMPP and start up apache and mysql. ![](http://i.imgur.com/aemfPiF.png)  

4. Go to [apoepsilon.org/phpmyadmin](www.apoepsilon.org/phpmyadmin) and log in with the proper credentials.  Click on apo on the left sidebar. ![](http://i.imgur.com/qUQXaot.png)  
Then go to the Export tab and click Go. ![](http://i.imgur.com/MzPMEue.png)

5. Go to `localhost` in your browser and click on phpmyadmin on the left sidebar.  ![](http://i.imgur.com/1KZ7vmP.png)  
Click on the Import tab and choose the apo.sql file then click Go.  ![](http://i.imgur.com/YW5In1Q.png)
That should import all of the database info to your local development server.  Now you need to configure your local files to connect to your local database.

