### Follow Redirects

```
curl -L <URL>
curl -L <URL> --max-redirs <num>
```

To print the final URL, add `-w '%{url_effective}'`...

```
curl "<URL>" -s -L -I -o /dev/null -w '%{url_effective}'
```
where
* -o output to /dev/null
* -I don't download
* -w '%{url_effective}' - print final URL


