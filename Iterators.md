###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [Fundamentals](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals) > Iterators

Iterators are useful [enumerable](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Modules#enumerable) methods

###`.any? {|obj| block}`    
_-> true or false_
```
puts ["ant", "bear", "cat"].any? {|word| word.length >= 3} #==>true
puts %w[ant bear cat].any? { |word| word.length >= 3 }     #=> true
puts %w[ant bear cat].any? { |word| word.length >= 4 }     #=> true
puts [nil, true, 99].any?                                  #=> true
```
***
### `.each`   
_-> calls block once for each element in **`self`**, passing that element as a parameter._
```
["ant", "bear", "cat"].each {|word| print word, "--"}  #==> ant--bear--cat--
```
***
### `.collect {|obj| block}`    
_-> array; returns a new array with the results of running block once for every element in enum_
```
puts (1..4).collect {|i| i*i}  #==> 1
                                    4
                                    9
                                    16

puts (1..4).collect { "cat" }  #=> cat
                                   cat
                                   cat
                                   cat
```
***
### `.map {|obj| block}`   
 _-> enumerator; returns a new array with the results of running block once for every element in enum. it's exactly like **`.collect`**_
```
puts (1..4).map {|i| i*i}      #==> 1
                                    4
                                    9
                                    16

puts (1..4).map { "cat" }      #=> cat
                                   cat
                                   cat
                                   cat
```
***
### `.detect` or `.find`    
_-> enumerator; returns the first for which block is not false._
```
puts (1..10).detect { |i| i %5 == 0 and i % 7 == 0 }  #=> nil
puts (1..100).detect { |i| i %5 == 0 and i % 7 == 0 } #=> 35
```
***
### `.find_all {|obj| block}` or `.select {|obj| block}  `   
_-> returns an array containing all elements of enum for which block is not false_
```
puts (1..10).find_all { |i| i % 3 == 0 }  #=> 3
                                              6
                                              9
```
***
### `.reject {|obj| block}`    
_-> opposite of **`.find_all`**_
```
puts (1..10).reject { |i| i % 3 == 0 }  #=> 1
                                            2
                                            4
                                            5
                                            7
                                            8
                                            10
```
***
### `.upto(limit)`    
_-> iterates block up to the int number_
```
puts 5.upto(10) { |i| print i, " " }  #=> 5 6 7 8 9 10 5
```
***
### `.has_key?(key)`    
_-> true or false_
```
h = { "a" => 100, "b" => 200 }
puts h.has_key?("a")   #=> true
puts h.has_key?("z")   #=> false
```
***
### `.has_value?(value)`    
_-> true or false_
```
h = { "a" => 100, "b" => 200 }
puts h.has_value?(100)   #=> true
puts h.has_value?(999)   #=> false
```
***
### `.key(value)`   
_-> returns the key of an occurrence of a given value. If the value is not found, returns nil_
```
h = { "a" => 100, "b" => 200, "c" => 300, "d" => 300 }
puts h.key(200)   #=> "b"
puts h.key(300)   #=> "c"
puts h.key(999)   #=> nil
```
***
### `.keys`    
_-> returns a new array populated with the keys from the hash_
```
h = { "a" => 100, "b" => 200, "c" => 300, "d" => 400 }
puts h.keys   #=> ["a", "b", "c", "d"]
```