###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [Fundamentals](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals) > Puts

**Puts**: echo out with new line.
(**Print**: echo out without new line)


Create a ruby file
```
mkdir fileName.rb
```
add following code and save
```
put "hi"

BEGIN {
 puts "this is the begin block"
}

END {
 puts "this is the end block"
}
```
execute the ruby file
```
ruby fileName.rb
``` 
output:
```
this is the begin block
hi
this is the end block
```

***

Using variables:
```
a = 29
b = 11
c = a + b

# you can write all in one line 
# a = 29; b = 11; c = a + b

puts c
```
output:
```
40
```

***
Print out in one line using Puts
```
first_name = "Mehdi"
last_name = "Zebarjadan"

puts "Your Name is "+first_name+" "+last_name
puts "First name is #{first_name} and last name is #{last_name}"
puts "First name is %s and last name is %s" % [first_name, last_name]
#    %d = decimal, %f = float, %s = string
puts "I am 5'10\" tall"
#    \t = tab, \n = new line => ex.: puts "\t\tI am\n 5'10\" tall"
```


output:
```
Your Name is Mehdi Zebarjadan
First name is Mehdi and last name is Zebarjadan
First name is Mehdi and last name is Zebarjadan
I am 5'10" tall
```