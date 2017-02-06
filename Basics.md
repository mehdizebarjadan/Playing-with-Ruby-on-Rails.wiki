**Comment** :

use sharp/number_sign/pound/hash(#)
```
# comment
```
for long comment
```
=begin
 long comment
 another comment
 another comment 
=end
```
**irb** :

is a place where we get instant feedback from the Ruby interpreter. open up irb by typing 'irb' in console.

**Welcome to the World of Objects** 
```
3.times { puts "Hi" }  # => Hi Hi Hi
24.class               # => Fixnum
true.class             # => TrueClass
nil.class              # => NilClass
"string".reverse       # => "gnirts"
23.odd?                # => true
"abc".upcase           # => "ABC" 
24.send(:+, 8)         # => 32
24.+ (8)               # => 32
24 + 8                 # => 32
```

# Puts

echo out with new line

**Print**: echo out without new line

Create a ruby file
```
mkdir fileName.rb
```
add following code and save
```
put "hi"

BEGIN {
 puts "this is the begin block"
}

END {
 puts "this is the end block"
}
```
execute the ruby file
```
ruby fileName.rb
``` 
output:
```
this is the begin block
hi
this is the end block
```

***

Using variables:
```
a = 29
b = 11
c = a + b

# you can write all in one line 
# a = 29; b = 11; c = a + b

puts c
```
output:
```
40
```

***
Print out in one line using Puts
```
first_name = "Mehdi"
last_name = "Zebarjadan"

puts "Your Name is "+first_name+" "+last_name
puts "First name is #{first_name} and last name is #{last_name}"
puts "First name is %s and last name is %s" % [first_name, last_name]
#    %d = decimal, %f = float, %s = string
puts "I am 5'10\" tall"
#    \t = tab, \n = new line => ex.: puts "\t\tI am\n 5'10\" tall"
```


output:
```
Your Name is Mehdi Zebarjadan
First name is Mehdi and last name is Zebarjadan
First name is Mehdi and last name is Zebarjadan
I am 5'10" tall
```