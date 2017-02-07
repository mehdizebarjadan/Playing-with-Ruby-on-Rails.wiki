# While Loop
**if**
```
$i = 0
$num = 5
begin
  puts "Inside the loop i = #{$i}"
  $i +=1

  puts "$i is now 3" if $i==3

end while $i < $num
```
Output
```
Inside the loop i = 0
Inside the loop i = 1
Inside the loop i = 2
$i is now 3
Inside the loop i = 3
Inside the loop i = 4
```
**unless**
```
$i = 0
$num = 5
begin
  puts "Inside the loop i = #{$i}"
  puts "$i is not 3" unless $i==3
  $i +=1

end while $i < $num
```
Output
```
Inside the loop i = 0
$i is not 3
Inside the loop i = 1
$i is not 3
Inside the loop i = 2
$i is not 3
Inside the loop i = 3
Inside the loop i = 4
$i is not 3
```
# For Loop
```
for i in 0..5
  puts "Value of local variable is #{i}"

  puts "i is now 3!!!" if i==3

end
```