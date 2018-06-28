# Create a new whitelist
    CREATE TABLE dictionary_name (
        entity varchar(255) NOT NULL,
        lemma varchar(255) NOT NULL,
        link varchar(255) NOT NULL,
        tag varchar(255) NOT NULL
    );

# Importing CSV files
    LOAD DATA LOCAL INFILE 'file.csv' INTO TABLE t1 
    FIELDS TERMINATED BY ',' LINES TERMINATED BY '\n'  
    (@col1,@col2,@col3,@col4) 
    set entity=@col1,lemma=@col1,link=@col3,tag=@col2;

# Commands as a single line
    CREATE TABLE dictionary_name (entity varchar(255) NOT NULL, lemma varchar(255) NOT NULL, link varchar(255) NOT NULL, tag varchar(255) NOT NULL);
    LOAD DATA LOCAL INFILE 'file.csv' INTO TABLE t1 FIELDS TERMINATED BY ',' LINES TERMINATED BY '\n' (@col1,@col2,@col3,@col4) set entity=@col1,lemma=@col1,link=@col3,tag=@col2;
