###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [OOP](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP) > Practices

## [Project](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP-Practices#project-)
## [Math](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP-Practices#math-)
## [Health](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP-Practices#health-1)
* [Animal](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP-Practices#animal-)
* [Human](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP-Practices#human-)

## [Bank Account](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP-Practices#bank-account-)

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/ruby02.png)](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices)
 
## Project [↑](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP-Practices#home----ruby--oop--practices)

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

## Math [↑](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP-Practices#home----ruby--oop--practices)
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

## Health 
### Animal [↑](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP-Practices#home----ruby--oop--practices)

Create a file mammal.rb. In this file, create a Mammal Class with a health value of 150.   
Also add a method called display_health, which when invoked, prints the health of the Mammal.

In a separate file (dog.rb) create a class called dog that inherits from the Mammal class and do the following:
 * Default health by 150 (inherited)
 * A method called pet, which when invoked, increase the health by 5
 * A method called walk, which when invoked, decreases the health by 1
 * A method called run, which when invoked, decreases the health by 10
 * A method called display_health (inherited)
 * Have the Dog walk three times, run twice, petted once, and have it display its health.

Create another class called chipmunk that inherits from Mammal.
 * Have the default health be 170
 * Add a new method called fly, which when invoked, decreased the health by 10.
 * Add a new method called attack_town, which when invoked, decreased the health by 50.
 * Add a new method called eat_humans, which when invoked, increases the health by 20.
 * Have the chipmunk attack_town three times, eat_humans twice, fly twice, and have it display its health. When the chipmunk's displayHealth function is called have it say 'this is a chipmunk!' before it displays the default information (make sure you still call the parent's display_health function).

Answer   

**mammal.rb**
```
class Mammal
	attr_accessor :alive, :health
	def initialize
		@alive = true
		puts 'I am alive!'
		self
	end
	def breathe  
		puts 'Inhale and exhale' 
		self
	end
	def DisplayHealth
		puts "Health is: #{@health}"
		self
	end
end
```

**dog.rb**
```
require_relative 'mammal'
class Dog < Mammal
	def initialize
		@health = 150
	end
	def pet
		@health += 5
		self
	end
	def walk
		@health -= 1
		self
	end
	def run
		@health -= 10
		self
	end
end

doge = Dog.new
doge.walk.walk.walk.run.run.pet.DisplayHealth
```

**chipmunk.rb**
```
require_relative 'mammal'
class Chipmunk < Mammal
	def initialize
		@health = 170
	end
	def fly
		@health -= 10
		self
	end
	def attack_town
		@health -= 50
		self
	end
	def eat_humans
		@health += 20
		self
	end
	def DisplayHealth
		puts "this is a Chipmunk!"
		super
	end
end

chipmunk = Chipmunk.new
chipmunk.attack_town.attack_town.attack_town.eat_humans.eat_humans.fly.fly.DisplayHealth
```

### Human [↑](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP-Practices#home----ruby--oop--practices)

**human.rb**
```
class Human
end
```
Create a class with four attributes: strength, intelligence, stealth, and health.
Default value of 3 for strength, stealth and intelligence.   
Health should have a default value of 100.
Add a new method called attack, which when invoked, should attack another object (i.e., decrease its health) if the object it is attacking inherits from the Human class.   
Hint: you can check ancestors of a object by using .class.ancestors   

Create three different classes that all inherit from the Human class after created.   

**wizard.rb**
```
class Wizard
end
```

**ninja.rb**
```
class Ninja
end
```

**samurai.rb**
```
class Samurai 
end
```

 * Wizard should have a default health of 50 and intelligence of 25
 * Wizard should have a method called heal, which when invoked, heals the Wizard by 10
 * Wizard should have a method called fireball, which when invoked, decrease the health of whichever object it attacked by 20
 * Ninja should have a default stealth of 175
 * Ninja should have a steal method which, when invoked, attacks an object and increases the Ninjas health by 10
 * Ninja should have a get_away method which, when invoked, decreases its health by 15
 * Samurai should have a default health of 200
 * Samurai should have method called death_blow, which when invoked, attacks an object and decreases its health to 0
 * Samurai should have a method called meditate, which when invoked, heals the Samurai back to full health
 * Samurai should have a class method called how_many, which when invoked, displays how many Samurai's there are

Answer   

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
    if obj.class.ancestors.include?(Human)   # => check if the attacked object's class is Human or inherits from the Human class
      obj.health -= 10
      true                                   # => stating true below will automatically return the boolean true
    else
      false
    end
  end
end
```

**wizard.rb**
```
require_relative 'human'
class Wizard < Human
	def initialize
		@health = 50
		@intelligence = 25
	end

	def heal
		@health += 10
	end

	def fireball(obj)
		attack(obj)
		obj.health -= 20
	end
