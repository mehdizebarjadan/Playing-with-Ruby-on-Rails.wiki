##Print 1-255
Write a program (sets of instructions) that would print all 
the numbers from 1 to 255.

### Solution 1
Using "For" loop
```
a = 1
b = 15
for i in a..b
  puts "Numbers between #{a} and #{b}" if i==a
  print "#{i}\n"
  puts "This is the end.\n\n" if i==b
end
```