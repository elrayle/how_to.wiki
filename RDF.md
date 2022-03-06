### Resources
* N-Triples ([wikipedia](http://en.wikipedia.org/wiki/N-Triples))
* N3 ([wikipedia](http://en.wikipedia.org/wiki/Notation3))
* Turtle [wikipedia](http://en.wikipedia.org/wiki/Turtle_(syntax))

### Tricks

What does `a` mean in Turtle?

`a` is a shortcut for `<rdf:type>`

```
:item10245 a <http://www.example.com/terms/Tent>;
```

is the same as

```
:item10245 <rdf:type> <http://www.example.com/terms/Tent>;
```
 

 