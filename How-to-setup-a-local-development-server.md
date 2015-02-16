1. First you will need to install [XAMPP](https://www.apachefriends.org/index.html) on your computer.  This mimics a server on your computer. You put website files in the `Applications/XAMPP/htdocs/(whatever-folder)` folder (_on a mac_), and then you can view the website by opening your browser and typing `localhost/(whatever-folder)` in the address bar.

2. Install and open the Github app([Mac](https://mac.github.com/), [Windows](https://windows.github.com/)). Go to File>Clone Repository and select apo-website.  ![](http://i.imgur.com/jatRQ1I.png)  
Then choose Applications/XAMPP/htdocs as where to clone, and hit the clone button.  ![](http://i.imgur.com/kJY2wQG.png)  

3. Once that finishes open XAMPP and start up apache and mysql. ![](http://i.imgur.com/aemfPiF.png)  Now you should be able to open your browser and type `localhost/apo-website` in the address bar.  You should now have the apo-website repository locally on your computer! ![](http://i.imgur.com/neOJVM6.jpg)  
Now you can make changes locally and test them out in your browser with localhost/apo-website, and once you are satisfied with a change you can open the Github app and sync them to the server!  Just make sure to add a descriptive commit when making a change.

###Ignore everything below, this was how to set up a development server when hosted on truman's server.

1. You need to download the up to date [website files from github](https://github.com/APO-Epsilon/apo-website/archive/master.zip), unzip them, and place them in that folder.  ![Example folder structure](http://i.imgur.com/ewsI52y.png)  

2. Open XAMPP and start up apache and mysql. ![](http://i.imgur.com/aemfPiF.png)  

3. Go to [mysql.truman.edu](mysql.truman.edu) and log in with the proper credentials.  (you need to either be on Truman's campus internet to connect, or connect through Truman's VPN).  Click on apo on the left sidebar. ![](http://i.imgur.com/qUQXaot.png)  
Then go to the Export tab and click Go. ![](http://i.imgur.com/MzPMEue.png)

4. Go to `localhost` in your browser and click on phpmyadmin on the left sidebar.  ![](http://i.imgur.com/1KZ7vmP.png)  
Click on the Import tab and choose the apo.sql file then click Go.  ![](http://i.imgur.com/YW5In1Q.png)
That should import all of the database info to your local development server.  Now you need to configure your local files(mysql_access.php) to connect to your local database(localhost).
