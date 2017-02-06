One key difference is that Ruby uses the term '**elsif**' instead of '**else if**'

```
number = 15
if number % 3 == 0 && number % 5 == 0
  puts "both conditions are met"
elsif number % 3 == 0
  puts "Number % 3 = 0"
elsif number % 5 == 0
  puts "Number % 5 = 0"
end
```
Sometimes we want to do something if something is not true:
```
if !(age < 21)
  puts "You are the man!"
else
  puts "You are under age babe!"
end
```
This is quite hard to read. Ruby makes this kind of statement beautiful with unless:
```
unless age < 21
  puts "You are the man!"
else
  puts "You are under age babe!"
end
```