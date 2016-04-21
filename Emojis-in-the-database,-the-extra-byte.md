# Why use emojis

cause they're cool

## How are emojis represented

as part of the utf8 charset, they occupy the 4th byte range

## What's the problem?

by default mysql's utf8 charset is 3byte (max) long. the 4th byte is available in the utf8mb4 variable length charset or the utf32 fixed charset

## but what's really the problem?

utf8mb4 is avaiable after mysql 5.5.3 and need to be configured accordingly on the DB level

## if you're still considering to do this, please remember:
indeces have to take length*4 for utf8mb4 columns (the max bytes possible for the field), which sometimes may go over the 1000 bytes max index size. in such cases you can either reduce the field length or make a partitial index e.g. `CREATE INDEX _IndName ON tbl (longField(200));`

# N.B. before doing anything, make a backup!

# how to make it in NoJPA

- set your db/table/column charset to utf8mb4
```
ALTER TABLE tbl MODIFY col VARCHAR(XYZ) CHARACTER SET utf8mb4;
```

or 

```
ALTER TABLE tbl CONVERT TO CHARACTER SET utf8mb4; 
```

or http://dev.mysql.com/doc/refman/5.7/en/charset-database.html

- utf8mb4 need to be the connection charset, which is hard to setup on the connector/j url string in `NoJPA.properties` so we've to update mysql's config in `my.cnf` with:
```
[client]
default-character-set = utf8mb4

[mysqld]
character_set_server=utf8mb4

[mysql]
default-character-set = utf8mb4
```

## Congrats! 😄 
now you can do:
```
MyModel myModel = ModelObjectService.create(MyModel.class);
myModel.text("a string with a 😄");
ModelObjectService.save(myModel);
```

# N.B. before doing anything, make a backup!


### P.S.
there's a very nice github project: https://github.com/vdurmont/emoji-java that can filter the special emojis to aliases:

```
EmojiParser.parseToAliases("a string with a 😄"); 
// a string with a :smile:
```