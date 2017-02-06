[String class documentation](http://ruby-doc.org/core-2.2.2/String.html)

Anything in single quotes or double quotes is an instance of the class String.
```
"I am a string"
'I am also a string'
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
String.ancestors
=> [String, JSON::Ext::Generator::GeneratorMethods::String, Comparable, Object, PP::ObjectMixin, ActiveSupport::Dependencies::Loadable, JSON::Ext::Generator::GeneratorMethods::Object, Kernel, BasicObject]
# Split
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