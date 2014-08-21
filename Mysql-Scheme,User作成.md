* mysql -uroot
```
CREATE DATABASE taheebo_db CHARACTER SET utf8;
GRANT ALL ON taheebo_db.* to taheebo_user@localhost;
FLUSH PRIVILEGES;
SET PASSWORD FOR taheebo_user@localhost=PASSWORD('1qaz2wsx');
FLUSH PRIVILEGES;
```
* mysql -u taheebo_user -p1qaz2wsx taheebo_db