###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [Fundamentals](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals) > Arrays

[ [+] ](https://ruby-doc.org/core-2.2.2/Array.html) [Array documentation](https://ruby-doc.org/core-2.2.2/Array.html)

```
a = ["Mehdi", "Eddie", "Kennedy", "Teddy", "Remedy"]
b = [5, 6, 9, 3, 1, 2, 4, 7, 8, 9, 10]
c = ["Mehdi", 9]
```
***
Returns the first value or 0th index of the array
```
puts a[0] #=> Mehdi

puts a[4] #=> Remedy
```
***
First combine and then subtract
```
x = (a+b)-c
puts x.to_s #=> ["Eddie", "Kennedy", "Teddy", "Remedy", 5, 6, 3, 1, 2, 4, 7, 8, 10]
```
***
```
puts a+b
```
Output
```
Mehdi
Eddie
Kennedy
Teddy
Remedy
5
6
9
3
1
2
4
7
8
9
10
```
***
**Convert to string**
```
x = a+b
puts x.to_s 
```
Output
```
["Mehdi", "Eddie", "Kennedy", "Teddy", "Remedy", 5, 6, 9, 3, 1, 2, 4, 7, 8, 9, 10]
```
***
**.class**
```
puts b.class #=> Array
```
***
**.shuffle**
```
puts a.shuffle
```
Output
```
Eddie
Remedy
Mehdi
Teddy
Kennedy
```
```
puts a = [ 1, 2, 3 ]        
```
Output
```
1
2
3
```
**.to_s**
```
puts a.shuffle.to_s                 #=> [2, 3, 1]
```
**.join**
```
puts a.shuffle.join(", ") #=> Eddie, Teddy, Kennedy, Mehdi, Remedy
```
***
**.delete**
```
a.delete("Mehdi")
puts a
```
Output
```
Eddie
Kennedy
Teddy
Remedy
```
```
h = { "a" => 100, "b" => 200 }

puts h.delete("a")                              #=> 100
puts h.delete("z")                              #=> nil
puts h.delete("z") { |el| "#{el} not found" }   #=> "z not found"

h = { "a" => 100, "b" => 200, "c" => 300, "d" => 400, "e" => 500 }
puts h.delete_if {|key, value| key >= "c" }    #=> {"a"=>100, "b"=>200}
```
***
**.push**
```
a = [ "a", "b", "c" ]
puts a.push("d", "e", "f")
```
Output
```
a
b
c
d
e
f
```
***
**.pop**
```
a = [ "a", "b", "c", "d","e","f","g" ]

a.pop     #=> g

a.pop(3)  #=> d 
              e
              f

puts a    #=> a
              b
              c
```
***
**.length**
```
puts "Length of \"a\" is #{a.length}"  #=> Length of "a" is 5
puts [ 1, 2, 3, 4, 5 ].length          #=> 5
```
***
**Alternative way of creating an array**
```
puts a = %s{Matz Guide Dojo Choi John}  #=> Matz Guide Dojo Choi John
```

```
puts a = %w{Matz Guide Dojo Choi John}
```
Output
```
Matz
Guide
Dojo
Choi
John
```
***
```
Array.[](...)   [or]   Array[...]   [or]   [...]
```
```
puts nums = Array.[](1, 2, 3, 4,5)
puts nums = Array[1, 2, 3, 4,5]
```
Output
```
1
2
3
4
5
```
***
**.values_at()**  
Returns an array with values specified in the param
```
a = %w{cat dog bear} 
puts a.values_at(1,2).join(' and ') #=> "dog and bear"
```
```
a = %w{ a b c d e f }
puts a.values_at(1, 3, 5)          # => ["b", "d", "f"]
puts a.values_at(1, 3, 5, 7)       # => ["b", "d", "f", nil]
puts a.values_at(-1, -2, -2, -7)   # => ["f", "e", "e", nil]
puts a.values_at(4..6, 3...6)      # => ["e", "f", nil, "d", "e", "f"]
```
***
**.at or .fetch**
```
digits = Array(0..9)
num = digits.at(6)
puts "Array:#{digits}"                   #=> Array:[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
puts "The value of index 6 is: #{num}"   #=> The value of index 6 is: 6
```
```
h = { "a" => 100, "b" => 200 }
puts h.fetch("a")                            #=> 100
puts h.fetch("z", "go fish")                 #=> go fish
puts h.fetch("z") { |el| "go fish, #{el}"}   #=> go fish, z
```
```
puts Time.at(628232400)        #=> 1989-11-28 00:00:00 -0500
t = Time.new(1989, 11, 28, 0, 0, 0, "-05:00") # Working with an instance of Time
puts t.to_i                    #=> 628232400
```

***
```
names = Array.new
puts names.size   #=>  0
puts names.length #=>  0

names = Array.new(20)
puts names.size   #=>  20
puts names.length #=>  20
```
***
```
names = Array.new(4, "mac")
puts "#{names}"                           #=> ["mac", "mac", "mac", "mac"]
```
***
```
nums = Array.new(10) { |e| e = e * 2 }
puts "#{nums}"                            #=> [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]
```
***
```
digits = Array(0..9)
puts "#{digits}"                          #=> [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```
***
**.sort**
```
a = [ "d", "a", "e", "c", "b" ]

puts a.sort                     #=> a
                                    b
                                    c
                                    d
                                    e
```
***
**.slice**
```
a = [ "a", "b", "c" ]
puts a.slice(1)     #=> b
puts a.slice(-1)    #=> c
puts a.slice(100)   #=> nil
```
***
**.insert**
```
a = %w{ a b c d }
a.insert(2, 99)         #=> ["a", "b", 99, "c", "d"]
a.insert(-2, 1, 2, 3)   #=> ["a", "b", 99, "c", 1, 2, 3, "d"]
```
***
[ [+] ](http://www.tutorialspoint.com/ruby/ruby_arrays.htm) [Learn more about Array](http://www.tutorialspoint.com/ruby/ruby_arrays.htm)
***