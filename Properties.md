###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [OOP](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP) > Properties


```
class User
  def first_name
    @first_name
  end
end
```

```
class User
  attr_reader :last_name
  attr_writer :last_name
end
```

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
kobe.first_name= "Kobe"
kobe.last_name = "Bryant"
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
steph = User.new("Stephen", "Curry")
```