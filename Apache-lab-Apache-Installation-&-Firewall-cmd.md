# Apache installation:
1. the first command to install apache: sudo yum install httpd
2. To start the HTTPd server by: sudo systemctl start httpd
3. To verify that the service is running with the command: sudo systemctl status httpd
4. To browse to the service by: http://your_server_ip

# Firewall-cmd
1. To add the HTTP and HTTP by: sudo firewall-cmd --permanent --add-service=http
2. To add the HTTP and HTTP by: sudo firewall-cmd --permanent --add-service=https
3. We need to put these in effect by: sudo firewall-cmd --reload
4. After adding these protocols we need to reload the HTTPd service: sudo systemctl reload httpd

# Adding the HTML page
1. first we need to go to html root: cd /var/www/html/
2. second we need to create a file called index by use vim or non: sudo vi index.html
3. add your html code: 
<html>
  <head>
    <title>Welcome to your service</title>
  </head>
  <body>
    <h1>Success! your webside is working</h1>
  </body>
</html>
4. After adding the html we need to reload the HTTPd service: sudo systemctl reload httpd


