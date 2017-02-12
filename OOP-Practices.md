###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [OOP](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP) > Practices

# [Project](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP-Practices#project-)
# [Math](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP-Practices#math-)
# [Animal health](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP-Practices#Animal health-)

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/ruby02.png)](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices)
 
## Project [↑](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP-Practices#project)

* Create a Project Class that has the following attributes: Project name, Project description.    
* There should also be a method in there called elevator_pitch which should state what the project name is and what the project description is.

Example:
```
class Project
  #your code here
end
project1 = Project.new("Project 1", "Description 1")
puts project1.name        #=> prints out Project 1
project1.elevator_pitch   #=> prints out 'Project 1, Description 1"
```
Answer
```
class Project
	attr_accessor :name, :description

	def initialize(name, description)
		@name = name
		@description = description
	end

	def name
		puts @name
	end

	def elevator_pitch
		puts "#{@name}, #{@description}"
	end
end

project1 = Project.new("Project 1", "Description 1")
project1.name #prints out Project 1
project1.elevator_pitch #prints out 'Project 1, Description 1"
```

## Math [↑](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP-Practices#math)
This exercise will use 'return self'. If the method returns itself (an instance of itself), we can chain methods. Also, in order for your function to receive a varied number of parameters, you will need to use the splat operator:

**The Splat Operator (*array)**

\*  ← what is this character?    
You probably know it as the arithmetic operator for multiplication (eg. 2 * 3 ⇒ 6), but did you know that it also serves as Ruby’s Splat Operator?  

Use splat operators when you can’t be sure how many arguments a function is going to be passed.  

Example:
```
def test *param
 print param
end

test 1, 2, 3, 4, 5 # ⇒ [1, 2, 3, 4, 5]
# many parameters condensed into a single array using splat arguments
```
* Develop a ruby class called Math that has the following functions: add, subtract. Have these 2 functions take at least 1 parameter.    
Math.new.add(2).add(2, 5).subtract(3, 2).result should perform 0+2+(2+5)-(3+2) and return 4.   

* Modify Math to take an array as a parameter with as many values passed into the array as needed.    
Example:    
Math.new.add(1).add([3, 5, 7, 8], [2, 4.3, 1.25]).subtract([2,3], [1.1, 2.3]).result    
should do 0+1+(3+5+7+8)+(2+4.3+1.25)-(2+3)-(1.1+2.3) and return its result.   

Answer
```
class Math
	attr_accessor :result

	def initialize
		@result = 0
	end

	def add(*arg)
		if arg.class == Array
			@result += arg.flatten.reduce(:+)
		else
			@result += arg
		end
		self
	end

	def subtract(*arg)
		if arg.class == Array
			@result -= arg.flatten.reduce(:+)
		else
			@result -= arg
		end
		self
	end
end

puts Math.new.add(2).add(2, 5).subtract(3, 2).result
puts Math.new.add(1).add([3, 5, 7, 8], [2, 4.3, 1.25]).subtract([2,3], [1.1, 2.3]).result
```

## Animal health [↑](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP-Practices#animal-health)