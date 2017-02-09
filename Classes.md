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