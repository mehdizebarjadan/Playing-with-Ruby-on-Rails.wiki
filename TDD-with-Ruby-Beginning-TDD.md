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


### Practice 1 - Method Testing

We showed how to test an attribute and expect a value to be returned. The same thing can happen for a method. A method just returns a result of some sort or enacts an action which then affects something. You noticed that we have a method called elevator_pitch that we can test as well. In order to test our elevator_pitch method, we will add on to our previous rspec file.

**/project/project_spec.rb**
```
require_relative 'project'
RSpec.describe Project do
  # ...
  # building off our previous example lets add a test to make sure our method returns the correct value
  it 'has a method elevator_pitch to explain name and description' do
    #lets create two new projects
    project1 = Project.new('Project 1', 'description 1')
    project2 = Project.new('Project 2', 'description 2')
    #if we call elevator_pitch method we should expect to get that project name and description back
    expect(project1.elevator_pitch).to eq("Project 1, description 1")
    expect(project2.elevator_pitch).to eq("Project 2, description 2")
  end
end
```
Let's make sure our test passes. We should get 0 failures.
* Add a new method to our Project Class called add_to_team (it should add a new team_member)
* Write an RSpec test for the newly added method

### Answer

**project.rb**
```
class Project
  attr_accessor :name, :description
  @@team_members = 0

  def initialize(name, description)
    @name = name
    @description = description
  end

  def elevator_pitch
    "#{@name} #{@description}"
  end

  def add_to_team
  	@@team_members += 1
  end
end
```

**project_spec.rb**
```
require_relative 'project'

RSpec.describe Project do
  it "is testing the getter and setter for the 'Name' attribute" do 
    test =  Project.new("name", "description")
    test.name = "Name of the Project"
    expect(test.name).to eq("Name of the Project")
  end

  it "is testing the getter and setter for the 'Description' attribute" do 
    test =  Project.new("name", "description")
    test.description = "description of the Project"
    expect(test.description).to eq("description of the Project")
  end

  it "is testing 'Name' and 'Description' for initializer" do 
    test =  Project.new("name", "description")
    expect(test.name).to eq("name")
    expect(test.description).to eq("description")
  end

  it "is testing elevator_pitch method" do
    project1 = Project.new("project1", "description1")
    project2 = Project.new("project2", "description2")
    expect(project1.elevator_pitch).to eq("project1 description1")
    expect(project2.elevator_pitch).to eq("project2 description2")
  end

  it "is testing add_to_team method" do 
    test =  Project.new("name", "description")
    expect(test.add_to_team).to eq(1)
  end
end
```
