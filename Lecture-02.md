## Basics

### Responsibility
You should always have on mind that **with great power comes great responsibility**.

### Separating code into files
In Ruby code can be separated into files. To load code from file use _require_

```ruby
require "somefile.extension"
```

File with extension [rb, so, o, dll, bundle, jar] can be addressed without the extension.
Having a file called somefile.rb these two are equivalent

```ruby
require "somefile"
require "somefile.rb"
```

The file, if it is not absolute path, will be looked from paths contained in $: variable. $: is Array and user is free to add it's own paths or delete others. Required files are tracked in variable $". If a path is already in $", than it will not be required again. $" is also Array and user is free to modify it.
### Execution
Every line in Ruby is an expression. That means that every line of Ruby is just executable code. There is a top level context that is just simple instance of Object (required files are executed in this context).

For example:

```ruby
class A
  puts "Hello world"
end
```

will print "Hello world" and define new class A. We can put executable code anywhere in Ruby. And everything is just an execution.
### Context
As said before, everything in executed in some context. This context is know as _current object_ and is always represented by **self**.

```ruby
self.class
# => Object

class B
  self
end
# => Class
```

## Class

### Open classes
Unlike most languages, Ruby classes are open for modifications. This way programmer can modify behavior of classes defined by frameworks or Ruby itself. This technique is called [Monkey patching](http://en.wikipedia.org/wiki/Monkey_patch).

```ruby
class Clazz
  def call
    "A"
  end
end

class Clazz
  def call
    "B"
  end
end

Clazz.new.call()
# => "B" 
```

### What is a class?
People unfamiliar with Ruby might ask, why is the precedent example valid and the answer is simple:

```
classes are objects
```

everything in Ruby is an object ... even a class. Don't you believe me? Try this example:

```ruby
class A
  def self.call
    "called"
  end
end

class B
end

def B.call
  "called"
end

C = Class.new

class C
  def self.call
    "called"
  end
end

D = Class.new

def D.call
  "called"
end

A.call # => "A"
B.call # => "B"
C.call # => "C"
D.call # => "D"
```

In the example we defined 4 classes, with class method call that return string "called" all those 4 techniques are equivalent and you can mix them freely. 

### Objects
