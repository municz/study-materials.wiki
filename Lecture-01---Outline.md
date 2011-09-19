### About Ruby
* Made in Japan (*1995) by Yukihiro “matz” Matsumoto
* combining: Perl, Smalltalk, Ada, Lisp
* multi-purpose language (not only for web sites)
* dynamic-typing
* meta-programming

#### Natural, but not simple
* Closer to natural language

`1000.times { puts "I will never write unreadable code" }`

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

* the classic form:

         if you.like? Ruby
           you.use! Ruby
         else
           you.use! Anything
         end

* the modifier form:

         you.use! Ruby if you.like? Ruby
* the negative form

         you.use! Anything unless you.like? Ruby


#### Cycles

* while / until

          while input = STDIN.gets.chomp and !input.empty?
              puts input.reverse
          end

          puts "I was in #{cities.pop}" until cities.empty?


* for
  * strongly recommended to avoid - there are other ways

* Enumerable methods - read further

         cities.each { |city| puts "I was in #{city}" }

#### Switch
* I. way

        case input
          when "help","?"
            puts "type help, a number or introduce youself "
          when Integer
            puts input.times { puts "Hello" }
          when /^My name is (.*)$/
            puts "Hello #{$1}"
          else
            puts "I don't understand"
        end

* II. way

        case
          when input.size < 8 then "what a short name"
          when input.size < 15 then "thats OK :)"
          else "That long? Serriously?"
        end

#### Symbols
* almost, but not quite, entirely unlike strings
* :name vs. "name"
  * :name is immutable
  * :name is in memory only once
* useful/recommended as hash (Ruby's dict/associative array) keys - read further
* "name".to_sym => :name ... never do this with user generated data

#### Boolean expressions
* not-true - only false or nil
* true - everything else (true, '', 0, [],...)

* &&,|| - recommanded for boolean operations in conditions (higher priority)

      puts "Secure password" if p.size > 300 && p !~ /^[a-z]*$/

* and, or - recommanded for control flow (lower priority)

      User.save and return 200 or return 409

### Object-oriented programming

#### Methods
* definitions

  * basic

            # with () most of the time
            def say_hello(name)
              "Hello #{name}"
            end

  * no arguments

            # we don't use ()
            def say_hello
              "Hello #{name}"
            end

  * optional arguments

            def say_hello(name = "Johny")
              "Hello #{name}"
            end

  * undefined count of arguments

            def say_hello(greeting, *names)
              "#{greeting} #{names.join(", ")}"
            end

  * args given as options (hash)

            def say_hello(options)
              "#{options[:greeting} #{options[:name]}"
            end

  * class methods

            def self.say_hello(name)
              "...."
            end

* calls

        say_hello
        say_hello(World)

        names = ["Sisoj","Psojic"]
        say_hello(*names)

        say_hello(:greeting => "Hello", :name => "World") # all versions
        say_hello(greeting: "Hello", :name: "World")      # ruby >= 1.9

#### Classes
* definitions

        class Phone
          attr_accessor :name
          attr_reader :number
          def initialize(name, number)
            @name, @number = name, number
          end
        end

* inheritence

        class CellPhone < Phone
          def smart?
            iq > 140
          end
        end

#### Modules
* definitions

        module PhoneBook
        end

* organization structure
* mixins

        module Dragable
           def drag(delta_x, delta_y)
              position_x += delta_x
              position_y += delta_y
           end  
        end

        class Window
          include Dragable
          attr_accessor :position_x, position_y
        end

        class Icon
          include Dragable
          attr_accessor :position_x, position_y
        end

 * usable mixins: Enumerable, Sortable

#### Strings & Regexp
* I. way

        user_name = "Ivan"
* II. way

        subject = %{Hello "#{user_name}"}
        subject = %|Hello "#{user_name}"|
* III. way

        message = <<EOS
                "#{subject}"
                Thanks for using Ruby
        EOS

        message = <<-EOS
                "#{subject}"
                Thanks for using Ruby
                EOS

#### Useful String methods

* chomp

        "123\n".chomp # => "123"
* strip

        "  123  ".strip # => "123"
* include?

        "12345".include? "234" # => true
* upcase, downcase

        "hello".upcase # => "HELLO"

#### Regexps
* definition

        /^hello$/
        Regexp.new("^hello$")

* usage

        "hello" =~ /^hello$/ # => true
        "Chuck Norris" =~ /([a-z]+) ([a-z]+)/i

        match = "Chuck Norris used Roundhouse Kick".match(/^(.*) used (.*)$/)
        puts "#{match[2]} has killed again"
        puts "No surprise" if match[1] =~ /Chuck/

        "Please call 123456"[12..-1]
        "Please call 123456"[/[0-9]+/]
        "Please call 420123456 or 421888888"[/421([0-9]+)/,1]

        "<title>Ruby</title><p>lang</p>".split(/<\/?.*?>/)
        # => ["","Ruby","","Lang"]

        "<title>Ruby</title><p>lang</p>".split(/(<\/?.*?>)/)
        # => ["", "<title>", "Ruby", "</title>", "", "<p>", "lang", "</p>"]

### Collections & Blocks

#### Blocks
* "anonymous methods"
* yield

        def open(path)
          file = File.open(path)
          yield file if block_given?
          file.close
        end
        open("message.txt") { |f| puts f.read }

* method argument

        def open(path,&block)
          file = File.open(path)
          block.call(file) if block
          file.close
        end

* lambda

        lambda {|x| return x}.call("hello") # => "hello"

* Proc

        Proc.new {|x| return x}.call("hello") # => Exception: unexpected return

#### Collections
* arrays

        cities = ["Brno", "Praha"]

* hashes

        options = {:lang => "CZ"}
  (why symbols as keys?)

* sets

        Set.new([:a, :b, :a])

#### Useful methods
* each
* map
* find, find_all
* sort, sort!, sort_by
* min, max
* inject
* reverse, reverse!
* all?, any?
* zip


### Unit tests
* built-in framwork

        class TestVersionNumber < Test::Unit::TestCase
          def setup
            @version = VersionNumber("1.2.3")
          end
          def test_equality
            assert_equal(VersionNumber.new("1.2.3"), @version)
          end
        end

* many others - separate lecture about testing later
