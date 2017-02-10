###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [Fundamentals](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals) > Practices

# [Basic 13](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices#basic-13-1)
* [Print 1-255](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices#print-1-255)  
* [Print odd numbers between 1-255](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices#print-odd-numbers-between-1-255)
* [Print Sum](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices#print-sum)  
* [Iterating through an array](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices#iterating-through-an-array)  
* [Find Max](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices#find-max)  
* [Get Average](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices#get-average)  
* [Array with Odd Numbers](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices#array-with-odd-numbers)  
* [Greater Than Y](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices#greater-than-y)  
* [Square the values](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices#square-the-values)  
* [Eliminate Negative Numbers](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices#eliminate-negative-numbers)  
* [Max, Min, and Average](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices#max-min-and-average)  
* [Shifting the values in the array](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices#shifting-the-values-in-the-array)  
* [Number to string](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices#number-to-string)  

# [Puzzles](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices#puzzles-1)

# [Names](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices#names-1)

# [Enumerable module](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices#build-a-simple-version-of-the-enumerable-module)

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/ruby02.png)](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices)
 
## Basic 13

### Print 1-255  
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

### Print odd numbers between 1-255   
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

### Solution 3

```
256.times do |i|
  next if i % 2 == 0
  puts i
end
```

### Solution 4

```
128.times { |i| puts i*2+1 }
```

### Solution 5

```
(1..255).step(2) { |i| puts i}
```

### Solution 6

```
1.upto(255) { |i| puts i  unless i[0].zero? }
```

### Solution 7

```
puts Array.new(128) { |i| i * 2 + 1 }
```

### Solution 8
a self referential recursive lambda 
```
lambda { me = lambda { |x| puts x; me.call(x+2) if x < 255 } ; me.call(1) }.call
```

### Solution 9
same thing, but passing the lambda around
```
rec = lambda { |v,l| puts v; l.call(v+2,l) if v < 255 }
rec.call(-1,rec)
```

### Solution 10
same recursive algorithm, but in method form
```
def odds(x=1)
  puts x
  odds(x+2) if x < 255
end

odds
```

### Solution 11

```
class Integer
  def odd?
    self[0].nonzero?
  end
end

256.times { |i| puts i if i.odd? }
```

### Solution 12

```
require 'delegate'
class OddNum < DelegateClass(Fixnum)
  def initialize(value)
    value |= 1  # force it odd
    super(value)
  end
  
  def succ
    # note that the delegated succ gets called when we call super
    # and the constructor forces it (up) to the next odd number
    OddNum.new(super)
    # or
    # OddNum.new(self + 1)  # still using the constructor's force to odd
    # or
    # OddNum.new(self + 2)  # being odd all on our own
  end
end

(OddNum.new(1)..255).each { |i| puts i }
```

***

### Print Sum
Write a program that would print the numbers from 0 to 255 but
this time, it would also print the sum of the numbers that have
been printed so far. For example, your output should be something
like this:   
New number: 0 Sum: 0   
New number: 1 Sum: 1   
New Number: 2 Sum: 3   
New number: 3 Sum: 6   
New Number: 255 Sum: ___.   
Do NOT use an array to do this exercise.   

### Solution 1

```
sum = 0
(1..255).each { |n| puts "New number: #{n} Sum: #{sum+=n}" }
```

### Solution 2

```
a = 0
b = 255
c = 0
for i in a..b	
  c = i + c
  puts "New Number: #{i} Sum: #{c}"
end
```

***

### Iterating through an array
Given an array X, say [1,3,5,7,9,13], write a program that would
iterate through each member of the array and print each value on
the screen.  Being able to loop through each member of the array
is extremely important.

```
X = [1,3,5,7,9,13]
```
### Solution 1

```
puts X
```

### Solution 2

```
X.each { |n| puts n } or x.each {|i| puts "Output:=> #{i}"} 
```

### Solution 3

```
puts x.find_all { |i| i }
```

### Solution 4

```
puts 0.upto(x.length) { |i| print x[i], "\n"}
```

### Solution 5

```
x.each_with_index {|val, index| puts "The value of index  #{index} is #{val}" }
```

### Solution 6

```
for index in 0 ... x.size
  puts "x[#{index}] = #{x[index].inspect}"
end
```

***

### Find Max
Write a program (sets of instructions) that takes any array and
prints the maximum value in the array. Your program should also
work with a given array that has all negative numbers
(e.g. [-3, -5, -7]), or even a mix of positive numbers, negative
numbers and zero.

### Solution 1

```
class MaxMinArray
  def MaxMinMethod()
    array = [-3, -5, -7]
    maxNo = array[0]
    minNo = array[0]
    # arrayLength = array.length
    for i in 1..array.length
      if array[i].to_i > maxNo
        maxNo = array[i]
      end
      if array[i].to_i < minNo
        minNo = array[i]
      end
    end
    puts "Maximum no. in the given array: " + maxNo.to_s
    puts "Minimum no. in the given array: " + minNo.to_s
  end
end

MaxiMinArrayObj = MaxMinArray.new
MaxiMinArrayObj.MaxMinMethod()
```

### Solution 2

```
class MinMax
def self.min_function(array=[])
    puts "my array is the following #{array}"
    puts "the length of the array is #{array.length}"
    it = 0
    while array.length > 1
        array.fetch(it).to_i > array.fetch(it-1).to_i ? array.delete_at(it) : array.delete_at(it-1)
        it = array.length-1
    end
    puts array[0]
end
def self.max_function(array=[])
    puts "my array is the following #{array}"
    puts "the length of the array is #{array.length}"
    it = 0
    while array.length > 1
        array.fetch(it).to_i < array.fetch(it-1).to_i ? array.delete_at(it) : array.delete_at(it-1)
        it = array.length-1
    end
    puts array[0]
end
end
MinMax.min_function([18, 19, -17, 0, -3])
MinMax.max_function([18, 19, -17, 0, -3])
```

### Solution 3

```
array = [18, 19, -17, 0, -3, nil].compact

min, max = nil, nil
array.each do |element|
  min = element if min.nil? || element < min
  max = element if max.nil? || max < element
end

puts ["Minimum = #{min}","Maximum = #{max}"].to_s
```

### Solution 4

```
def bubble_sort(array)
  n = array.length
  loop do
    swapped = false

    (n-1).times do |i|
      if array[i] > array[i+1]
        array[i], array[i+1] = array[i+1], array[i]
        swapped = true
      end
    end

    break if not swapped
  end

  array
end
 a =[18, 19, -17, 0, -3, nil].compact
 puts bubble_sort(a)
```

### Solution 5

```
 def mergesort(array)
  def merge(left_sorted, right_sorted)
    res = []
    l = 0
    r = 0

    loop do
      break if r >= right_sorted.length and l >= left_sorted.length

      if r >= right_sorted.length or (l < left_sorted.length and left_sorted[l] < right_sorted[r])
        res << left_sorted[l]
        l += 1
      else
        res << right_sorted[r]
        r += 1
      end
    end

    return res
  end

  def mergesort_iter(array_sliced)
    return array_sliced if array_sliced.length <= 1

    mid = array_sliced.length/2 - 1
    left_sorted = mergesort_iter(array_sliced[0..mid])
    right_sorted = mergesort_iter(array_sliced[mid+1..-1])
    return merge(left_sorted, right_sorted)
  end

  mergesort_iter(array)
end

a =[18, 19, -17, 0, -3, nil].compact
 puts mergesort(a)
```

### Solution 6

```
def mark_sort(array)
  array_max = array.max
  array_min = array.min
  markings = [0] * (array_max - array_min + 1)
  array.each do |a|
    markings[a - array_min] += 1
  end

  res = []
  markings.length.times do |i|
    markings[i].times do
      res << i + array_min;
    end
  end

  res
end
a =[18, 19, -17, 0, -3, nil].compact
puts mark_sort(a)
```

### Solution 7

```
negative_array = [-3, -5, -7]
puts negative_array.max

new_array = [-3, -5, -7, 5, 0, -2, 3]
puts new_array.max
```
***

### Get Average
Write a program that takes an array, and prints the AVERAGE of
the values in the array. For example for an array [2, 10, 3],
your program should print an average of 5. Again, make sure you
come up with a simple base case and write instructions to solve
that base case first, then test your instructions for other
complicated cases. You can use a count function with this assignment.

### Solution 1

```
a = [2, 10, 3, 16, 0 ]
temp = 0
for i in 0...a.count
	temp += a[i].to_f
end
puts "The average of #{a} is #{temp/a.count}"
puts "The average of #{a} is #{temp/a.size}"
puts "The average of #{a} is #{temp/a.length}"
```

### Solution 2

```
a = [2, 10, 3 ]
def average(sequence)  
  sequence.inject(:+).to_f / sequence.length  
end  
puts "The average of #{a} is #{average(a)}"
```

### Solution 3

```
average_array = [2, 10, 3]
puts average_array.reduce(:+) / average_array.size
# reduce(:+) will add all the numbers from the array
```

***

### Array with Odd Numbers
Write a program that creates an array 'Y' that contains all the
odd numbers between 1 to 255. When the program is done, 'y'
should have the value of [1, 3, 5, 7, ... 255].

### Solution 1

```
puts y = (1..255).select(&:odd?)
```

### Solution 2

```
y = ('1'..'255').to_a
y = y.values_at(* y.each_index.select {|i| i.even?}).to_s
puts y
```

***

### Greater Than Y
Write a program that takes an array and returns the number of
values in that array whose value is greater than a given value y.
For example, if array = [1, 3, 5, 7] and y = 3, after your
program is run it will print 2 (since there are two values in
the array that are greater than 3).

### Solution 1

```
array = [1, 3, 5, 7, 2, 9] 
y = 3
a = 0
count = 0
for i in a...array.length
	count += 1 if array[i] > y	
end
puts "numbers greater #{y} is #{count}"
```

### Solution 2

```
array = [1, 3, 5, 7]
i = 0
y = 3
count = 0
begin
	count += 1 if array[i] > y	
	i += 1
end while i < array.length
puts "numbers greater #{y} is #{count}"
```

### Solution 3

```
array = [1, 3, 5, 7]
count = 0
y = 3
array.each{|n| count += 1 if n > y}
puts "numbers greater #{y} is #{count}"
```

### Solution 4

```
array = [1, 3, 5, 7]
count = 0
y = 3
array.length.times do |i|
  count += 1 if array[i] > y
end
puts "numbers greater #{y} is #{count}"
```

### Solution 5

```
array = [1, 3, 5, 7]
count = 0
y = 3
0.upto(array.length-1) { |i| count += 1 if array[i] > y }
puts "numbers greater #{y} is #{count}"
```

### Solution 6

```
array = [1, 3, 5, 7]
count = 0
y = 3
(0..array.length-1).step(1) { |i| count += 1 if array[i] > y}
puts "numbers greater #{y} is #{count}"
```

### Solution 7

```
array = [1, 3, 5, 7]
y = 3
counter = 0
array.each { |array| counter+=1 if array > 3 }
puts counter
```

***

### Square the values
Given any array x, say [1, 5, 10, -2], create an algorithm
(sets of instructions) that multiplies each value in the array
by itself.  When the program is done, the array x should have
values that have been squared, say [1, 25, 100, 4].

### Solution 1

using For loop
```
array = [1, 5, 10, -2] 
for i in 0...array.length
	array[i] = array[i] * array[i]
end
puts "Square the values are #{array}"
```

### Solution 2

Using While loop
```
array = [1, 5, 10, -2]
i = 0
begin
	array[i] = array[i] * array[i]
	i += 1
end while i < array.length
puts "Square the values are #{array}"
```

### Solution 3

```
array = [1, 5, 10, -2] 
i = 0
array.each{|n| 
	n=(n * n);
	array[i] = n
	i += 1
}
puts "Square the values are #{array}"
```

### Solution 4

```
array = [1, 5, 10, -2] 
array.length.times do |n|
	array[n]=(array[n] * array[n])
end
puts "Square the values are #{array}"
```

### Solution 5

```
array = [1, 5, 10, -2] 
0.upto(array.length-1) { |n| array[n]=(array[n] * array[n]) }
puts "Square the values are #{array}"
```

### Solution 6

```
array = [1, 5, 10, -2] 
(0..array.length-1).step(1) {|n| array[n]=(array[n] * array[n])}
puts "Square the values are #{array}"
```

### Solution 7

```
x = [1, 5, 10, -2]
x.each { |x| puts x*x }
```

***

### Eliminate Negative Numbers
Given any array x, say [1, 5, 10, -2], create an algorithm that
replaces any negative number with the value of 0.  When the
program is done, x should have no negative values, say
[1, 5, 10, 0].


### Solution 1

using For loop 
```
array = [1, 5, 10, -2] 
for i in 0...array.length
	array[i] = 0 if array[i] < 0 
end
puts "Eliminate Negative Numbers #{array}"
```

### Solution 2

Using While loop
```
array = [1, 5, 10, -2]
i = 0
begin
array[i] = 0 if array[i] < 0
	i += 1
end while i < array.length
puts "Eliminate Negative Numbers #{array}"
```

### Solution 3

```
array = [1, 5, 10, -2] 
i = 0
array.each{|n| array[i] = 0 if array[i] < 0 ; i += 1}
puts "Eliminate Negative Numbers #{array}"
```

### Solution 4

```
array = [1, 5, 10, -2] 
array.length.times do |i|
	array[i] = 0 if array[i] < 0
end
puts "Eliminate Negative Numbers #{array}"
```

### Solution 5

```
array = [1, 5, 10, -2] 
0.upto(array.length-1) { |i| array[i] = 0 if array[i] < 0 }
puts "Eliminate Negative Numbers #{array}"
```

### Solution 6

```
array = [1, 5, 10, -2] 
(0..array.length-1).step(1) {|i| array[i] = 0 if array[i] < 0}
puts "Eliminate Negative Numbers #{array}"
```

### Solution 7

```
x = [1, 5, 10, -2]
x.each { |x| if x>0 then puts x else puts 0 end }
# x.each { |x| x>0 ? (puts x) : (puts 0) }
```

***

### Max, Min, and Average
Given any array x, say [1, 5, 10, -2], create an algorithm that
prints the maximum number in the array, the minimum value in the
array, and the average of the values in the array.

### Solution 1

```
array = [1, 5, 10, -2] 
sumNo = 0
maxNo = array[0]
minNo = array[0]
for i in 0...array.length
	sumNo += array[i-1].to_f
	if array[i].to_i > maxNo
		maxNo = array[i]
	end
	if array[i].to_i < minNo
		minNo = array[i]
	end
end
puts "Average: #{sumNo / array.length}"
puts "Min: #{minNo}"
puts "Max: #{maxNo}"
```

### Solution 2

```
class MaxMinAvgArray
  def MaxMinMethod()
    array = [1, 5, 10, -2]
    maxNo = array[0]
    minNo = array[0]
    sumNo = 0
    for i in 1..array.length
    	sumNo += array[i-1].to_f
		if array[i].to_i > maxNo
		maxNo = array[i]
		end
		if array[i].to_i < minNo
		minNo = array[i]
		end
    end
    puts "Average no. in the given array: #{sumNo / array.length}"
    puts "Maximum no. in the given array: " + maxNo.to_s
    puts "Minimum no. in the given array: " + minNo.to_s
  end
end

MaxiMinArrayObj = MaxMinAvgArray.new
MaxiMinArrayObj.MaxMinMethod()
```

### Solution 3

```
x = [1, 5, 10, -2]
max = x[0]
min = x[0]
x.each { |x| max=x if x>max }
x.each { |x| min=x if x<min }
puts "Max = #{max}"
puts "Min = #{min}"
puts "Average = #{x.reduce(:+) / x.size.to_f} "
```

***

### Shifting the values in the array
Given any array x, say [1, 5, 10, 7, -2], create an algorithm that
shifts each number by one to the front.  For example, when the
program is done, an x of [1, 5, 10, 7, -2] should become
[5, 10, 7, -2, 0].

### Solution 1

```
array = [1, 5, 10, 7, -2]
array.shift
array.push(0)
puts "#{array}"
```

### Solution 2

```
x = [1, 5, 10, 7, -2]
counter = 0
x.each { x[counter] = x[counter+=1] }
x[x.size-1] = 0
puts x
```

***

### Number to string
Write a program that takes an array of numbers and replaces any
negative number with the string 'Mehdi'.  For example, if array x
is initially [-1, -3, 2] after your program is done that array
should be ['Mehdi', 'Mehdi', 2].

### Solution 1

```
x = [-1, -3, 2]
x.each { |x| if x>0 then puts x else puts 'Mehdi' end }
# x.each { |x| x>0 ? (puts x) : (puts 'Mehdi') }
```

### Solution 2

```
array = [-1, -3, 2]
for i in 1..array.length
	 array[i-1] = "Dojo" if  array[i-1] < 0  	
end
puts "Negetive nomber to string: #{array}"
```

***

## Puzzles
* Create an array with the following values: 3,5,1,2,7,9,8,13,25,32. Print the sum of all numbers in the array. Also have the function return an array that only include numbers that are greater than 10 (E.g. when you pass the array above, it should return an array with the values of 13,25,32 - hint: use reject or find_all method)

### Solution
```
# Create an array with the following values: 3,5,1,2,7,9,8,13,25,32. 
numbers_array = [3,5,1,2,7,9,8,13,25,32]

# Return the sum of all numbers in the array.
puts numbers_array.inject(:+)

# Also have it return an array that only include numbers that are greater than 10.
puts numbers_array.find_all { |number| number > 10 }
puts numbers_array.reject { |number| number < 10 }
```

* Create an array with the following values: John, KB, Oliver, Cory, Matthew, Christopher. Shuffle the array and print the name of each person. Have the program also return an array with names that are longer than 5 characters.

### Solution
```
# Create an array with the following values: John, KB, Oliver, Cory, Matthew, Christopher. 
persons_array = ["John", "KB", "Oliver", "Cory", "Matthew"]

# Shuffle the array and print the name of each person. 
persons_array.shuffle.each { |person| puts person}

# Have the program also return an array with names that are longer than 5 characters.
persons_array.each { |person| puts person if person.length > 5}
```

* Create an array that contains all 26 letters in the alphabet (this array must have 26 values). Shuffle the array and display the last letter of the array. Have it also display the first letter of the array. If the first letter in the array is a vowel, have it display a message

### Solution
```
# Create an array that contains all 26 letters in the alphabet (this array must have 26 values). 
letters_array = Array("a".."z")

# Shuffle the array and display the last letter of the array. 
shuffled_letters = letters_array.shuffle
puts shuffled_letters.last

# Have it also display the first letter of the array.
puts shuffled_letters.first

 # If the first letter in the array is a vowel, have it display a message
puts ["a","e","i","o","u"].include?(shuffled_letters.first) ? shuffled_letters.first+" is a vowel" : shuffled_letters.first+" is not a vowel"
```

* Generate an array with 10 random numbers between 55-100 and have it be sorted (showing the smallest number in the beginning). Display all the numbers in the arrays. Next, display the minimum value in the array as well as the maximum value.

### Solution
```
# Generate an array with 10 random numbers between 55-100.
random_array = Array.new
10.times { random_array.push(rand(55..100)) }
print random_array

# line break only
puts  

# have it be sorted (showing the smallest number in the beginning). Display all the numbers in the arrays. 
puts random_array.sort

# Next, display the minimum value in the array as well as the maximum value.
puts random_array.max
puts random_array.min
```

* Create a random string that is 5 characters long (hint: (65+rand(26)).chr returns a random character)

### Solution
```
# Create a random string that is 5 characters long (hint: (65+rand(26)).chr returns a random character; use a map function and a range to do this).
print string_array = (1..5).map{ rand(65..90).chr }.join

# line break only
puts 

# shorter way
5.times { print rand(65..90).chr }
```

* Generate an array with 10 random strings that are each 5 characters long

### Solution
```
# Generate an array with 10 random strings that are each 5 characters long
string_array = Array.new
10.times { string_array.push((1..5).map{ rand(65..90).chr }.join) } 

# line break only
puts 
print string_array
```

***

## Names
Consider the following codes
```
a = {:first_name => "Mehdi", :last_name => "Zebarjadan"}
b = {:first_name => "Hugh", :last_name => "Laurie"}
c = {:first_name => "Jennifer", :last_name => "Morrison"}
d = {:first_name => "Robert Sean", :last_name => "Leonard"}
e = {:first_name => "Olivia", :last_name => "Wilde"}
names = [a, b, c, d, e]
```
Create a ruby script that goes over each name in the names array and prints something like below.
```
You have 5 names in the 'names' array
The name is 'Mehdi Zebarajadan'
The name is 'Hugh Laurie'
The name is 'Jennifer Morrison'
...
```

### Solution
```
# Create hashes containing key-value pair of first_name and last_name and save it in a variable
a = {:first_name => "Mehdi", :last_name => "Zebarjadan"}
b = {:first_name => "Hugh", :last_name => "Laurie"}
c = {:first_name => "Jennifer", :last_name => "Morrison"}
d = {:first_name => "Robert Sean", :last_name => "Leonard"}
e = {:first_name => "Olivia", :last_name => "Wilde"}

# Put the variables as values in an array
names = [a, b, c, d, e]

# Count and display how many names are there in the array 
puts "You got " + names.count.to_s + " names in the 'names' array"

# Loop through the values of the array
names.each { |name|
	puts "The name is "	+ name.values.join(" ")
}
```

***

## Build a simple version of the Enumerable module 
The most important method in the Enumerable module is the `each` method. Once the `each` method is implemented, we can use that method to implement all of the other methods in the module. We are going to do the same by creating our own `my_each` method first. Then we can use this method to implement other magical methods in this module    

**my_enumerable.rb**
```
module MyEnumerable
	def my_each
		for i in 0..self.length-1
			puts self[i]
		end
	end
end

class Array
	include MyEnumerable
end

[1,2,3,4].my_each { |i| puts i} #prints 1 2 3 4 in the terminal
```