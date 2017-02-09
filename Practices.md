# Basic 13
* [Print 1-255](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Practices#print-1-255)  
* [Print odd numbers between 1-255](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Practices#print-odd-numbers-between-1-255)
    
***  

##Print 1-255  
Write a program (sets of instructions) that would print all 
the numbers from 1 to 255.

### Solution 1
Using "For" loop
```
a = 1
b = 255
for i in a..b
  puts "Numbers between #{a} and #{b}" if i==a
  print "#{i}\n"
  puts "This is the end.\n\n" if i==b
end
```

### Solution 2
Using "While" loop
```
$i = a = 1
$num = b = 255
begin
  puts "Printing numbers between #{$i} and #{$num}" if $i==a
  puts "#{$i}"
  $i +=1
  puts "This is the end." if $i==b+1
end while $i <= $num
```

### Solution 3
Using an Array Populated with a Range
```
a = 1
b = 255
(a..b).each {|n| print n, ' ' }
```
```
a = (0..255).to_a
a.values_at(* a.each_index.select {|n| print n , ' ' unless n == 0} ).to_s
```

### Solution 4

```
1.upto(255) { |i| puts i  }
```

### Solution 5

```
class Arr
  def initialize(min, max)
    # Instance variables
    @min = min
    @max = max
  end

  def all
    (@min..@max).each {|n| puts n  }
  end
end

test = Arr.new(1,255)
test.all
```

### Solution 6

```
256.times do |i|
  next if i == 0
  puts i
end
```

### Solution 7

```
(1..255).step(1) { |i| puts i}
```

### Solution 8

```
puts Array.new(255) { |i| i+1 }
```

### Solution 9
a self referential recursive lambda 
```
lambda { me = lambda { |x| puts x; me.call(x+1) if x < 5 } ; me.call(1) }.call
```

### Solution 10
same thing, but passing the lambda around
```
rec = lambda { |v,l| puts v; l.call(v+1,l) if v < 255 }
rec.call(1,rec)
```

***

## Print odd numbers between 1-255   
Write a program (sets of instructions) that would print all
the odd numbers from 1 to 255.

### Solution 1
Populate an Array with a Range
```
a = ('1'..'255').to_a
puts a.values_at(* a.each_index.select {|i| i.odd?}).to_s

puts a.values_at(* a.each_index.select {|i| i.even?}).to_s
```

### Solution 2
Using class
```
class Array
  def initialize(min, max)
    # Instance variables
    @min = min
    @max = max
  end

  def all
    (@min..@max).each {|n| puts n  }
  end

  def odd_values
    for i in @min..@max
      puts i if i%2 !=0
    end
    #!!! self.values_at(* self.each_index.select {|i| i.odd?})
  end

  def even_values
    for i in @min..@max
      puts i if i%2 ==0
    end
    #!!! self.values_at(* self.each_index.select {|i| i.even?})
  end
end

test = Array.new(1,255)
test.odd_values
test.even_values
test.all
```