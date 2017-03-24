###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [TDD with Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/TDD-with-Ruby) > Practices

## [Solar System](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/TDD-with-Ruby-Practices#solar-system-)
## [Apple Tree](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/TDD-with-Ruby-Practices#apple-tree-)
## [Stack](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/TDD-with-Ruby-Practices#stack-)
## [Queue](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/TDD-with-Ruby-Practices#queue-)
## [Singly Linked List](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/TDD-with-Ruby-Practices#singly-linked-list-)

[![](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/blob/master/images/ruby02.png)](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals-Practices)

## Solar System [↑](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/TDD-with-Ruby-Practices#home----ruby--tdd-with-ruby--practices)

Let's create a new folder called `solar_system`, next create a `solar_system.rb` and a `solar_system_spec.rb`. Use TDD practices with this assignment.

After each method/attribute write the corresponding test.
* Create a new class called Planet
* Planet should have a name, description and population
* Create a new class called Solar System
* Solar System should be initialized with a name, if not its default name should be 'Andromeda'
* The Solar System class should contain a list of all planets in it.
* There should be a count of how many planets are in the Solar System.
* The planets added to the Solar System should only be from the Planet class
* Solar System should have a method called Super Nova that destroys all of the planets in it   

### Answer

**solar_system.rb**
```
class SolarSystem
	attr_accessor :name, :planets
	def initialize(name="Milky Way")
		@name = name
		@planets = ["Mercury", "Venus", "Earth", "Mars", "Jupiter", "Saturn", "Uranus", "Neptune"]
	end

	def count
		@planets.count
	end

	def SuperNova
		@planets.clear
	end
end

class Planet < SolarSystem
	attr_accessor :description, :population

	def add_planets=(planet)
		@planets.push(planet)
	end
end
```

**solar_system_spec.rb**
```
require_relative 'solar_system'

RSpec.describe Planet do
	before do 
		@planet = Planet.new
		@planet.name = "planetName"
		@planet.description = "planetDescription"
		@planet.population = 0
	end

	it "is testing Planet attributes" do 
		expect(@planet).to have_attributes(:name => "planetName")
		expect(@planet).to have_attributes(:description => "planetDescription")
		expect(@planet).to have_attributes(:population => 0)
	end

	it "is testing to add planet from Planet class" do
		@planet.name = "planetName"
		@planet.planets = @planet.name
		expect(@planet.planets).to eq("planetName")
	end
end

RSpec.describe SolarSystem do
	before do
		@solarSystem = SolarSystem.new
	end

	it "is testing Solar System should be initialized with a name, if not its default name should be 'Milky Way'" do
		expect(@solarSystem.name).to eq("Milky Way")
		@solarSystem.name = "solarSystemName"
		expect(@solarSystem.name).to eq("solarSystemName")
	end

	it "is testing The Solar System class should contain a list of all planets in it" do
		@planet = Planet.new
		expect(@solarSystem.planets).to match_array(["Mercury", "Venus", "Earth", "Mars", "Jupiter", "Saturn", "Uranus", "Neptune"])
	end

	it "is testing a count of how many planets are in the Solar System." do
		expect(@solarSystem.count).to eq(8)
	end

	it "is testing that Solar System should have a method called Super Nova that destroys all of the planets in it" do
		@solarSystem.SuperNova
		expect(@solarSystem.planets.empty?).to eq(true)
	end
end
```

***

## Apple Tree [↑](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/TDD-with-Ruby-Practices#home----ruby--tdd-with-ruby--practices)

Create a class that simulates the life of an Apple Tree. Remember your TDD practices for this assignment.   
**After writing each method/attribute write the corresponding test.**

* Apple Tree should have a height and age
* Apple Tree should have a count of how many apples is on it
* Apple Tree should have a method called year_gone_by, which ages the tree by 1 year affecting its height
* Apple Tree should not grow apples for the first three years of its life
* Apple Tree should have a method called pick_apples that takes all of the apples off the tree
* Apple Tree should decay and not grow apples after 10 years

### Answer

**apple_tree.rb**
```
class AppleTree
	attr_accessor :height, :age, :apples

	def initialize
		@apples = []
		@height = 0
		@age = 0
	end

	def count_apples
		@apples.count
	end

	def year_gone_by
		@age += 1
	end

	def grow_apples
		if(@age.between?(4,11)) 
			@apples.push("Red Apple")
		end
	end

	def pick_apples
		@apples.clear
	end
end
```

