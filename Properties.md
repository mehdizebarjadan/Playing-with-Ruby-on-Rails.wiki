###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [OOP](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP) > Properties

### Attributes
Think of attributes as columns in a database and each row as an instance of the class User.

In Ruby, we don't always need to specify what we are returning with the return keyword. By default, Ruby will return whatever was evaluated last. 
```
class User
  def first_name
    return @first_name
  end
end
----------------------
class User
  def first_name
    @first_name
  end
end
```
write getters and setters for our attributes. The **attr_reader** creates a getter method called _'last_name'_ while **attr_writer** creates a setter method called _'last_name(val)'_.
```
class User
  attr_reader :last_name
  attr_writer :last_name
end
```
We can create a getter and setter method for an attribute with just this line instead:
```
class User
  attr_accessor :first_name
  attr_accessor :last_name
end
```


Initialize
Often times, we want to initialize the instance variables while the object is being created. Yes, we can always do User.new and set the attributes with setter methods but Ruby provides us with an easier way of initializing instance variables. We can add an initialize method below so that we can instantiate objects with specific values.

Instead of doing this...
```
class User
  attr_accessor :first_name, :last_name
end
kobe = User.new
kobe.first_name= "Mehdi"
kobe.last_name = "Zebarjadan"
```
We can do this now...
```
class User
  attr_accessor :first_name, :last_name
  def initialize(f_name, l_name)
    @first_name = f_name
    @last_name = l_name
  end
end
mehdiZ = User.new("Mehdi", "Zebarjadan")
```