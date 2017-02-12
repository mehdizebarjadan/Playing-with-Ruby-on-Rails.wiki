###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [OOP](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP) > Inheritance


A class can inherit functionality and variables from a superclass, sometimes referred to as a parent class or base class. Ruby does not support multiple inheritances and so a class in Ruby can have only one superclass. The syntax is as follows:
```
  class ParentClass
    def a_method
      puts 'b'
    end
  end

  class SomeClass < ParentClass  #=> < means inherit (or "extends" if you are from Java background)
    def another_method
      puts 'a'
    end
  end
  instance = SomeClass.new
  instance.another_method        # => "a"
```
All non-private variables and functions are inherited by the child class from the superclass.

### Example
```
class Mammal 
  def initialize
    puts 'I am alive!'
  end
  def breathe  
    puts 'Inhale and exhale' 
  end  
end
```
The class Cat will inherit from the Mammal class we previously created. 
```
class Cat < Mammal     #=> inherits from the Mammal class 
  def jerk
    puts 'scratching you...'
  end 
  def speak  
    puts "Meow"  
  end  
end
chloe = Cat.new        #=> creates new class called Cat, 'I am alive!' should print on the screen
chloe.jerk             #=> prints 'scratching you' on the screen
chloe.speak            #=> prints 'Meow'
chloe.breathe          #=> can access the Mammal methods as well, prints 'Inhale and exhale'
```