**apple_tree_spec.rb**
```
require_relative 'apple_tree'

RSpec.describe AppleTree do
	describe 'attributes' do
		before do 
			@appleTree = AppleTree.new
			@appleTree.height = 6.5
			@appleTree.age = 27
		end

		it "is expected to have height, and age attributes" do 
			expect(@appleTree).to have_attributes(:height => 6.5)
			expect(@appleTree).to have_attributes(:age => 27)
		end
	end

	describe 'behavior' do
		before do
			@appleTree = AppleTree.new
		end
		it "should count how many apples are on it" do
			@appleTree.apples.push("Red Apple")
			expect(@appleTree.count_apples()).to eq(1)
		end

		it "should have a method called year_gone_by, which ages the tree by 1 year affecting its height" do 
			expect(@appleTree.year_gone_by()).to eq(1)
		end

		it "should not grow apples for the first three years of its life" do
			@appleTree.year_gone_by()
			@appleTree.year_gone_by()
			@appleTree.year_gone_by()
			@appleTree.grow_apples()
			expect(@appleTree.count_apples()).to eq(0)

			@appleTree.year_gone_by()
			@appleTree.grow_apples()
			expect(@appleTree.count_apples()).to eq(1)
		end

		it "should have a method called pick_apples that takes all of the apples off the tree" do 
			@appleTree.apples.push("Red Apple", "Green Apple")
			expect(@appleTree.count_apples()).to eq(2)

			@appleTree.pick_apples()
			expect(@appleTree.count_apples()).to eq(0)
		end

		it "should decay and not grow apples after 10 years" do
			@appleTree.year_gone_by()
			@appleTree.year_gone_by()
			@appleTree.year_gone_by()
			@appleTree.year_gone_by()
			@appleTree.grow_apples()
			expect(@appleTree.count_apples()).to eq(1)

			@appleTree.year_gone_by()
			@appleTree.year_gone_by()
			@appleTree.year_gone_by()
			@appleTree.year_gone_by()
			@appleTree.year_gone_by()
			@appleTree.year_gone_by()
			@appleTree.year_gone_by()
			@appleTree.year_gone_by()
			@appleTree.grow_apples()
			expect(@appleTree.count_apples()).to eq(1)
		end
	end
end
```

***

## Stack [↑](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/TDD-with-Ruby-Practices#home----ruby--tdd-with-ruby--practices)

A Stack is a last-in-first-out data structure. What this means is that when we pop something out of a Stack data structure, the last element appended gets removed from the stack. Do not use the built-in push, pop, unshift, shift methods in Ruby Array.

**stack.rb**
```
class Stack
end
```
After writing each method/attribute write the corresponding test.
* Has an attribute, data_store, which displays an array of the values in the Stack
* Has an attribute, back, which displays the last value in the Stack. Should be 0 by default and a user should not be able to set the back attribute
* Has a push method which adds a new value to the end of the Stack
* Has a pop method which removes the last value of the Stack, should return nil if there is nothing to pop

### Answer

**stack.rb**
```
class Stack
  attr_accessor :data_store
  attr_reader :back

  def initialize
    @data_store = []
    @back = 0
  end

  def push(item)
    @data_store[@back] = item
    @back += 1
  end

  def display
    output = []
    for i in 0...@back
      output << @data_store[i]
    end
    output
  end

  def pop
    if @data_store[@back - 1]
      @back -= 1
      @data_store[@back]
    else
      nil
    end
  end
end
```

**stack_spec.rb**
```
require_relative 'stack'

RSpec.describe Stack do
  before do
    @stack = Stack.new
  end

  describe 'attributes' do
    it 'has getters and setters for data_store' do
      @stack.data_store = [1, 2, 3]
      expect(@stack.data_store).to eq([1,2,3])
    end

    it 'has a default value of 0 for back' do
      expect(@stack.back).to eq(0)
    end

    it 'has a default value of [] for data_store' do
      expect(@stack.data_store).to eq([])
    end

    it 'should prevent users from setting back' do
      expect {
        @stack.back = 99
      }.to raise_error
    end
  end

  describe 'behavior' do
    before do
      @stack.push(1)
      @stack.push(2)
      @stack.push(3)
    end

    it 'pushes in an element to the end' do
      expect(@stack.display).to eq([1,2,3])
    end

    describe 'pop' do
      it 'pops the last-in element' do
        expect(@stack.pop).to eq(3)
        expect(@stack.display).to eq([1, 2])
        expect(@stack.pop).to eq(2)
        expect(@stack.display).to eq([1])
      end

      it 'returns nil if there is nothing to pop' do
        stack = Stack.new
        expect(stack.pop).to eq(nil)
      end
    end
  end
end
```

