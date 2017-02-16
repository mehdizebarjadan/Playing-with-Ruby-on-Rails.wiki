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


***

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

***

### Practice 2 - Bank Account TDD

Let's apply TDD directly to our Bank Account class we created in the last chapter.

**/bankaccount/bankaccount_spec.rb**
```
require_relative 'bankaccount'
RSpec.describe BankAccount do
  
end
```
Let's start testing our Bank Account class. Create the following tests:
* Has a method for retrieving the checking account balance
* Has a method that retrieves the total account balance
* Has a method that allows the user to withdraw cash
* Raises an error if a user tries to withdraw more money than they have in the account
* Raises an error when the user tries to print out how many bank accounts there are
* Raises an error when the user tries to set the interest rate
* Raises an error when the user tries to set any attribute

### Answer

**bankAccount.rb**
```
class BankAccount
  attr_accessor :account_number, :chequing_balance, :saving_balance
  @@accountCount = 0

  def initialize
  	createAccountNumber
    @chequing_balance = 1000
    @saving_balance = 20000
    @interest_rate = 0.04
    @@accountCount += 1
  end

  def chequingAccountBalance
  	"You have $#{@chequing_balance} in your chequing account."
  end

  def savingAccountBalance
  	puts "You have $#{@saving_balance} in your saving account."
  	self
  end
  
  def deposit(amount, account)
	if account == "saving"
		@saving_balance += amount
		puts "$#{amount} deposited to your saving account"
	else
		@chequing_balance += amount
		puts "$#{amount} deposited to your chequing account"
	end
  end

  def withdraw(amount, account)
		if account == "saving"
			if amount < @saving_balance
				@saving_balance -= amount
			else
				"Sorry, The transaction was declined due to insufficient funds in your  saving account."
			end
		else
			if amount < @chequing_balance
				@chequing_balance -= amount
			else
				"Sorry, The transaction was declined due to insufficient funds in your  chequing account."
			end
		end
	end

	def totalBalance
		"Your total balance is: #{@chequing_balance + @saving_balance}"
	end

	def account_information	
		puts "User Account Number: #{@account_number}"
		puts "Total Money: #{@chequing_balance + @saving_balance}"
		puts "Chequing account balance: $#{@chequing_balance} "
		puts "Saving account balance: $#{@saving_balance}"
		puts "Interest Rate is: #{@interest_rate * 100}%"	
	end

	def accountCounter
		"Number of account: #{@@accountCount}"
	end

  private
    attr_accessor :interest_rate

    def createAccountNumber
	  @account_number = rand.to_s[2..7]
    end
	
end
```

**bank_spec.rb**
```
require_relative 'bankAccount'

RSpec.describe BankAccount do

    before do 
      @test =  BankAccount.new
    end

    it "is testing chequingAccountBalance method" do
      expect(@test.chequingAccountBalance).to eq("You have $1000 in your chequing account.")
    end

    it "is testing totalBalance method" do
      expect(@test.totalBalance).to eq("Your total balance is: 21000")
    end

    it "is testing withdraw method" do
      chequing = @test.withdraw(100, "chequing")
      saving = @test.withdraw(1000, "saving")
      expect(chequing).to eq(900)
      expect(saving).to eq(19000)
    end

    it "is Error testing for withdraw method" do
      chequing = @test.withdraw(1100, "chequing")
      saving = @test.withdraw(21000, "saving")
      expect(chequing).to eq("Sorry, The transaction was declined due to insufficient funds in your  chequing account.")
      expect(saving).to eq("Sorry, The transaction was declined due to insufficient funds in your  saving account.")
    end

    it "Raises an error when the user tries to print out how many bank accounts there are" do
      expect{@test.accountCount}.to raise_error(NoMethodError)
      expect{BankAccount.accountCount}.to raise_error(NoMethodError)
    end

    it "Raises an error when the user tries to set the interest rate" do
      expect{@test.interest_rate(0.1)}.to raise_error(NoMethodError)
    end
    
    it 'Raises an error when the user tries to set any attribute' do
      expect{@test.account_number(99)}.to raise_error(ArgumentError)
      expect{@test.chequing_balance(7000)}.to raise_error(ArgumentError)
      expect{@test.saving_balance(6000)}.to raise_error(ArgumentError)
      expect{@test.accountCount(888)}.to raise_error(NoMethodError)
      expect{BankAccount.accountCount(888)}.to raise_error(NoMethodError)
    end
   
end

```

***

### Practice 3 - Wizard TDD

**/human/wizard_spec.rb**
```
require_relative 'wizard'
RSpec.describe Wizard do
  
end
```
Create the following tests:
* Wizard has a default health of 50 and intelligence of 25
* Wizard has a heal method that increases health by 10
* Wizard has an ancestor chain that includes Human
* Wizard has a fireball method that attacks an object and reduces the object's health

### Answer

**wizard.rb**
```
require_relative 'human'

class Wizard < Human
  def initialize
    super
    @health = 50
    @intelligence = 25
  end

  def heal
    @health += 10
  end
end

```

**wizard_spec.rb**
```
require_relative 'wizard'

RSpec.describe Wizard do
  it 'is testing the ancestor to have human incuded' do
    test = Wizard.ancestors.include?(Human)
    expect(test).to eq(true)
  end

  it 'is testing heal method functionality' do
    test = Wizard.new
    test.heal
    expect(test.health).to eq(60)
  end

  it 'is testing the initialize defult value' do
    test = Wizard.new
    expect(test.health).to eq(50)
    expect(test.intelligence).to eq(25)
  end
end

```

**human.rb**
```
class Human
  attr_accessor :strength, :intelligence, :stealth, :health

  def initialize
    @strength = 3
    @intelligence = 3
    @stealth = 3
    @health = 100
  end

  def attack(obj)
    if obj.class.ancestors.include?(Human)
      obj.health -= 10
      true
    else
      false
    end
  end
end
```

**human_spec.rb**
```
require_relative 'human'

RSpec.describe Human do
  describe 'testing initialize default value and getter-setter and attack method Functionality' do
    before do
      @test = Human.new
      @human = Human.new
    end

    it 'is testing initialize default value' do
      expect(@test.strength).to eq(3)
      expect(@test.intelligence).to eq(3)
      expect(@test.stealth).to eq(3)
      expect(@test.health).to eq(100)
    end

    it 'is testing getter and setter' do
      @test.strength = 0
      expect(@test.strength).to eq(0)
      @test.intelligence = 0
      expect(@test.intelligence).to eq(0)
      @test.stealth = 0
      expect(@test.stealth).to eq(0)
      @test.health = 0
      expect(@test.health).to eq(0)
    end
  
    it 'is testing to see if object inherits from Human' do
      notHuman = Array.new
      result1 = @test.attack(@human)
      expect(result1).to eq(true)

      result2 = @test.attack(notHuman)
      expect(result2).to eq(false)
    end

    it "is testing the decreasing obj health by attach method" do
      @human.health = 10
      @test.attack(@human)
      expect(@human.health).to eq(0)
    end
  end 
end
```