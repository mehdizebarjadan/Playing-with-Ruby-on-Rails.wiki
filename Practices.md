# Basic 13
[Print 1-255](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Practices#print-1-255)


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
