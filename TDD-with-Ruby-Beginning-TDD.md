###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [TDD with Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/TDD-with-Ruby) > Beginning TDD

### Writing Tests
How to write Rspec Tests. We will be using our old assignment called `Project.rb` which you hopefully remember. It should look like this:
```
class Project
  attr_accessor :name, :description
  def initialize name, description
    @name = name
    @description = description
  end
  def elevator_pitch
    "#{@name}, #{@description}"
  end
end
```
To run TDD on this class and make sure that it works correctly, there are a few things we must do. First, let's create a folder to host that file as well as our Rspec file. Next, let's create the Rspec file:

**/project/project_spec.rb**
```
# we are going to have to include our Project class in our spec file
require_relative 'project'
# now we can start Rspec
# this line enacts the Rspec library and calls the describe method that takes in the class Project, when doing so it expects to do something
RSpec.describe Project do
  # now we can have Rspec test our Project class
  it 'has a getter and setter for name attribute' do
    # now we can test our Project class
    # lets create a new project and make sure we can set the name attribute
    project = Project.new("Project Name", "I am a project")
    project.name = "Changed Name"
    # we should be able to run that code, now lets make sure its changed.
    # we run the expect method on our projects name and expect our project name to now equal the value of Changed Name, this returns true or false
    expect(project.name).to eq("Changed Name")
  end 
end
```
Let's run it and make sure it works. In your terminal, let's navigate to that folder and run:
```
rspec project_spec.rb
```
Later on, we will have multiple test files in our directory. To run them all at once, we can do the following command:
```
rspec .
```
We should see 0 failures! When we call `"rspec ."`, we run all of that previous Rspec code that we wrote. In the end, it is just Ruby being interpreted and not some unusual foreign language. Similar to how we would write ruby code in our `.rb` file or terminal to check if our implementation is functioning correctly, we are just enacting a testing Library to do it for us instead. It allows our code to reach a new level of trust, especially with the more testing we do.

**Remember, in TDD, we first write a failing test, then produce the minimal code to pass that test, and finally refactor the code that we just wrote.**
