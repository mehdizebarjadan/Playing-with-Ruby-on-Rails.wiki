###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [Fundamentals](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals) > Hashes

[ [+] ](https://ruby-doc.org/core-2.2.2/Hash.html) [Hash documentation](https://ruby-doc.org/core-2.2.2/Hash.html)
***
###`delete(key)`    
_-> deletes and returns a value associated with the key_
```
h = {:first_name => "Coding", :last_name => "Dojo"} 
h.delete(:last_name) 
print h                                         #=> [:first_name, "Coding"]

h = { "a" => 100, "b" => 200 }
puts h.delete("a")                              #=> 100
puts h.delete("z")                              #=> nil
puts h.delete("z") { |el| "#{el} not found" }   #=> "z not found"
```
###`.empty?`    
_-> returns true if hash contains no key-value pairs_
```
puts y = {}.empty?   #=> true
```
###`.has_key?(key)`    
_-> true or false_
```
h = { "a" => 100, "b" => 200 }
puts h.has_key?("a")   #=> true
puts h.has_key?("z")   #=> false
```
###`.has_value?(value)`    
_-> true or false_
```
h = { "a" => 100, "b" => 200 }
puts h.has_value?(100)   #=> true
puts h.has_value?(999)   #=> false
```
***
```
x = {"first_name" => "Coding", "last_name" => "Dojo"}

puts x["first_name"] , x["last_name"]                          #=> Coding
                                                                   Dojo

puts "Your last name is Dojo" if x["last_name"].eql? "Dojo"    #=> Your last name is Dojo
```
```
y = {:first_name => "Coding", :last_name => "Dojo"}

puts "Y is ", y                                                #=> Y is 
                                                                   {:first_name=>"Coding", :last_name=>"Dojo"}

puts y[:first_name], y[:last_name]                             #=> Coding
                                                                   Dojo

puts "DELETING :first_name"                                    #=> DELETING :first_name
y.delete :first_name
puts "Y is now", y                                             #=> Y is now
                                                                   {:last_name=>"Dojo"} 

if y.has_key? :first_name
	puts "Y has a key called :first_name"
else
	puts "Y does not have a key called :first_name"        #=> Y does not have a key called :first_name
end

if y.has_value? "Dojo"
	puts "Y has a value called Dojo"                       #=> Y has a value called Dojo
else
	puts "Y does not have a value called Dojo"
end
```