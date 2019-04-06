Welcome to the guestbook wiki!
# script create database
## user table
CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT,
    username VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    password VARCHAR(255) NOT NULL,
    status TINYINT NOT NULL,
    PRIMARY KEY (id)
)  ENGINE=INNODB DEFAULT CHARSET=utf8;


## install data base 
INSERT INTO users (username, email, password,status)
VALUES ('admin', 'admin@admin.com', '$2y$12$/p4uJI6bssZMDL0S2HOZ..lmq2FZ/ZJzGY1bJ2St1XHqrPzoX2Bf2',1);
## message table
CREATE TABLE IF NOT EXISTS messages (
    id INT AUTO_INCREMENT,
    message TEXT NULL,
    start_date DATETIME,
    update_date DATETIME,
    author VARCHAR(255) NOT NULL,
    PRIMARY KEY (id)
)  ENGINE=INNODB DEFAULT CHARSET=utf8;