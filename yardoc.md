Reference:

* [installation](https://rubydoc.info/gems/yard/file/README.md)
* [guides](https://yardoc.org/guides/index.html)
* [tags](https://rubydoc.info/gems/yard/file/docs/Tags.md#List_of_Available_Tags)
* [cheatsheet](https://gist.github.com/chetan/1827484)


### Install
```
$ gem install yard
$ gem install redcarpet
```
_NOTE: Install of redcarpet may not be required.  Yard now comes with several parsers preinstalled._

### To run...

**Run for all files**
```
$ bundle exec yard doc
$ bundle exec yard doc -m markdown
```
_NOTE: -m markdown  generates docs using GitHub style markdown.  The default is RDoc._

**Run for directory**
```
$ bundle exec yard doc app
$ bundle exec yard doc -m markdown app
```

**Run for a file**
```
$ bundle exec yard doc app/models/my_model.rb
$ bundle exec yard doc -m markdown app/models/my_model.rb
```

### @see examples
```
@see Class::Name
@see Class::Name#method_name
@see https://a.link/ text to display
```

