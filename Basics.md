###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [Fundamentals](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals) > Basics

[ [+] ](http://ruby-doc.org/) [Help and documentation for the Ruby programming language](http://ruby-doc.org/)

***
**Comment** :

use sharp/number_sign/pound/hash(#)
```ruby
# comment
```
for long comment
```ruby
=begin
 long comment
 another comment
 another comment 
=end
```
***
**irb** :

is a place where we get instant feedback from the Ruby interpreter. open up irb by typing 'irb' in console.
```ruby
irb(main):019:0> def hi(name = "World")
irb(main):020:1> puts "Hello #{name.capitalize}!"
irb(main):021:1> end
=> :hi
irb(main):022:0> hi "chris"
Hello Chris!
=> nil
irb(main):023:0> hi
Hello World!
=> nil
```
***
**Welcome to the World of Objects** 
```ruby
3.times { puts "Hi" }  # => Hi Hi Hi
24.class               # => Fixnum
true.class             # => TrueClass
nil.class              # => NilClass
"abc".class            # => String
"string".reverse       # => "gnirts"
23.odd?                # => true
"abc".upcase           # => "ABC" 
24.send(:+, 8)         # => 32
24.+ (8)               # => 32
24 + 8                 # => 32
```

