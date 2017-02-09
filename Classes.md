###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [OOP](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP) > Classes

[ [+] ](https://ruby-doc.org/core-2.2.2/Class.html) [Class documentation](https://ruby-doc.org/core-2.2.2/Class.html)

# Class   
A class in Ruby always starts with the keyword `class` followed by the name of the class. **_The name should always be in initial capitals_**. 

```
class User
end
```
In Ruby, we can always reopen classes and add the changes. If we use the class keyword and the class already exists, whatever we write will extend the current class. However, if the class doesn't exist it will just create a new class.


### Create new instances of _**`User`**_   
```
user1 = User.new
user2 = User.new
```
```
user1 == user2   # => false
```

# Variables
### Local Variable
Defined in a method. Begins with a lowercase letter or _.

### Instance Variable
Begins with @ and has a default value of _nil_.

### Class Variable
Begins with @@ and must be initialized before being used in methods. Class variables are rarely used.

### Global Variable
Begins with $ and has a default value of _nil_. Avoid using this, if possible, since it is available everywhere.

# Class Example
```
class PizzaPizza 
  @@no_of_branches = 0 
  def initialize(id, name, address) 
    @branch_id = id 
    @branch_name = name 
    @branch_address = address 
    @@no_of_branches += 1 
    puts "\nCreated branch #{@@no_of_branches}" 
  end 
  def hello 
    puts "Hello PizzaPizza!" 
  end 
  def displayAll 
    puts "Branch ID: %d" % @branch_id 
    puts "Branch Name: %s" % @branch_name 
    puts "Branch Address: %s" % @branch_address 
  end 
end 
# now using above class to create objects 
branch = PizzaPizza.new(29, "Toronto PizzaPizza", "Steels ON") 
branch.displayAll 
branch2 = PizzaPizza.new(80, "Downtown PizzaPizza", "Yonge ON") 
branch2.displayAll
```