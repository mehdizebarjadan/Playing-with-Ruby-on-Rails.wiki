###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [OOP](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP) > Require


### Requiring Files
In cases where you must write hundreds of lines of code, it is very important to be organized.    
Let's create two separate files in the same folder:
```
mkdir animals
cd animals
touch mammal.rb
touch cat.rb
```
Now, we can work on having `cat.rb` have access to all of the code in the `mammal.rb`. Let's put these lines of code in our two files.

### animals/mammal.rb
```
puts 'I am in the mammal file'
```
### animals/cat.rb
```
puts 'I am in the cat file'
require_relative 'mammal'
```
Now lets run this command in our terminal:
```
ruby cat.rb
```
You should see `'I am in the cat file'` and then `'I am in the mammal file'` appear in your terminal. Require Relative looks in your local directory and loads up a ruby file that matches that name. Now that we know this we can move the Mammal class to the mammal.rb and the Cat class to the cat.rb.

### animals/mammal.rb
```
class Mammal
  attr_accessor :alive
  def initialize
    @alive = true
    puts 'I am alive!'
    self
  end
  def breathe  
    puts 'Inhale and exhale' 
    self
  end  
end
```
### animals/cat.rb
```
require_relative 'mammal'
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
    puts self     #=> Give the class name
    self
  end
end
chloe = Cat.new
chloe.jerk.speak.breathe.who_am_i
```
Now let's run this command in our terminal:
```
ruby cat.rb
```

Output
```
 I am alive!               # -> mammal.rb > Mammal class > initialize method

 scratching you...         # -> cat.rb > Cat class > jerk method

 Meow                      # -> cat.rb > Cat class > speak method

 Inhale and exhale         # -> mammal.rb > Mammal class > breathe method

 #<Cat:0x007fb6d182f930>   # -> cat.rb > Cat class > who_am_i method
```