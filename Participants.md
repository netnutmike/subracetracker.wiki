## Description
This table holds the details of each Team.

## Field Descriptions
### uid
The unique record ID

### TeamID
The unique record id of the team.

### DiverName
The full name of the diver.


## Table Layout

    +-----------+-------------+------+-----+---------+----------------+
    | Field     | Type        | Null | Key | Default | Extra          |
    +-----------+-------------+------+-----+---------+----------------+
    | uid       | int(11)     | NO   | PRI | NULL    | auto_increment |
    | TeamID    | int(11)     | YES  |     | NULL    |                |
    | DiverName | varchar(50) | YES  |     | NULL    |                |
    | Status    | int(11)     | YES  |     | NULL    |                |
    +-----------+-------------+------+-----+---------+----------------+
    3 rows in set (0.00 sec)

## Creation Script

    create table Participants (uid int auto_increment, TeamID int, DiverName varchar(50), Status int, primary key(uid));