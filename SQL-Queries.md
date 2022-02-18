_NOTE: Syntax may be slightly different for each database._



Queries for table values

### List values for a specific column

```
select _COLUMN_NAME_ from _DATABASE_NAME_._TABLE_NAME_;
```

OR

```
use _DATABASE_NAME_;
select _COLUMN_NAME_ from _TABLE_NAME_;
```

***
## List values for a range of rows

```
select _COLUMN_NAMES_ from _DATABASE_NAME_._TABLE_NAME_ limit _START_, _NUM_ROWS_;
```

OR

after connecting to database (see each database for the connect command)
```
select _COLUMN_NAMES_ from _TABLE_NAME_ limit _START_, _NUM_ROWS_;
```

### Select and Sort

sort by id for subset (NOTE: where clause has to come before sorting)

```
select _COLUMN_NAMES_ from _TABLE_NAME_ where _WHERE_CLAUSE_ order by id;  
```

sort by id and list last N rows (NOTE: limit has to come after sorting)
```
select _COLUMN_NAMES_ from _TABLE_NAME_ order by id desc limit _NUM_ROWS_;  
```
NOTE: It starts one row after the _START_ value.  If you have O, it will list rows 21-25.




***
## Select with Where filter

### Filter with wildcard using LIKE

`%` is wildcard.  To force results to start with the query string, eliminate the first `%`

```
select _COLUMN_NAMES_ from _TABLE_NAME_ where _COLUMN_NAME_ like '%_QUERY_STRING_%';
```



### Get all that don't start with X using <> operator

```
select id, COL2 from users where substr(COL2,1,5) <> 'guest';
```



### Get all that have one of a set of values using IN

```
select id, COL2 from users where COL2 IN ('vulue1','value2','value3');
```



***
## Counting results

### Count all matching the query

```
select count(id) from TABLE_NAME;
```

### Count distinct values

```
select count(distinct COLUMN_NAME) from TABLE_NAME;
```



***
## Modifying values in tables

### Add a record

```
insert into TABLE_NAME (id, COL2, COL3) values(214,2,'three');
```



### Edit a record

```
replace into TABLE_NAME values(54,2,'new three');            # replaces entire record
update TABLE_NAME set COL_NAME = 'new three' where id = 54;  # where id = 54 limits update specific record
```



### Search and replace part of a value in a record's column

```
update TABLE_NAME set COLUMN_NAME = replace(COLUMN_NAME,'OLD_SUBSTRING', 'NEW_SUBSTRING') where id=35; 
```
_NOTE:  where id=35 limits update to specific record_




### Delete a record

```
delete from TABLE_NAME where id=897;
```



***
## Joins

### INNER

```
SELECT <select_list> FROM TableA A
  INNER JOIN TableB B
  ON A.Key = B.Key
```


### LEFT

```
SELECT <select_list> FROM TableA A
  LEFT JOIN TableB B
  ON A.Key = B.Key
```



### RIGHT

```
SELECT <select_list> FROM TableA A
  RIGHT JOIN TableB B
  ON A.Key = B.Key
```



### OUTER
```
SELECT <select_list> FROM TableA A
  FULL OUTER JOIN TableB B
  ON A.Key = B.Key
```



### JOIN 3 TABLES

```
SELECT <select_list> FROM TableA A
  JOIN TableB B ON A.Key = B.ForeignKey
  JOIN TableC C ON B.Key = C.ForeignKey
```







