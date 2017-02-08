###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [Fundamentals](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals) > Modules

[ [+] ](https://ruby-doc.org/core-2.2.2/Module.html) [Modules documentation](https://ruby-doc.org/core-2.2.2/Module.html)
***
A Module is a collection of methods and constants.The methods in a module may be _**instance methods**_ or _**module methods**_.    
Modules are very similar to Classes. In fact a Module is a superclass of a Class.
```
Class.superclass        # => Module
```
Instance methods appear as methods in a class when the module is included, module methods do not. Conversely, module methods may be called without creating an encapsulating object, while instance methods may not.

***
We use a module to group together a collection of variables and methods (very similar to a class). However, we should use a module if it is meant to be included within a class and we should use a class if we are going to instantiate something. What does it mean by including a module?

### Printer Module
Let's create our own module and include it within the String class and the Array class.    

>**module_practice/printer_module.rb**
```
module Printer
  def print_each_element
    for i in 0...self.length
      puts self[i]
    end
  end
end
```

We are including this module into the Array class and the String class so that its instances can be sent:   
   
>**module_practice/main.rb**
```
require_relative 'printer_module'
class Array
  include Printer
end
class String
  include Printer
end
[1,2,3].print_each_element
"hello".print_each_element
```

We could have used a Printer class and have Array and String inherit from it so that the methods are available, but it makes more sense to include a module because a Printer is not really related to an Array or a String.

#Enumerable
[ [+] ](http://ruby-doc.org/core-2.2.2/Enumerable.html) [Reference](http://ruby-doc.org/core-2.2.2/Enumerable.html)

Enumerable is just a module that is included in Arrays and Hashes. We can verify this by looking at the ancestors. Ancestors contain the list of Classes and Modules that a class inherits/includes.
```
Array.ancestors  # => [Array, Enumerable, Object, Kernel, BasicObject]
Hash.ancestors   # => [Hash, Enumerable, Object, Kernel, BasicObject]
```
Arrays and Hashes both have the Enumerable and the Kernel module included. This means that any method declared in these two modules are available to the instances of the Array or Hash class. Arrays and Hashes also inherit from the Object class and the BasicObject class. This is what people mean when they say: in Ruby, everything is an object. If we look at the ancestor chain, it always ends with Object and BasicObject.
```
Fixnum.ancestors # => [Fixnum, Integer, Numeric, Comparable, Object, Kernel, BasicObject]
```
The Enumerable module has many methods that make Ruby very fun to work with. The Enumerable module is equivalent to the underscore library for JavaScript except that it comes pre-baked with Ruby.

# Method Lookup
When we send a message to an object, it first looks within its own class if that method exists. If not, we move up our ancestor chain to see if that message exists. We keep going up until we either find the message that we know how to respond to or we reach the end of our ancestor chain and say no message (method) was found.

**`{ hello: "goodbye" }.to_s`**
![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/Method_Lookup.gif)

### Useful enumerable methods:
[**Iterators**](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Iterators) are extremely important for Ruby. 

### Build a simple version of the Enumerable module 
The most important method in the Enumerable module is the each method. Once the each method is implemented, we can use that method to implement all of the other methods in the module. We are going to do the same by creating our own my_each method first. Then we can use this method to implement other magical methods in this module    

**my_enumerable.rb**
```
module MyEnumerable
	def my_each
		for i in 0..self.length-1
			puts self[i]
		end
	end
end

class Array
	include MyEnumerable
end
[1,2,3,4].my_each { |i| puts i} #prints 1 2 3 4 in the terminal
```