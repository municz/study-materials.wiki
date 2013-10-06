# Tools

## Code editing
Everything is far better than notepad ...

Quick review from easy to most geek one ...

### TextMate
For Mac hipters.

### RubyMine
* awesome IDE
* about 90 € for comercial license
* free for running opensource projects

![RubyMine](http://www.jetbrains.com/ruby/img/screenshotTour/screenshotTour_3.png)

### Sublime Text 2, 3, ...
* great compromise
* many awesome keyboard shortcuts (Ctrl + P)

![Sublime Text 2](http://www.rubybacon.com/wp-content/uploads/2012/10/SublimeText2Rails.png)

### Vim
* pros:
 + pretty geek
 + pretty fast
 + keep your hands on keyboard
 + work directly on server
* cons:
 + learning curve
* features
 + code completion

![VIM](http://www.rubybacon.com/wp-content/uploads/2012/10/Vim.png)

#### Fast tutorial

Vim has 3 modes:
* Command mode (Esc)
* Input mode (i)
* Visual mode (v)

Most important commands
* :q! - Get me out of here!
* movement
 * h,l - left, right
 * j,k - down, up
 * w - jump to next word
 * gg - jump to the begining of the file
 * G - jump to the end of the file
* editing
 * d[movement command] - delete
 * dd - delete line
 * D - delete from cursor to end of line
 * c[movement command] - delete and start editing
 * C - delete from cursor to end of line and start editing
 * r - change one character
 

Must have features:
* [Janus](https://github.com/carlhuda/janus)
* [Vim Adventures](http://vim-adventures.com/) 

## Debug

### irb
Let's move to pry.

### pry


```ruby
require 'pry'

a = 'hello'
binding.pry
puts a
```

### rdebug
Breakpoints