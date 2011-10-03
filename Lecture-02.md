## Responsibility
You should always have on mind that **with great power comes great responsibility**.

## Separating code into files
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

## Class
### Open classes
Unlike most languages, Ruby classes are open for modifications. This way programmer can modify behavior of classes defined by frameworks or Ruby itself.

```ruby
class Clazz
  def call
    puts "A"
  end
end

class Clazz
  def call
    puts "B"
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

everything in Ruby is an object ... even a class. Don't you believe me? Try this example

```ruby
class A
  def self.call
    "A"
  end
end

class B
end

def B.call
  "B"
end

C = Class.new

class C
  def self.call
    "C"
  end
end

D = Class.new

def D.call
  "D"
end

A.call # => "A"
B.call # => "B"
C.call # => "C"
D.call # => "D"
``` 