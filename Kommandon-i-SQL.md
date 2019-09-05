Följande är kommandon som används i mySQL.

För att skapa en tabell, kör följande kommando:

    create table TABLENAME (id int unsigned auto_increment, primary_key (id)) engine=innodb;

För att byta till en annan tabell, kör detta:

    alter table TABLENAME;

För att visa all information som finns i tabellen, kör detta;

    select * from TABLENAME;

För att lägga till något i tabellen, kör detta:

    insert into TABLENAME (kolumn) values (value);

För att visa strukturen på tabellen, kör följande kommando:

    describe TABLENAME; 

För att uppdatera information i tabellen (på ett visst fält), kör detta;

    update TABLENAME set COLUMN = x where COLUMN = x;


För att använda en specifik databas, kör detta:

    use DATABASENAME;

För att visa vilka databaser som finns, kör detta;

    show DATABASES;

För att skapa en ny databas, kör detta:

    create database DATABASENAME;

    .