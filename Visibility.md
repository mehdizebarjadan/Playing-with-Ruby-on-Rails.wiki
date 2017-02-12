###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [OOP](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP) > Visibility

# Private/Protected
By default, all methods in Ruby classes are public - accessible by anyone. To create a private or protected method, you can do the following:
```
class MyObj
  def public_method 
  end

  protected               # all methods that follow will be protected methods
  def protected_method
  end
  def protected_method2
  end

  private                 # all methods that follow will be made private: not accessible for outside objects
  def private_method
  end
  def private_method2
  end
end
```
if you inherit, the protected method could use but private would not be accessible from inherit or outside the method

eg.:
```
class spade < Heart 
```