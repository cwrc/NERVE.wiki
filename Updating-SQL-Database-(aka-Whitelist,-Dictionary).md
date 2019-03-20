# Create a new whitelist
    CREATE TABLE dictionary_name (
        entity varchar(255) NOT NULL,
        lemma varchar(128) NOT NULL,
        link varchar(255) NOT NULL,
        tag varchar(16) NOT NULL,
        source varchar(16) NOT NULL,
        constraint pk primary key(lemma, tag, source)
    );
    CREATE INDEX iEntity ON dictionary_name (entity);

# Importing CSV files
    LOAD DATA LOCAL INFILE 'file.csv' INTO TABLE t1 
    FIELDS TERMINATED BY ',' LINES TERMINATED BY '\n'  
    (@col1,@col2,@col3,@col4) 
    set entity=@col1,lemma=@col1,link=@col3,tag=@col2;

If a file contains commas in any of the values, then save as a tab deliminated file and switch ',' to '\t'.

# dictionary list
create table dictionaries (name VARCHAR(64));
insert into dictionaries (dictionary_name);

# Other helpfull mysql commands
### Rename a table
     rename table name_before to name_after;

# Commands as a single line
    CREATE TABLE dictionary_name (entity varchar(255) NOT NULL, lemma varchar(255) NOT NULL, link varchar(255) NOT NULL, tag varchar(255) NOT NULL);
    LOAD DATA LOCAL INFILE 'file.csv' INTO TABLE t1 FIELDS TERMINATED BY ',' LINES TERMINATED BY '\n' (@col1,@col2,@col3,@col4) set entity=@col1,lemma=@col1,link=@col3,tag=@col2;
