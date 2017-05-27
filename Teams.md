## Description
This table holds the details of each Team.

## Field Descriptions
### uid
The unique record ID

### TeamName
This field will hold the name of the team as displayed in the team name areas.

### SchoolName
This is the name of the school or organization that is represented by this team.

### SubName
This is the name of the submarine.


## Table Layout

    +------------+-------------+------+-----+---------+----------------+
    | Field      | Type        | Null | Key | Default | Extra          |
    +------------+-------------+------+-----+---------+----------------+
    | uid        | int(11)     | NO   | PRI | NULL    | auto_increment |
    | TeamName   | varchar(50) | YES  |     | NULL    |                |
    | SchoolName | varchar(50) | YES  |     | NULL    |                |
    | SubName    | varchar(50) | YES  |     | NULL    |                |
    +------------+-------------+------+-----+---------+----------------+
    4 rows in set (0.00 sec)

## Creation Script

    create table Teams (uid int auto_increment, TeamName varchar(50), SchoolName varchar(50), SubName varchar(50), primary key(uid));