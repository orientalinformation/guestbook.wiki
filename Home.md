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

## message table
CREATE TABLE IF NOT EXISTS messages (
    id INT AUTO_INCREMENT,
    message TEXT NULL,
    start_date DATE,
    update_date DATE,
    author VARCHAR(255) NOT NULL,
    PRIMARY KEY (id)
)  ENGINE=INNODB DEFAULT CHARSET=utf8;