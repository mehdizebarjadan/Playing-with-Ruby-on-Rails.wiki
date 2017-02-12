###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [OOP](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP) > Practices

# [Project](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP-Practices#project-1)
# [Math](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP-Practices#math-1)

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/ruby02.png)](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices)
 
## Project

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

## Math

