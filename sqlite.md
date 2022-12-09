## Sqlite CLI

Start CLI:
```
sqlite3 _DBNAME_.sqlite
```

Exit CLI:
```
<CTRL><D>
```

## Browser Viewer 

(no longer seem to have this installed)

_NOTE: Chrome has a viewer built in.  Drag the *.sqlite file into an empty browser window and it will automatically open the viewer._


## Queries specific to Sqlite

See also: [SQL Queries](https://github.com/elrayle/how_to/wiki/SQL-Queries)

### Count number of rows in each table

Execute the following in the terminal to get a count of row in the test database.
```
echo "SELECT 'SELECT count(*), \"' || name || '\" FROM ' || name || ';'  FROM sqlite_master WHERE type = 'table';" | sqlite3 -readonly "test.sqlite3" | sqlite3 -readonly "test.sqlite3"
```



Execute the following in the terminal to get a count of row in the application database.
```
echo "SELECT 'SELECT count(*), \"' || name || '\" FROM ' || name || ';'  FROM sqlite_master WHERE type = 'table';" | sqlite3 -readonly "development.sqlite3" | sqlite3 -readonly "development.sqlite3"
```







