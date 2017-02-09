###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [OOP](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP) > Methods

[ [+] ](http://ruby-doc.org/core-2.2.2/Method.html) [Method documentation](http://ruby-doc.org/core-2.2.2/Method.html)

The following are instance methods.   
```
 class MyClass
   def some_method
     puts 'something'
   end
 end
 something = MyClass.new
 something.some_method  # => "something"
```
If we want our **`User`** Class to say who this user is, we can declare it like the following:
```
class User
  attr_accessor :first_name, :last_name
  def initialize(f_name, l_name)
    @first_name = f_name
    @last_name = l_name
  end
  def my_name
    puts "I am #{@first_name}"
  end
end
mehdiZ = User.new("Mehdi", "Zebarjadan")
mehdiZ.my_name  #=> prints 'I am Mehdi'
```
Notice that we used double quotations in that puts statement. Doing so allows us to then use #{ } to spit out a variable.

Class methods are declared similarly to the instance methods above, except that they are prefixed by _**self**_, or the _**class name**_, followed by a period. These methods are executed at the Class level and may be called without an object instance. They cannot access instance variables but do have access to class variables.