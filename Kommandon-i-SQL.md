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


    update




    use DATABASENAME;
    show DATABASENAME;
    .