// // // // // // // // // // // // // // // // // // // // // // // // // // // //
Apache et web
// // // // // // // // // // // // // // // // // // // // // // // // // // // //

apt-get install apache2

mkdir /var/www/eerola
mkdir /var/www/intranet
mkdir /var/www/b2b
chmod -R 755 /var/www

//https://github.com/HE201415/ProjetAdminSR/blob/master/html/www.eerola.ephec-ti.be
vi /var/www/eerola/index.html
<html>
  <head>
    <title>Test!</title>
    <style>
    body {
    background-color: lightblue;
    }
    h1 {
    font-family: "Times New Roman", Times, serif;
    font-size:250%;
    color: green;
    }
  </style>
  </head>
  <body>
   <h1>Projet de Juhani Eerola</h1>
  </body>
</html>

//https://github.com/HE201415/ProjetAdminSR/blob/master/html/www.eerola.ephec-ti.be
vi /var/www/intranet/index.html
<html>
  <head>
    <title>Test intranet!</title>
  </head>
  <body>
   <h1>Test intranet working</h1>
  </body>
</html>
//https://github.com/HE201415/ProjetAdminSR/blob/master/html/www.eerola.ephec-ti.be
vi /var/www/b2b/index.html
<html>
  <head>
    <title>Test b2b!</title>
  </head>
  <body>
   <h1>Test b2b working</h1>
  </body>
</html>

//https://github.com/HE201415/ProjetAdminSR/blob/master/apache/sites-available/www.eerola.ephec-ti.be
//cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/eerola.ephec-ti.be.conf
vi /etc/apache2/sites-available/eerola.ephec-ti.be.conf
<VirtualHost *:80>
      ServerAdmin HE201415@students.ephec.be
      ServerName www.eerola.ephec-ti.be
      DocumentRoot /var/www/eerola
      <Directory /var/www/eerola/>
              Options Indexes FollowSymLinks MultiViews
              AllowOverride None
              Order allow,deny
              allow from all
      </Directory>
</VirtualHost>
//https://github.com/HE201415/ProjetAdminSR/blob/master/apache/sites-available/intranet.eerola.ephec-ti.be
//cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/intranet.eerola.ephec-ti.be.conf
vi /etc/apache2/sites-available/intranet.eerola.ephec-ti.be.conf
<VirtualHost *:80>
      ServerAdmin HE201415@students.ephec.be
      ServerName intranet.eerola.ephec-ti.be
      DocumentRoot /var/www/intranet
      <Directory /var/www/intranet/>
              Options Indexes FollowSymLinks MultiViews
	      AllowOverride All
	      Order deny,allow
	      Deny from all
	      Allow from 149.202.63.164
      </Directory>
</VirtualHost>
//https://github.com/HE201415/ProjetAdminSR/blob/master/apache/sites-available/b2b.eerola.ephec-ti.be
//cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/eerola.ephec-ti.be.conf
vi /etc/apache2/sites-available/b2b.eerola.ephec-ti.be.conf
<VirtualHost *:80>
      ServerAdmin HE201415@students.ephec.be
      ServerName b2b.eerola.ephec-ti.be
      DocumentRoot /var/www/b2b
      <Directory /var/www/b2b/>
              Options Indexes FollowSymLinks MultiViews
              AllowOverride None
              Order allow,deny
              allow from all
      </Directory>
</VirtualHost>

a2ensite eerola.ephec-ti.be.conf  //sites-avail -> sites-enab
a2ensite intranet.eerola.ephec-ti.be
a2ensite b2b.eerola.ephec-ti.be
service apache2 restart

// test curl www.eerola.ephec-ti.be avec vi /etc/hosts 79.137.39.23 www.eerola.ephec-ti.be
// C'est BON!