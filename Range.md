###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [Fundamentals](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals) > Range 

[ [+] ](https://ruby-doc.org/core-2.2.2/Range.html) [Range documentation](https://ruby-doc.org/core-2.2.2/Range.html)
***
### `.member?(val)` or `.include`    
_-> true or false. same as **`.include`**_

```
puts ("a".."z").member?("g")   #=> true
puts ("a".."z").member?("A")   #=> false
puts ("a".."z").member?("cc")  #=> false

x = (1..5)
puts "It does include 3!" if x.include? 3                   #=> It does include 3!
```
***
### `.last`    
_-> returns the last object in range_

```
puts (10..20).last      #=> 20
puts (10...20).last     #=> 20
puts (10..20).last(3)   #=> [18, 19, 20]
puts (10...20).last(3)  #=> [17, 18, 19]

x = (1..5)
puts "The last number of this range is " + x.last.to_s      #=> The last number of this range is 5
```
***
### `.max`    
_-> returns the maximum value in range_

```
puts (10..20).max    #=> 20

x = (1..5)
puts "The maximum number of this range is " + x.max.to_s    #=> The maximum number of this range is 5
```
***
### `.min`    
_-> returns the minimum value in range_

```
puts (10..20).min    #=> 10

x = (1..5)
puts "The minimum number of this range is " + x.min.to_s    #=> The minimum number of this range is 1
```
***
```
x = (1..5)
puts "Class Name: #{x.class}"                               #=> Class Name: Range
```
***
### More complicated example
```
y =('a'..'z')
puts y.to_a.shuffle.to_s
```
Output
```
["j", "n", "z", "x", "l", "m", "a", "k", "s", "e", "o", "f", "h", "i", "q", "d", "v", "p", "b", "t", "u", "y", "r", "c", "w", "g"]
```
### **`.size`** 
_-> Returns the number of elements in the range_
```
puts (10..20).size        #=> 11
puts (10...20).size	      #=> 10
```
