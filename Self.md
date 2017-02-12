###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [OOP](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP) > Self

Self refers to whatever object called that method. In Ruby, everything is an object so self can mean a lot of different things.
```
class Cat < Mammal
  def jerk
    puts 'scratching you...'
  end 
  def speak  
    puts "Meow"  
  end
  def who_am_i
    puts self       #=> Give the class name
  end
end  
chloe = Cat.new
chloe.who_am_i    #=> prints the cat object
```
Likewise, we can also return self to allow the chaining of methods.
```
class Cat < Mammal
  def jerk
    puts 'scratching you...'
    return self 
  end 
  def speak  
    puts "Meow"
    return self   
  end
  def who_am_i
    puts self
    return self 
  end
end  
chloe = Cat.new
chloe.speak.who_am_i.jerk
```
When ending a method, Ruby will return the last thing we mentioned so both return self and just self in our methods do the same thing.
```
class Cat < Mammal
  def jerk
    puts 'scratching you...'
    self 
  end 
  def speak  
    puts "Meow"
    self   
  end
  def who_am_i
    puts self
    self 
  end
end  
chloe = Cat.new
chloe.speak.who_am_i.jerk
```