***

## Queue [↑](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/TDD-with-Ruby-Practices#home----ruby--tdd-with-ruby--practices)

A Queue is a first-in first-out data structure. Think of a drive-through lane. The first car that enters gets served first. We enter at the back of the line and wait for our turn. Queues are fairer than Stacks. Do not use the built-in push, pop, unshift, shift methods in Ruby Array.

**queue.rb**
```
class Queue
      
end
```
After writing each method/attribute write the corresponding test.
* Has an attribute, data_store, which displays an array of the values in the Queue
* Has an attribute, back, which displays the last value in the Queue. Should be 0 by default and a user should not be able to set the back attribute
* Has a enqueue method which adds a new value to the end of the Queue
* Has a dequeue method which removes the first value of the Queue, should return nil if there is nothing to dequeue
* Has an attribute called max and another called min which track what the max and minimum of the Queue

### Answer

**queue.rb**
```
class Queue
  attr_accessor :data_store
  attr_reader :back

  def initialize
    @back = 0
    @data_store = []
  end

  def enqueue(item)
    @data_store[@back] = item
    @back += 1
  end

  def display
    output = []
    for i in 0...@back
      output << @data_store[i]
    end
    output
  end

  def dequeue
    output = @data_store[0]
    for i in 1...@back
      @data_store[i - 1] = @data_store[i]
    end
    @back -= 1
    output
  end
end
```

**queue_spec.rb**
```
require_relative 'queue'

RSpec.describe Queue do
  before do
    @queue = Queue.new
  end

  describe 'attributes' do
    it 'has getters and setters for data_store' do
      @queue.data_store = [1, 2, 3]
      expect(@queue.data_store).to eq([1, 2, 3])
    end

    it 'has a default value of 0 for back' do
      expect(@queue.back).to eq(0)
    end

    it 'has a default value of [] for data store' do
      expect(@queue.data_store).to eq([])
    end

    it 'should prevent users from setting back' do
      expect {
        @queue.back = 99
      }.to raise_error
    end
  end

  describe 'behavior' do
    before do
      @queue.enqueue(1)
      @queue.enqueue(2)
      @queue.enqueue(3)
    end

    it 'enqueues element to the end' do
      expect(@queue.display).to eq([1,2,3])
    end

    describe 'dequeue' do
      it 'dequeues the first-in element' do
        expect(@queue.dequeue).to eq(1)
        expect(@queue.display).to eq([2,3])
        expect(@queue.dequeue).to eq(2)
        expect(@queue.display).to eq([3])
        expect(@queue.dequeue).to eq(3)
        expect(@queue.display).to eq([])
      end

      it 'returns nil if there is nothing to dequeue' do
        queue = Queue.new
        expect(queue.dequeue).to eq(nil)
      end
    end
  end
end
```

***

## Singly Linked List [↑](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/TDD-with-Ruby-Practices#home----ruby--tdd-with-ruby--practices)

A Singly Linked List is a data structure that is comprised of a group of nodes connected together by their next pointers. This allows for various methods such as remove and insert to execute with ease. 

**sll.rb**
```
class SLLNode
   
end

class SLL 

end
```
**After writing each method/attribute write the corresponding test.**
* Node should have two attributes, value and next
* SLL should have a head attribute which refers to the first node in the list
* SLL should have a method called insert which takes in a value you wish to add to the SLL and a value you wish to add that Node after; def insert(val, previousVal)
* SLL should have a method called find which when invoked returns the node if found in the SLL or nil if not found
* SLL should have a method called remove which should remove the node with that value, return nil if not found
* SLL should have a method called display_nodes which when called shows an array of all of the current nodes in the list
* SLL should have a method called display_values which when called shows an array of all the current values in the SLL
* SLL should have a method called add which when invoked add that node to the end of the SLL
* SLL should have a method called remove_all which when invoked removes all of the nodes from the SLL
* SLL should have two methods called min and max which return the min and max values of the SLL
* SLL should have a method called how_many which when called returns the count of how many nodes are in the SLL