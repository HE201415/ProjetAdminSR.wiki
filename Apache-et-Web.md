apt-get install apache2

mkdir /var/www/wt18
mkdir /var/www/intranet
mkdir /var/www/b2b
chmod -R 755 /var/www


vi /var/www/wt18/index.html
>     <html>
>     <head>
> 		<meta charset="utf-8">
> 		<title>WoodyToys groupe 18</title>
> 		<style>
> 			html {
> 				background-color: #663300;
> 			}
> 			h1, h2, h3 {
> 				text-align: center;
> 				color: white;
> 				font-family: Brush Script Std, Brush Script MT, cursive;
> 				font-size: 8em;
> 			}
> 			h2 {
> 				font-size: 6em;
> 			}
> 			h3 {
> 				font-size: 4em;
> 			}
> 		</style>
> 	</head>
> 	<body>
> 		`<h1>WoodyToys</h1>`
> 		`<h2>Finest Craftmanship<br>Since 1974</h2>`
> 	
> 
>     </body>
> 	<footer>
> 	    `<h3>Contact us at mail.wt18.ephec-ti.be!</h3>`
> 	</footer>
> </html>


vi /var/www/intranet/index.html
>     <html>
>   <head>
>     <title>Test intranet!</title>
>   </head>
>   <body>
>    <h1>Employees Only!</h1>
>   </body>
> </html>


vi /var/www/b2b/index.html
> <html>
>   <head>
>     <title>Test b2b!</title>
>   </head>
>   <body>
>    <h1>Test b2b working</h1>
>   </body>
> </html>


vi /etc/apache2/sites-available/wt18.ephec-ti.be.conf
<VirtualHost *:80>
      ServerAdmin HE201415@students.ephec.be
      ServerName www.wt18.ephec-ti.be
      DocumentRoot /var/www/wt18
      <Directory /var/www/wt18/>
              Options Indexes FollowSymLinks MultiViews
              AllowOverride None
              Order allow,deny
              allow from all
      </Directory>
</VirtualHost>


vi /etc/apache2/sites-available/intranet.wt18.ephec-ti.be.conf
<VirtualHost *:80>
      ServerAdmin HE201415@students.ephec.be
      ServerName intranet.wt18.ephec-ti.be
      DocumentRoot /var/www/intranet
      <Directory /var/www/intranet/>
              Options Indexes FollowSymLinks MultiViews
	      AllowOverride All
	      Order deny,allow
	      Deny from all
	      Allow from 79.137.39.23
      </Directory>
</VirtualHost>


vi /etc/apache2/sites-available/b2b.wt18.ephec-ti.be.conf
<VirtualHost *:80>
      ServerAdmin HE201415@students.ephec.be
      ServerName b2b.wt18.ephec-ti.be
      DocumentRoot /var/www/b2b
      <Directory /var/www/b2b/>
              Options Indexes FollowSymLinks MultiViews
              AllowOverride None
              Order allow,deny
              allow from all
      </Directory>
</VirtualHost>


a2ensite wt18.ephec-ti.be.conf  //sites-avail -> sites-enab
a2ensite intranet.wt18.ephec-ti.be
a2ensite b2b.wt18.ephec-ti.be
service apache2 restart

