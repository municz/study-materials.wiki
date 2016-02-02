### About Ruby
* http://www.ruby-lang.org
* Made in Japan (*1995) by Yukihiro “matz” Matsumoto
* Combining Perl, Smalltalk, Ada, Lisp and other
* Multipurpose language (not only for web sites)
* Dynamic-typing
* Meta-programming
* There are many alternative implementation such as [JRuby](http://jruby.org), [Rubinius](http://rubini.us), [IronRuby](http://ironruby.net) or [MagLev](http://ruby.gemstone.com)

#### Natural, but not simple
* Closer to natural language

```ruby
1000.times { puts "I will never write unreadable code" }
```

* Clear syntax: 
  * semicolons, brackets - optional
* More ways to do one thing
  * depends on the context and conventions, what to use

### Language basics

#### Naming conventions
* methods, variables, files
  * snakes_style
* classes and modules
  * CamelCaseStyle
* constants
  * UPPER_CASE_SNAKES

#### If-then-else

* the classic form

```ruby
if you.like? Ruby
  you.use! Ruby
else
  you.use! Anything
end
```

* the modifier form

```ruby
you.use! Ruby if you.like? Ruby
```

* the negative form

```ruby
you.use! Anything unless you.like? Ruby

# Do not use this!
you.use! Anything if !you.like? Ruby
```

#### Cycles

* `while` / `until` / `loop`

```ruby
while input = STDIN.gets.chomp and !input.empty?
  puts input.reverse
end

puts "I was in #{ cities.pop }" until cities.empty?
```

* `for`
  * strongly recommended to avoid - there are other ways

```ruby
args = [1, 2, 3, 4]
loop do
  break if args.empty?
  value = args.shift
end
```

* Enumerable methods - read further

```ruby
cities.each { |city| puts "I was in #{ city }" }
```


#### Switch
* I. way

```ruby
case input
  when "help", "?"
    puts "type help, a number or introduce yourself "
  when Integer
    input.times { puts "Hello" }
  when /^My name is (.*)$/
    puts "Hello #{ $1 }"
  else
    puts "I don't understand"
end
```

* II. way
 
```ruby
case
  when input.size < 8 then "What a short name"
  when input.size < 15 then "That's OK :)"
  else "That long? Seriously?"
end
```

#### Symbols
* almost, but not quite, entirely unlike strings
* `:name` vs. `"name"`
  * `:name` is immutable
  * `:name` is in memory only once
* useful / recommended as hash (Ruby's dictionary / associative array) keys - read further
* never do this with user generated data

```ruby
"name".to_sym # => :name 
```

#### Boolean expressions
* *not-true* - only `false` or `nil`
* *true* - everything else (`true`, `''`, `0`, `[]`, ...)

* `&&`, `||` - recommended for Boolean operations in conditions (higher priority)

```ruby
puts "Secure password" if p.size > 300 && p !~ /^[a-z]*$/
```

* `and`, `or` - recommended for control flow (lower priority) and they have a bit different [idiomatic meaning](http://avdi.org/devblog/2010/08/02/using-and-and-or-in-ruby/) than `&&` and `|`.

```ruby
User.save and return 200
User.save or raise "Exception"
```

### Object-oriented programming

#### Methods
* definitions

  * basic

```ruby
# with () most of the time
def say_hello(name)
  "Hello #{ name }"
end
```

  * no arguments

```ruby
# we don't use ()
def say_hello
  "Hello #{ name }"
end
```

  * optional arguments

```ruby
def say_hello(name = "Johny")
  "Hello #{ name }"
end
```

  * undefined count of arguments

```ruby
def say_hello(greeting, *names)
  "#{ greeting } #{ names.join(", ") }"
end
```

  * arguments given as options (hash)

```ruby
def say_hello(options = {})
  options = {:greeting => "Hello", :name => "World"}.merge(options)
  "#{ options[:greeting] } #{ options[:name] }"
end
```

  * class methods

```ruby
def self.say_hello(name)
  # ...
end

# or

# This is very useful when you have many class methods
class << self
  def say_hello(name)
    # ...
  end
end
```

* calls

```ruby
say_hello
say_hello(World)

names = ["Sisoj", "Psojic"]
say_hello(*names)

say_hello(:greeting => "Hello", :name => "World")
say_hello(greeting: "Hello", name: "World")       # Ruby 1.9 syntax
```

#### Classes
* definitions

```ruby
class Phone
  attr_accessor :name
  attr_reader :number

  def initialize(name, number)
    @name, @number = name, number
  end
end
```

* inheritance

```ruby
class CellPhone < Phone
  def smart?
    @iq > 140
  end
end
```

#### Modules
* definitions

```ruby
module PhoneBook
end
```

* organization structure
* mixins

```ruby
module Draggable
  def drag(delta_x, delta_y)
    @position_x += delta_x
    @position_y += delta_y
  end  
end

class Window
  include Draggable

  attr_accessor :position_x, :position_y
end

class Icon
  include Draggable

  attr_accessor :position_x, :position_y
end
```

 * usable mixins: `Enumerable`, `Sortable`

#### Strings & Regexp
* I. way

```ruby
user_name = "Ivan"
```

* II. way

```ruby
subject = %{Hello "#{ user_name }"}

# or

subject = %|Hello "#{ user_name }"|
```

* III. way

```ruby
message = <<EOS
            "#{ subject }"
            Thanks for using Ruby
EOS
```

```ruby
message = <<-EOS
             "#{ subject }"
             Thanks for using Ruby
             EOS
```

#### Useful String methods

* `chomp`

```ruby
"123\n".chomp # => "123"
```

* `strip`

```ruby
"  123  ".strip # => "123"
```

* `include?`

```ruby
"12345".include? "234" # => true
```
* `upcase`, `downcase`

```ruby
"hello".upcase # => "HELLO"
```

#### Regexps
* definition

```ruby
/^hello$/
Regexp.new("^hello$")
```

* usage

```ruby
"hello" =~ /^hello$/ # => true
"Chuck Norris" =~ /([a-z]+) ([a-z]+)/i

match = "Chuck Norris used Roundhouse Kick".match(/^(.*) used (.*)$/)

puts "#{ match[2] } has killed again"
puts "No surprise" if match[1] =~ /Chuck/

"Please call 123456"[12..-1]
"Please call 123456"[/[0-9]+/]
"Please call 420123456 or 421888888"[/421([0-9]+)/,1]

"<title>Ruby</title><p>lang</p>".split(/<\/?.*?>/)
# => ["", "Ruby", "", "Lang"]

"<title>Ruby</title><p>lang</p>".split(/(<\/?.*?>)/)
# => ["", "<title>", "Ruby", "</title>", "", "<p>", "lang", "</p>"]
```

### Collections & Blocks

#### Blocks
* "anonymous methods"
* yield

```ruby
def open(path)
  file = File.open(path)
  yield file if block_given?
  file.close
end

open("message.txt") { |file| puts file.read }
```

* method argument

```ruby
def open(path, &block)
  file = File.open(path)
  block.call(file) if block
  file.close
end
```

* lambda

```ruby
lambda { |x| return x }.call("hello")
# => "hello"

# or

->(x) { return x }.call("hello") # Ruby 1.9 syntax
# => "hello"
```

* Proc

```ruby
Proc.new { |x| return x }.call("hello")
# => Exception: unexpected return
```

#### Collections
* arrays

```ruby
cities = ["Brno", "Praha"]
```

* hashes

```ruby
options = { :lang => "CZ" }

# or

options = { lang: "CZ" }  # Ruby 1.9 syntax and default hash syntax in Rails from 3.1 under Ruby 1.9
```

  (why symbols as keys?)

* sets

```ruby
require 'set'

Set.new([:a, :b, :a])
```

#### Useful methods
* `each`
* `map`
* `find`, `find_all`
* `sort`, `sort!`, `sort_by`
* `min`, `max`
* `inject`
* `reverse`, `reverse!`
* `all?`, `any?`
* `zip`

### Unit tests
* built-in framwork

```ruby
class TestVersionNumber < Test::Unit::TestCase
  def setup
    @version = VersionNumber("1.2.3")
  end

  def test_equality
    assert_equal(VersionNumber.new("1.2.3"), @version)
  end
end
```

* many others - separate lecture about testing later
