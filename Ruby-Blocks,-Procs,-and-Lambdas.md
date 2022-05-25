**References:**

* [What Is the Difference Between a Block, a Proc, and a Lambda in Ruby?](http://awaxman11.github.io/blog/2013/08/05/what-is-the-difference-between-a-block/)
* [An Introduction to Procs, Lambdas and Closures in Ruby](https://www.youtube.com/watch?v=VBC-G6hahWA)   (youtube)
* [Rails autoloading - how it works, and when it doesn't](http://urbanautomaton.com/blog/2013/08/27/rails-autoloading-hell/)
* [Threads and Processes](http://phrogz.net/programmingruby/tut_threads.html)

## Block - using yield

This demonstrates how to use yield in a method to call a passed in code block.

### Characteristics
Only one block can be passed to a function using yield for execution.

 

### Examples

#### defining a simple method that takes a code block

```
> def my_run_block
>   # yield causes passed in code between do and end OR { and } to run
>   yield
> end
>
> # call method my_run_block
> # my_run_block method yield runs code between do and end of call to my_run_block
> my_run_block do
>   puts "Hello world"
> end
Hello world
=> nil
>
> # call method my_run_block
> # my_run_block method yield runs code between { and } of call to my_run_block
> my_run_block { puts "Goodbye world" }
Goodbye world
=> nil
>
> # call method my_run_block without passing in a block
> # my_run_block method yield produces an error because no block was passed in
> my_run_block
LocalJumpError: no block given (yield)
```

#### same simple method with a check to prevent an error if the user calls it without a block

```
> def my_run_block
>   # yield causes passed in code between do and end OR { and } to run
>   yield if block_given?
> end
>
> # call method my_run_block without passing in a block
> # my_run_block method yield doesn't execute
> my_run_block
> # nothing happens because nothing executes
```


#### yield passing parameter to block


```
> def my_run_block
>   # yield causes passed in code between do and end OR { and } to run passing it a parameter
>   yield "Jack"
>   yield "Jill"
> end
>
> # call method my_run_block
> # my_run_block method first yield runs code between { and } of call to my_run_block and passes it parameter 'Jack'
> # my_run_block method second yield runs code between { and } of call to my_run_block and passes it parameter 'Jill'
> my_run_block { |name| puts "Hello #{name}" }
Hello Jack
Hello Jill
=> nil  
```

---
## Block - as Proc parameter

This demonstrates how to use a Proc call in a method by receiving the passed in code block as a Proc parameter.

### Characteristics
* When receiving a code block as a parameter passed in by address, the type of the parameter is Proc.
* The Proc parameter is also referred to as an anonymous function.
* Only one block can be passed to a function using Proc parameter for execution.

### Examples

#### defining a simple method that takes a anonymous function

```
> def my_run_proc(&b)
>   # block code passed in the &b variable is of class Proc
>   # b.call causes passed in code between do and end OR { and } to run
>   b.call
> end
>
> # call method my_run_proc
> # my_run_proc method b.call runs code between do and end of call to my_run_proc
> my_run_proc do
>   puts "Hello world"
> end
Hello world
=> nil
>
> # call method my_run_proc
> # my_run_proc method b.call runs code between { and } of call to my_run_proc
> my_run_proc { puts "Goodbye world" }
Goodbye world
=> nil
>
> # call method my_run_proc without passing in an anonymous function
> # my_run_proc method b.call produces an error because b is nil when no block passed in
> my_run_proc
NoMethodError: undefined method `call' for nil:NilClass
```

#### same simple method with a check to prevent an error if the user calls it without an anonymous function

```
> def my_run_proc(&b)
>   # b.call causes passed in code between do and end OR { and } to run
>   b.call if b
> end
>
> # call method my_run_proc without passing in an anonymous function
> # my_run_proc method b.call doesn't execute
> my_run_proc
> # nothing happens because nothing executes
```

#### b.call passing parameter to the anonymous function

```
> def my_run_proc(&b)
>   # b.call causes passed in code between do and end OR { and } to run passing it a parameter
>   b.call "Jack" if b
>   b.call "Jill" if b
> end
>
> # call method my_run_proc
> # my_run_proc method first b.call runs code between { and } of call to my_run_proc and passes it parameter 'Jack'
> # my_run_proc method second b.call runs code between { and } of call to my_run_proc and passes it parameter 'Jill'
> my_run_proc { |name| puts "Hello #{name}" }
Hello Jack
Hello Jill
=> nil
```

---
## Block - using Proc.new

This demonstrates how to use Proc.new to convert passed in code block to a Proc before calling.

### Characteristics
* Only one block can be passed to a function using Proc.new.call for execution.

 
### Examples

#### defining a simple method that takes a code block

```
def my_run_block
# Proc.new uses passed in code between do and end OR { and } to create the Proc
# p.call executes the code block
p = Proc.new
p.call
end

# call method my_run_block
# my_run_block method p.call runs code between do and end of call to my_run_block
my_run_block do
puts "Hello world"
end
# Hello world
# => nil

# call method my_run_block
# my_run_block method p.call runs code between { and } of call to my_run_block
my_run_block { puts "Goodbye world" }
# Goodbye world
# => nil

# call method my_run_block without passing in a block
# my_run_block method Proc.new produces an error because no block was passed in
my_run_block
# ArgumentError: tried to create Proc object without a block
```

#### same simple method with a check to prevent an error if the user calls it without a block

```
def my_run_block
if block_given?
# Proc.new uses passed in code between do and end OR { and } to create the Proc
# p.call executes the code block
p = Proc.new
p.call
end
end

# call method my_run_block without passing in a block
# my_run_block method Proc.new and p.call don't execute
my_run_block
# nothing happens because nothing executes
```

#### p.call passing parameter to block

```
def my_run_block
if block_given?
# Proc.new uses passed in code between do and end OR { and } to create the Proc
# p.call executes the code block
p = Proc.new
p.call "Jack"
p.call "Jill"
end
end

# call method my_run_block
# my_run_block method first p.call runs code between { and } of call to my_run_block and passes it parameter 'Jack'
> # my_run_block method second p.call runs code between { and } of call to my_run_block and passes it parameter 'Jill'
> my_run_block { |name| puts "Hello #{name}" }
Hello Jack
Hello Jill
=> nil  
```

---
## Proc

Create one or more Procs (aka anonymous functions) to pass as parameters to methods.

### Characteristics
* A Proc is also referred to as an anonymous function.
* Multiple anonymous functions can be passed to a single method.
* Procs are created prior to being sent to a method instead.


### Four ways to call a Proc
``` 
my_proc = Proc.new { |m| puts m }

my_proc.call("Hello")
my_proc.("Goodbye")
my_proc["Hola"]
my_proc === "Chow"
``` 


### Alternative syntax for creating a Proc

All the following are equivalent.

``` 
# Syntax 1
hello_proc = Proc.new do |name|
  puts "Hello #{name}"
end

# Syntax 2
hello_proc = proc do |name|
  puts "Hello #{name}"
end

# Syntax 3
hello_proc = Proc.new { |name| puts "Hello #{name}" }

# Syntax 4
hello_proc = proc { |name| puts "Hello #{name} }
``` 


### Examples passing an instance of Proc created prior to calling the method that uses the Proc

#### defining a simple method that takes a anonymous function

``` 
> def my_run_proc(p)
>   # p variable is of class Proc
>   # p.call causes passed in Proc to run
>   p.call
> end
>
> # define Proc to pass in
> hello_proc = Proc.new do
>   puts "Hello World"
> end
>
> # call method my_run_proc
> # my_run_proc method b.call runs code defined in hello_proc
> my_run_proc hello_proc
Hello World
=> nil
``` 

#### passing in two anonymous functions

``` 
> def my_run_two_procs(p1,p2)
>   # b.call causes passed in code between do and end OR { and } to run passing it a parameter
>   p1.call if p1
>   p2.call if p2
> end
>
> # define Proc to pass in
> hello_proc = Proc.new do
>   puts "Hello World"
> end
>
>
> # define Proc to pass in
> goodbye_proc = Proc.new do
>   puts "Goodbye World"
> end
>
> # call method my_run_two_procs
> # my_run_two_procs method p1.call runs code in hello_proc
> # my_run_two_procs method p2.call runs code in goodbye_proc
> my_run_two_proc hello_proc,goodbye_proc
Hello World
Goodbye World
=> nil
``` 

#### p.call passing parameter to the anonymous function

``` 
> def my_run_two_procs(p1,p2)
>   # b.call causes passed in code between do and end OR { and } to run passing it a parameter
>   p1.call "Jack" if p1
>   p1.call "Jill" if p2
> end
>
> # define Proc to pass in
> hello_proc = Proc.new do |name|
>   puts "Hello #{name}"
> end
>
>
> # define Proc to pass in
> goodbye_proc = Proc.new {|name| puts "Goodbye #{name}"}
>
> # call method my_run_proc
> # my_run_two_procs method p1.call runs code in hello_proc passing it parameter "Jack"
> # my_run_two_procs method p2.call runs code in goodbye_proc passing it parameter "Jill"
> my_run_two_proc hello_proc,goodbye_proc
Hello Jack
Hello Jill
=> nil  
``` 

---
## lambda

Create one or more Procs (aka anonymous functions) to pass as parameters to methods.

### Characteristics
* A lambda is a special case of a Proc.
* A Proc is also referred to as an anonymous function.
* Multiple anonymous functions can be passed to a single method.
* A lambda expects the number of parameters to be correct or it will throw an error.

 
### Four ways to call a lambda
```
my_lambda = lambda { |m| puts m }

my_lambda.call("Hello")
my_lambda.("Goodbye")
my_lambda["Hola"]
my_lambda === "Chow"
```

### Examples passing an instance of Proc created prior to calling the method that uses the Proc

#### defining a simple method that takes a anonymous function

```
> def my_run_lambda(l)
>   # l variable is of class Proc
>   # l.call causes passed in Proc to run
>   l.call
> end
>
> # define lambda to pass in
> hello_lambda = lambda do
>   puts "Hello World"
> end
>
> # call method my_run_lambda
> # my_run_lambda method l.call runs code defined in hello_lambda
> my_run_lambda hello_lambda
Hello World
=> nil
```

#### passing in two anonymous functions

```
> def my_run_two_lambdas(p1,p2)
>   # l.call causes code defined in lambda to run passing it a parameter
>   l1.call if p1
>   l2.call if p2
> end
>
> # define Proc to pass in
> hello_lambda = lambda do
>   puts "Hello World"
> end
>
>
> # define Proc to pass in
> goodbye_lambda = lambda do
>   puts "Goodbye World"
> end
>
> # call method my_run_two_lambdas
> # my_run_two_lambdas method p1.call runs code in hello_lambda
> # my_run_two_lambdas method p2.call runs code in goodbye_lambda
> my_run_two_lambda hello_lambda,goodbye_lambda
Hello World
Goodbye World
=> nil
```

#### p.call passing parameter to the anonymous function

```
> def my_run_two_lambdas(p1,p2)
>   # b.call causes passed in code between do and end OR { and } to run passing it a parameter
>   p1.call "Jack" if p1
>   p1.call "Jill" if p2
> end
>
> # define Proc to pass in
> hello_lambda = lambda do |name|
>   puts "Hello #{name}"
> end
>
>
> # define Proc to pass in
> goodbye_lambda = lambda {|name| puts "Goodbye #{name}"}
>
> # call method my_run_lambda
> # my_run_two_lambdas method p1.call runs code in hello_lambda passing it parameter "Jack"
> # my_run_two_lambdas method p2.call runs code in goodbye_lambda passing it parameter "Jill"
> my_run_two_lambda hello_lambda,goodbye_lambda
Hello Jack
Hello Jill
=> nil  
```
