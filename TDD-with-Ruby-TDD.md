###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [TDD with Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/TDD-with-Ruby) > TDD


### Test Driven Development
We can truly start practicing Test Driven Development by creating a Class and testing our code throughout. The key for TDD is to not go too long without writing a test. It's not common practice to write a test for each line of code, however, it is a common practice to write a test for each important aspect of a project. Things like attributes and methods come to mind. Later on, it can be for server status codes if fields are properly being filled out or if we get errors when we create a new user in our database. For now, let's keep learning the basics.

If we were to apply Test Driven Development practices to our coding when we were creating our Project class, we would first write our test and run it. It will obviously fail because we have no code.

**/project/project.rb**
```
class Project
end
```
**/project/project_spec.rb**
```
require_relative 'project'
RSpec.describe Project do
  it "has a getter and setter for name attribute" do
    project = Project.new
    project.name = "Project Name"
    expect(project.name).to eq("Project Name")
  end
end
```
In the terminal, run "rspec project_spec.rb". You should get the following:

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/error1.png)](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/TDD-with-Ruby-TDD)   


Now that our test failed, the second step is to write the minimal code to make the test pass. Let's modify our class so we no longer have failures.

**/project/project.rb**
```
class Project
  def name=(name)
    @name = name
  end
  def name
    @name
  end
end
```
Running the test again, we get:

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/success1.png)](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/TDD-with-Ruby-TDD) 

The third step of TDD is refactoring. We know that if we need getter and setters for an attribute, we can use the attribute accessor functionality.

**/project/project.rb**
```
class Project
  attr_accessor :name
end
```
Finally, let's run the test one last time for this attribute:

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/success2.png)](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/TDD-with-Ruby-TDD) 

As you can see, we correctly followed the work flow of TDD. Write a failing test, make the test pass, and then refactor our code. Keeping with the principles of TDD, pass the following tests.

**/project/project_spec.rb**
```
require_relative 'project'
RSpec.describe Project do
  it "has a getter and setter for name attribute" do
    project = Project.new
    project.name = "Name"
    expect(project.name).to eq("Name")
  end

  it "has a getter and setter for the description attribute" do
    project = Project.new
    project.description = "Description"
    expect(project.description).to eq("Description")
  end
  
  it 'has a method elevator_pitch to explain name and description' do
    project = Project.new
    project.name = "Name"
    project.description = "Description"
    expect(project1.elevator_pitch).to eq("Name, Description")
  end
end
```
After you pass the tests, find a way we can refactor our test code (hint: D R Y)