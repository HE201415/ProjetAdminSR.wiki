sudo docker run --name b2b -e MYSQL_ROOT_PASSWORD=7410 -d -p 3306:3306 mysql:latest

docker run --name app-container-name --link b2b:mysql -d app-that-uses-mysql

sudo docker exec -it <container_id /bin/bash

mysql -u root -p

create database prods

use prods

create table produit (id varchar(2), nom varchar(100), prix int, stock int);

insert into produit (id, nom, prix, stock) values("01", "OakToy", 14, 30),("02", "BirchToy", 9, 25),("03", "PineToy", 19, 15);

CREATE USER 'juhani2'@'localhost' IDENTIFIED BY 'ephec';

GRANT ALL PRIVILEGES ON *.* TO 'juhani2'@'localhost'

mysql> CREATE USER 'juhani2'@'localhost' IDENTIFIED BY 'ephec';

mysql> GRANT ALL PRIVILEGES ON *.* TO 'juhani2'@'localhost'

->     WITH GRANT OPTION;

mysql> CREATE USER 'juhani2'@'%' IDENTIFIED BY 'ephec';

mysql> GRANT ALL PRIVILEGES ON *.* TO 'juhani2'@'%'

->     WITH GRANT OPTION;
