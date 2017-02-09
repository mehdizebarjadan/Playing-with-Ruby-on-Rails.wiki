###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [Fundamentals](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Fundamentals) > Blocks


## Yield
```
def test
	puts "You are in the method"
	yield
	puts "You are again back to the method"
	yield
end
test { puts "You are in the block" }
```
This will produce the following result:
```
You are in the method 
You are in the block 
You are again back to the method 
You are in the block
```
pass parameters with the yield statement
```
def test
	yield(5)
	puts "You are in the method test"
	yield(100)
end
test {|i| puts "You are in the block #{i}"}
```
This will produce the following result:
```
You are in the block 5 
You are in the method test
You are in the block 100 
```
```
def square(num)
	puts "num is #{num}"             #=> num is 5

	x = yield(num)
	puts "x has a value of #{x}"     #=> x has a value of 25

	y = yield(num)*x
	puts "y has a value of #{y}"     #=> y has a value of 625
end

square(5) {|i| i*i }
```