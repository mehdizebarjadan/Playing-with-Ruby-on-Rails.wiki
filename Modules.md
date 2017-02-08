###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [Fundamentals](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals) > Modules

[ [+] ](https://ruby-doc.org/core-2.2.2/Module.html) [Modules documentation](https://ruby-doc.org/core-2.2.2/Module.html)
***
Modules are very similar to Classes. In fact a Module is a superclass of a Class.
```
Class.superclass        # => Module
```
A Module is a collection of methods and constants.The methods in a module may be _**instance methods**_ or _**module methods**_.    
Instance methods appear as methods in a class when the module is included, module methods do not. Conversely, module methods may be called without creating an encapsulating object, while instance methods may not.

***