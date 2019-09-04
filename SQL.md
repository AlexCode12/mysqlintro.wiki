# Kommandon
Kom ihåg att starta upp/om servicen med detta:

    sudo service mysql restart

## Skapa en ny user: 

    grant all priviliges to *.* to 'username'@'localhost' identified by 'password'

## Ny databas

    create database namn;

I en databas är strukturen på detta vis:

Databas -> Tables -> Data strukturerat i Columns och Rows. 

För att göra en ny table, gör så här:
     
     create table TABLENAME (id int unsigned auto_increment, primary key (id)) engine=innodb;
     alter table TABLENAME add FIELDNAME varchar(255) not null;
     describe TABLENAME;

## Frågor:

    use database
    crate database / table NAME
    show database / table NAME
    describe table
    insert into TABLENAME (fält) values (värden)
    select fält (*) from TABLENAME;

## Twitter-kopia:

Denna gjordes så här:

Vi börjar med att skapa ett ID och en body, där bodyn innehåller en sträng på 140 tecken. Se kod:

    create table tweet (id int unsigned auto_increment, body varchar (140) not null, primary key(id)) engine=innodb;

Därefter, skapade jag två timestamps. En som säger när tweeten skapades, och en när den uppdaterades. Se kod:

    alter table tweet add created at timestamp NULL, add updated_at timestamp NULL;

Sedan måste det vara en som har skrivit tweeten, så vi lägger till en Author. 

    alter table tweet add author varchar(100) not null;