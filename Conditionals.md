###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [Fundamentals](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals) > Conditionals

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
**If** statements let positive energy in, while **unless** statements let negative energy in.

## **nil**   
We combine if and else statements with an expression that evaluates to true or false. In Ruby, only two things are false: nil and false. What does this mean? This means that an empty string returns true.

**Positive energy**
```
if ""
  puts "I am positive"
end

if 0
  puts "I am positive"
end
```
## **Negative energy**
```
unless nil
  puts "I am negative"
end

unless false
  puts "I am negative"
end
```
## **Inline Conditionals**   
We can write an if/unless statement in one line:
```
puts "I am positive" if "hello"
puts "I am positive" if 29
puts "I am negative" unless nil
puts "I am negative" unless false
```