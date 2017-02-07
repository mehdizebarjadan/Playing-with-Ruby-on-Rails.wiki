###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [Fundamentals](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals) > Strings

[ [+] ](http://ruby-doc.org/core-2.2.2/String.html) [String class documentation](http://ruby-doc.org/core-2.2.2/String.html)
***
Anything in single quotes or double quotes is an instance of the class String.   
```
"I am a string"
'I am also a string'
```
One key difference is that we cannot perform string interpolation on single quotes.It is a way to inject bits of Ruby into an instance of a String:
```
"99 plus 1 is #{99 + 1}" # => "99 plus 1 is 100"
'99 plus 1 is #{99 + 1}' # => "99 plus 1 is \#{99 + 1}"
```

We can create a String this way:
```
String.new("I am an instance of the String class")
```
A String object holds and manipulates an arbitrary sequence of bytes, typically representing characters.

sending an instance of the message to check the class
```
"I am an instance of".class #=> String
```
The ancestors of the String class
```
String.ancestors #=> [String, Comparable, Object, Kernel, BasicObject]
```
**The difference between the class String & an instance of a string**:   
Methods that we can send to an instance of a string are called  instance methods.   
Methods that we can send to a class are called class methods.
```
String.instance_methods == "instance".methods
String.methods != "instance".methods
```

echo out a string
```	
a = "This is a Test"

puts a                    #=> This is a Test
puts a.length             #=> 14
puts a.class              #=> String
puts a.capitalize         #=> This is a test
puts a.upcase             #=> THIS IS A TEST
puts a.downcase           #=> this is a test
puts a[2]                 #=> i
puts a.include?("test")   #=> false
puts a.include?("Test")   #=> true
puts "This word has the word 'Test'" if a.include?("Test")  #=> This word has the word 'Test'
puts "This word has the word 'Test'" if a.include? "Test"   #=> This word has the word 'Test'
```
# Split
```
"mehdi".split   # => ["mehdi"] 
"mehdi".split("")  # => ["m", "e", "d", "i"]
```
```
x = "mehdi,hush,mathew,mike"
puts x.split(",")
```
output:
```
mehdi
hush
mathew
mike
=> nil
```
**.to_s** returns in array
```
puts x.split(",").to_s 
```
output
```
["mehdi", "hush", "mathew", "mike"]
=> nil
```
**.empty?**

In Ruby, methods that end in a question mark returns a Boolean value. It's true that we can create a method that does not follow this convention but stick to this convention so that developers can expect a Boolean behavior when they use a method appended with a question mark.
```
"".empty?     # => true
"string".empty?     # => false
```
```
y = ""
```
to check if Y is empty
```
puts "Y is empty" if y.empty?  
```
output
```
Y is empty
=> nil
```
**.length**
```
"string".length # => 6
```
**exclamation point (!)**

On some of the methods, we can append the method call with an exclamation point (!). These methods are used when we want to have the method make permanent changes to the particular instance of a String.

capitalize:
```
irb(main):008:0> name = "mehdi"
=> "mehdi"
irb(main):009:0> name.capitalize
=> "Mehdi"
irb(main):010:0> name
=> "mehdi"
irb(main):011:0> name.capitalize!
=> "Mehdi"
irb(main):012:0> name
=> "Mehdi"
```
downcase:
```
irb(main):013:0> name = "mEhDi"
=> "mEhDi"
irb(main):014:0> name.downcase
=> "mehdi"
irb(main):015:0> name
=> "mEhDi"
irb(main):016:0> name.downcase!
=> "mehdi"
irb(main):017:0> name
=> "mehdi"
```