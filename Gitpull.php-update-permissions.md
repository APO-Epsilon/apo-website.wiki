If you update the server and the gitpull.php stops working because of a permission denied error, try running 
`sudo chown -R apache:apache .`
on the server to fix it.  Worked for me.