end
```

**ninja.rb**
```
require_relative 'human'
class Ninja < Human

	def initialize
		@stealth = 175
	end

	def steal(obj)
		attack(obj)
		@health += 10
	end

	def get_away
		@health -= 15
	end
end
```

**samurai.rb**
```
require_relative 'human'
class Samurai < Human
	@samurai_counter = 0

	class << self
		attr_accessor :samurai_counter
	end

	def initialize
		@health = 200
		self.class.samurai_counter += 1
	end

	def death_blow(obj)
		attack(obj)
		obj.health = 0
	end

	def meditate
		@health = 200
	end

	def how_many
		puts "There are #{self.class.samurai_counter} samurais"
	end
end

batusai = Samurai.new
batusai.how_many
```

## Bank Account [↑](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/OOP-Practices#home----ruby--oop--practices)

Create a BankAccount class.   
This class will recreate some of the common Account transactions that normally occur for a bank account such as    
displaying your account number, checking and savings amount, total amount.    
There are also methods to invoke such as    
depositing a check, checking your balance, withdrawing money

**bank_account.rb**
```
class BankAccount
     
end
```
 * BankAccount should have a method that returns a user's account number, account number should be generated by a private method, account number should be random
 * BankAccount should have a method that returns the user's checking account balance
 * BankAccount should have a method that returns the user's saving account balance
 * BankAccount should allow a user to deposit money into either their checking or saving account
 * BankAccount should allow a user to withdraw money from one of their accounts, return an error if there are insufficient funds
 * BankAccount should allow the user to view the total amount of money they have at the bank
 * BankAccount should track how many accounts the bank currently has
 * BankAccount should have a private attribute called interest rate that is only displayed when the user calls the method account_information
 * BankAccount should have a method called account_information that displays the users account number, total money, checking account balance, saving account balance and interest rate
 * A user should not be able to set any attributes from the BankAccount class


Answer

```
class BankAccount
	attr_accessor :account_number, :checking_balance, :savings_balance
	@account_counter = 0

	class << self
		attr_accessor :account_counter
	end

	def initialize
		createAccountNumber
		@savings_balance = 2500
		@checking_balance = 5000
		@interest_rate = 0.05
		self.class.account_counter += 1
	end

	def displayAccountNumber
		puts @account_number
	end
	
	def savingsAccountBalance
		puts "Your Savings Account balance is: #{@savings_balance}"
	end
	
	def checkingAccountBalance
		puts "Your Checking Account balance is: #{@checking_balance}"
	end

	def deposit(amount, account)
		if account == "savings"
			puts "deposit savings"
			@savings_balance += amount
		else
			puts "deposit checking"
			@checking_balance += amount
		end
	end

	def withdraw(amount, account)
		if account == "savings"
			if amount < @savings_balance
				@savings_balance -= amount
			else
				puts "Sorry, your Savings Account balance is insufficient"
			end
		else
			if amount < @checking_balance
				@checking_balance -= amount
			else
				puts "Sorry, your Savings Account balance is insufficient"
			end
		end
	end

	def displayTotalBalance
		puts "Your Checking Account balance is: #{@checking_balance + (@checking_balance * @interest_rate)}"
		puts "Your Savings Account balance is: #{@savings_balance + (@savings_balance * @interest_rate)}"
		puts "Total balance is: #{(@checking_balance + @savings_balance) + ((@checking_balance+@savings_balance)) * @interest_rate}"
	end

	def account_information
		puts "Your account number is: #{@account_number}"
		puts "Total balance is: #{(@checking_balance + @savings_balance) + ((@checking_balance+@savings_balance)) * @interest_rate}"
		puts "Your Checking Account balance is: #{@checking_balance + (@checking_balance * @interest_rate)}"
		puts "Your Savings Account balance is: #{@savings_balance + (@savings_balance * @interest_rate)}"
		puts "The interest rate is: #{@interest_rate}"
	end

	def count_accounts
		puts "There are a total of #{self.class.account_counter} accounts"
	end

	private
	attr_accessor :interest_rate

	def createAccountNumber
		@account_number = Integer(rand.to_s[2..9])
	end
	
end

user1 = BankAccount.new
user1.displayAccountNumber
# user1.checkingAccountBalance
# user1.savingsAccountBalance
# user1.deposit(800, "checking")
# # user1.checkingAccountBalance
# user1.deposit(400, "savings")
# # user1.savingsAccountBalance
# user1.withdraw(500, "checking")
# user1.checkingAccountBalance
# user1.withdraw(100, "savings")
# user1.savingsAccountBalance
# user1.displayTotalBalance
user1.account_information

user2 = BankAccount.new
user2.displayAccountNumber
user2.count_accounts
```